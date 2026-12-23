[← Önceki: Plot Formatı](2-plot-format.md) | [📘 İçindekiler](index.md) | [Sonraki: Dövme Atamaları →](4-forging-assignments.md)

---

# Bölüm 3: Bitcoin-PoCX Konsensüs ve Madencilik Süreci

Bitcoin Core'a entegre PoCX (Yeni Nesil Kapasite Kanıtı) konsensüs mekanizması ve madencilik sürecinin eksiksiz teknik spesifikasyonu.

---

## İçindekiler

1. [Genel Bakış](#genel-bakış)
2. [Konsensüs Mimarisi](#konsensüs-mimarisi)
3. [Madencilik Süreci](#madencilik-süreci)
4. [Blok Doğrulama](#blok-doğrulama)
5. [Atama Sistemi](#atama-sistemi)
6. [Ağ Yayılımı](#ağ-yayılımı)
7. [Teknik Detaylar](#teknik-detaylar)
8. [Ek: Algoritma Spesifikasyonları](#ek-algoritma-spesifikasyonları)

---

## Genel Bakış

Bitcoin-PoCX, Bitcoin'in İş Kanıtının tam yerine geçen saf Kapasite Kanıtı konsensüs mekanizması uygular. Bu, geriye dönük uyumluluk gereksinimleri olmayan yeni bir zincirdir.

**Temel Özellikler:**
- **Enerji Verimli:** Madencilik, hesaplama hash'lemesi yerine önceden oluşturulmuş plot dosyalarını kullanır
- **Zaman Bükülmüş Son Tarihler:** Dağılım dönüşümü (üstel→Weibull, şekil parametresi k=3), 120 saniyelik ortalamayı korurken blok süresi varyansını azaltır
- **Atama Desteği:** Plot sahipleri dövme haklarını başka adreslere devredebilir
- **Yerel C++ Entegrasyonu:** Konsensüs doğrulaması için C++'ta uygulanan kriptografik algoritmalar

**Madencilik Akışı:**
```
Harici Madenci → get_mining_info → Nonce Hesapla → submit_nonce →
Dövücü Kuyruğu → Son Tarih Bekleme → Blok Dövme → Ağ Yayılımı →
Blok Doğrulama → Zincir Uzatma
```

---

## Konsensüs Mimarisi

### Blok Yapısı

PoCX blokları, Bitcoin'in blok yapısını ek konsensüs alanlarıyla genişletir:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot seed'i (32 bayt)
    std::array<uint8_t, 20> account_id;       // Plot adresi (20 baytlık hash160)
    uint32_t compression;                     // Ölçeklendirme seviyesi; blok yüksekliği için [min, hedef] aralığında olmalıdır (bugün 1-2, en fazla 7)
    uint64_t nonce;                           // Madencilik nonce'u (64-bit)
    uint64_t quality;                         // Talep edilen kalite (PoC hash çıktısı)
};

class CBlockHeader {
    // Standart Bitcoin alanları
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX konsensüs alanları (nBits ve nNonce yerine geçer)
    int nHeight;                              // Blok yüksekliği (bağlamsız doğrulama)
    uint256 generationSignature;              // Üretim imzası (madencilik entropisi)
    uint64_t nBaseTarget;                     // Zorluk parametresi (ters zorluk)
    PoCXProof pocxProof;                      // Madencilik kanıtı

    // Blok imza alanları
    std::array<uint8_t, 33> vchPubKey;        // Sıkıştırılmış açık anahtar (33 bayt)
    std::array<uint8_t, 65> vchSignature;     // Kompakt imza (65 bayt)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // İşlemler
};
```

**Not:** İmza (`vchSignature`) değiştirilebilirliği önlemek için blok hash hesaplamasından hariç tutulur.

**Uygulama:** `src/primitives/block.h`

### Üretim İmzası

Üretim imzası, madencilik entropisi oluşturur ve ön hesaplama saldırılarını önler.

**Hesaplama:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis Bloğu:** Sabit kodlanmış bir başlangıç üretim imzası kullanır

**Uygulama:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (`src/pocx/mining/block_context.cpp:GetNewBlockContext()` içinden çağrılır)

### Temel Hedef (Zorluk)

Temel hedef zorluğun tersidir - daha yüksek değerler daha kolay madencilik anlamına gelir.

**Ayarlama Algoritması:**
- Hedef blok süresi: 120 saniye (tüm ağlar)
- Ayarlama aralığı: Her blok
- Son temel hedeflerin hareketli ortalamasını kullanır
- Aşırı zorluk dalgalanmalarını önlemek için sınırlandırılmış

**Uygulama:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (bir blok dizini girdisi oluşturulurken `src/node/blockstorage.cpp` içinde hesaplanır ve `CBlockIndex::nNextBaseTarget` olarak önbelleğe alınır); pencere boyutu `src/consensus/params.h` içinde

### Ölçeklendirme Seviyeleri

PoCX, ölçeklendirme seviyeleri (Xn) aracılığıyla plot dosyalarında ölçeklenebilir iş kanıtını destekler.

Kodda, RPC alanlarında ve hata adlarında ölçeklendirme seviyesi *compression* (sıkıştırma) olarak adlandırılır (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). İki sözcük aynı anlama gelir.
**Dinamik Sınırlar:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Kabul edilen minimum seviye
    uint32_t nPoCXTargetCompression;  // Önerilen seviye
};
```

**Ölçeklendirme Artış Programı:**
- 1, 3, 7, 15 ve 31. yarılanmalarda (yaklaşık 4, 12, 28, 60 ve 124. yıllar) minimum seviye ve hedef seviye 1'er artar
- Plot oluşturma ve arama maliyetleri arasında güvenlik marjını korur
- Maksimum ölçeklendirme seviyesi: 7 (hedef = min + 1, min en fazla 6 olur)

**Uygulama:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Madencilik Süreci

### 1. Madencilik Bilgisi Alımı

**RPC Komutu:** `get_mining_info`

**Süreç:**
1. Mevcut blok zinciri durumunu almak için `GetNewBlockContext(chainman)` çağır
2. Mevcut yükseklik için dinamik sıkıştırma sınırlarını hesapla
3. Madencilik parametrelerini döndür

**Yanıt:**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

Yalnızca PoCX'e özgü alanlar gösterilmiştir. Yanıt ayrıca standart `getmininginfo` alanlarını da taşır: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` ve isteğe bağlı olarak `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Uygulama:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Notlar:**
- `cs_main` çağrı süresince tutulur
- `target_quality` her zaman uint64 maksimum değeridir (kullanılmaz)
- `block_hash` uç hash'idir; `submit_nonce` içinde aynen geri gönderilmelidir ve bayatlık göstergesidir

### 2. Harici Madencilik

**Harici madenci sorumlulukları:**
1. Diskten plot dosyalarını oku
2. Üretim imzası ve yüksekliğe göre scoop hesapla
3. En iyi son tarihe sahip nonce'u bul
4. `submit_nonce` ile düğüme gönder

**Plot Dosya Formatı:**
- POC2 formatına (Burstcoin) dayalı
- Güvenlik düzeltmeleri ve ölçeklenebilirlik iyileştirmeleriyle geliştirilmiş

**Madenci Uygulaması:** Harici (örn., Scavenger tabanlı)

### 3. Nonce Gönderimi ve Doğrulama

**RPC Komutu:** `submit_nonce`

**Parametreler:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- `raw_quality` bilgi amaçlıdır: düğüm kaliteyi yeniden hesaplar ve gönderilen değeri kullanmaz
- `coinbase_outputs` isteğe bağlı bir havuz ödeme paylaşımıdır; `{address, amount_sat}` öğelerinden oluşan bir dizidir

**Sonuç:** `{ "raw_quality": ..., "poc_time": ... }` (hesaplanan kalite ve saniye cinsinden zaman bükülmüş dövme süresi)

**Doğrulama Akışı (Optimize Sıralama):**

#### Adım 1: Hızlı Format Doğrulaması
```cpp
// Hesap Kimliği: 40 hex karakter = 20 bayt
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex karakter = 32 bayt
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Adım 2: Bağlam Edinimi
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Döndürür: height, generation_signature, base_target, block_hash
```

**Kilitleme:** `cs_main`, bağlam edinimi ve cüzdan doğrulaması sırasında kısa süreliğine alınır

#### Adım 3: Bağlam Doğrulaması
```cpp
// Yükseklik kontrolü
if (height != context.height) reject;

// Blok hash'i kontrolü
if (block_hash != context.block_hash) reject;

// Üretim imzası kontrolü
if (submitted_gen_sig != context.generation_signature) reject;

// Temel hedef kontrolü
if (base_target != context.base_target) reject;
```

#### Adım 4: Cüzdan Doğrulaması
```cpp
// Etkin imzalayanı belirle (atamaları dikkate alarak)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Yüklü her cüzdanda etkin imzalayanın özel anahtarını ara
// haveAccountKey() Available, Locked veya Absent döndürür
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Atama Desteği:** Plot sahibi dövme haklarını başka bir adrese atamış olabilir. Cüzdan, plot sahibi için değil, etkin imzalayan için anahtara sahip olmalıdır. Anahtarı kullanılabilir olan tek bir cüzdan yeterlidir; kilitli bir cüzdan, operatörün kilidini açabilmesi için ayrıca bildirilir.

#### Adım 5: Sıkıştırma Doğrulaması
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Adım 6: Kanıt Doğrulaması
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bayt
    block_height,
    nonce,
    seed,                // 32 bayt
    compression,
    &result             // Çıktı: kalite
);
```

**Algoritma:**
1. Üretim imzasını hex'ten çöz
2. Belirtilen sıkıştırma seviyesinde kaliteyi hesapla
3. Ham son tarihi hesapla = quality / base_target (eşik kontrolü yok)
4. Ham kalite değerini döndür

**Uygulama:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Adım 7: Zaman Bükme Hesaplaması
```cpp
// Ham zorluk ayarlı son tarih (saniye)
uint64_t raw_deadline = quality / base_target;

// Zaman bükülmüş son tarih (saniye); madenciye poc_time olarak döndürülür
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Zaman Bükme Formülü:**
```
Y = scale * (X^(1/3))
burada:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Amaç:** Üstel dağılımı Weibull (şekil parametresi k=3) dağılımına dönüştürür. Çok iyi çözümler daha geç döver (ağın disklerini taraması için zaman kalır), zayıf çözümler ise daha erken döver. Bu, 120 saniyelik ortalamayı korurken uzun blokları kısaltır.

**Uygulama:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Adım 8: Dövücüye Gönderim
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // tek bayatlık göstergesi
    coinbase_outputs  // isteğe bağlı havuz ödeme paylaşımı (boş = tek çıktı)
);
```

**Kuyruk Tabanlı Tasarım:**
- Gönderim kuyruğa eklenir (kuyruk doluysa reddedilir — `MAX_QUEUE_SIZE` = 1000, hata `"Submission queue is full, please try again later"`)
- RPC hemen döner
- İşçi iş parçacığı asenkron olarak işler

**Uygulama:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Dövücü Kuyruk İşleme

**Mimari:**
- Tek kalıcı işçi iş parçacığı
- FIFO gönderim kuyruğu
- Dövme durumu `m_forging_mutex` ile korunur (işçi iş parçacığı yazar, doğrulamadan çağrılan savunmacı dövme geri çağrısı okur)
- `cs_main` yalnızca kısa süreliğine alınır, beklerken asla tutulmaz

**İşçi İş Parçacığı Ana Döngüsü:**
```cpp
while (!shutdown) {
    // 1. Savunmacı dövme isteği (en yüksek öncelik)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Kuyrukta gönderim var mı kontrol et
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Son tarih veya yeni gönderim bekle
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // en az 30 saniyede bir uyanır
    }
}
```

**Savunmacı Dövme:** Aynı uç için rakip bir blok geldiğinde, doğrulama kayıtlı bir geri çağrı üzerinden `TryDefensiveForge()` fonksiyonunu çağırır. Yerel çözümün kalitesi daha iyiyse (daha düşükse), işçi son tarihini beklemek yerine hemen döver ve gelen blok `"pocx-defensive-forge"` ile reddedilir. Bkz. [Bölüm 5: Zamanlama ve Güvenlik](5-timing-security.md#savunmacı-dövme-mekanizması).

**ProcessSubmission Mantığı:**
```
1. Taze bağlam al: GetNewBlockContext(*chainman)

2. Bayatlık kontrolü (sessiz atma):
   - block_hash uyuşmazlığı → at (yükseklik, gen_sig ve yeniden düzenlemeleri kapsar)

3. Zaman bükülmüş son tarihi hesapla:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Kalite karşılaştırması (düşük = daha iyi):
   - Aynı uç için quality >= current_best ise → at

5. Dövme durumunu güncelle:
   - Mevcut dövmeyi iptal et (daha iyisi bulunduysa)
   - Depola: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Hesapla: forge_time = tip_block_time + deadline
   - Yeniden düzenleme tespiti için uç hash'i depola
```

**Uygulama:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Son Tarih Bekleme ve Blok Dövme

**WaitForDeadlineOrNewSubmission:**

**Bekleme Koşulları:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Son Tarihe Ulaşıldığında - Taze Bağlam Doğrulaması:**
```
1. Mevcut bağlamı al: GetNewBlockContext(*chainman)

2. Uç hash'i doğrulaması (yükseklik, gen_sig ve yeniden düzenlemeleri kapsar):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Temel hedef uç durumu:
   if (forging_base_target != current_base_target) {
       // Yeni temel hedefle son tarihi yeniden hesapla
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Tekrar bekle
   }

4. Tümü geçerli → ForgeBlock()
```

**ForgeBlock Süreci:**

```
1. Etkin imzalayanı belirle (atama desteği):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Coinbase betiği oluştur:
   coinbase_script = P2WPKH(effective_signer);  // Etkin imzalayana öder

3. Blok şablonu oluştur:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. İsteğe bağlı havuz ödeme paylaşımı:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // kalan etkin imzalayana

5. PoCX kanıtı ekle:
   block.pocxProof.account_id = plot_address;    // Orijinal plot adresi
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Merkle kökünü yeniden hesapla:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Yalnızca savunmacı dövme: nTime'ı orijinal son tarihe ileri al (imzalamadan önce)

8. Bloğu imzala (wallet->signPoCXBlock):
   // Etkin imzalayanın anahtarını kullan (plot sahibinden farklı olabilir)
   block.vchPubKey = effective_signer_pubkey;    // önce ayarlanır, blok hash'i bunu kapsar
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Zincire gönder:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Sonuç işleme:
   if (accepted) {
       log_success();
       reset_forging_state();  // Sonraki blok için hazır
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Uygulama:**
- Orkestrasyon: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Adım 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- İmzalama: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Temel Tasarım Kararları:**
- Coinbase varsayılan olarak etkin imzalayana öder (tek çıktı, atamalara saygı gösterir); isteğe bağlı bir `coinbase_outputs` paylaşımı listelenen çıktıları öder ve kalanı etkin imzalayana gönderir. Coinbase hedefi konsensüs tarafından zorunlu kılınmaz
- Kanıt orijinal plot adresini içerir (doğrulama için)
- İmza etkin imzalayanın anahtarından (sahiplik kanıtı)
- Şablon oluşturma mempool işlemlerini otomatik olarak dahil eder

---

## Blok Doğrulama

### Gelen Blok Doğrulama Akışı

Ağdan veya yerel olarak bir blok alındığında, birden fazla aşamada doğrulamaya tabi tutulur:

### Aşama 1: Başlık Doğrulaması (CheckBlockHeader)

**Bağlamsız Doğrulama:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX Doğrulaması (ENABLE_POCX tanımlı, fCheckPOW ayarlı ve yükseklik > 0 olduğunda):**

1. **İmza Doğrulaması**: Blok imzasını `VerifyPoCXBlockCompactSignature()` ile doğrula (hata: `"bad-pocx-sig"`)
2. **Sıkıştırma Aralığı Kontrolü**: `compression` değerinin `GetPoCXCompressionBounds()` sınırları içinde olduğunu doğrula (hata: `"bad-pocx-compression"`)
3. **Kapasite Kanıtı**: `ValidateProofOfCapacity()` ile tam PoC kanıtı doğrulaması (hata: `"bad-pocx-proof"`)
4. **Kalite Eşleşmesi**: Gönderilen kalite, hesaplanan kaliteyle eşleşmelidir (hata: `"bad-pocx-quality-mismatch"`)

`skip_pocx_proof` ayarlı olduğunda, yani başlığın kanıtı zaten doğrulanmışsa (başlık senkronizasyonu sırasında toplu doğrulama, `src/pocx/consensus/batch_validation.cpp`), 3. ve 4. adımlar atlanır. Regtest'te bunların yerine deterministik bir sentetik kanıt kabul edilir (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Uygulama:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Aşama 2: Blok Doğrulaması (CheckBlock)

**Doğrulananlar:**
- Merkle kökü doğruluğu
- İşlem geçerliliği
- Coinbase gereksinimleri
- Blok boyut sınırları
- Standart Bitcoin konsensüs kuralları

**Uygulama:** `src/validation.cpp:CheckBlock()`

### Aşama 3: Bağlamsal Başlık Doğrulaması (ContextualCheckBlockHeader)

**PoCX'e Özgü Doğrulama:**

```cpp
#ifdef ENABLE_POCX
    // Adım 1: Blok yüksekliğini doğrula
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Adım 2: Üretim imzasını doğrula
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Adım 3: Temel hedefi doğrula
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Adım 4: Zaman damgası çok ileride değil (MAX_FUTURE_BLOCK_TIME = 15 saniye)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Adım 5: Zaman damgası geriye gitmez
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Adım 6: Son tarih zamanlamasını doğrula (zaman bükülmüş son tarih <= geçen süre)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Adım 7: Savunmacı dövme (geçerlilik kuralı değildir, eş cezalandırılmaz)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Doğrulama Adımları:**
1. **Yükseklik:** Önceki yükseklik + 1 olmalıdır
2. **Üretim İmzası:** Önceki bloktan hesaplanan değerle eşleşmelidir
3. **Temel Hedef:** Önceki bloktan önceden hesaplanan değerle eşleşmelidir
4. **Gelecek Sınırı:** Zaman damgası yerel saatin en fazla 15 saniye ilerisinde olabilir
5. **Monoton Zaman:** Zaman damgası önceki bloğunkinden erken olamaz
6. **Son Tarih Zamanlaması:** Zaman bükülmüş son tarih ≤ geçen süre olmalıdır
7. **Savunmacı Dövme:** Yerel dövücü aynı uç için daha iyi bir çözüme sahipse blok geri çevrilir (bkz. [Bölüm 5](5-timing-security.md#savunmacı-dövme-mekanizması))

**Uygulama:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Aşama 4: Blok Bağlantısı (ConnectBlock)

**Tam Bağlamsal Doğrulama:**

```cpp
#ifdef ENABLE_POCX
    // Atama desteği ile genişletilmiş imza doğrulaması
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Genişletilmiş İmza Doğrulaması:**
1. Temel imza doğrulaması gerçekleştir
2. Kurtarılan pubkey'den hesap kimliği çıkar
3. Plot adresi için etkin imzalayanı al: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Pubkey hesabının etkin imzalayanla eşleştiğini doğrula

**Atama Mantığı:**
```cpp
// Saf fonksiyon: çağıran, atamayı
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) ile çözer ve parametre olarak geçirir
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Atanmış imzalayanı döndür
    }

    return plotAddress;  // Atama yok - plot sahibi imzalar
}
```

**Uygulama:**
- Bağlantı: `src/validation.cpp:ConnectBlock()`
- Genişletilmiş doğrulama: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Atama mantığı: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Aşama 5: Zincir Aktivasyonu

**ProcessNewBlock Akışı:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Doğrula ve diske depola
    2. ActivateBestChain → En iyi zincir ise zincir ucunu güncelle
    3. Ağa yeni bloğu bildir
```

**Uygulama:** `src/validation.cpp:ProcessNewBlock()`

### Doğrulama Özeti

**Tam Doğrulama Yolu:**
```
Blok Al
    ↓
CheckBlockHeader (imza, sıkıştırma, PoC kanıtı, kalite eşleşmesi)
    ↓
CheckBlock (işlemler, merkle)
    ↓
ContextualCheckBlockHeader (yükseklik, üretim imzası, temel hedef, son tarih)
    ↓
ConnectBlock (atamalarla genişletilmiş imza, durum geçişleri)
    ↓
ActivateBestChain (yeniden düzenleme yönetimi, zincir uzatma)
    ↓
Ağ Yayılımı
```

---

## Atama Sistemi

### Genel Bakış

Atamalar, plot sahiplerinin plot sahipliğini korurken dövme haklarını başka adreslere devretmelerine olanak tanır.

**Kullanım Alanları:**
- Havuz madenciliği (plot'lar havuz adresine atanır)
- Soğuk depolama (madencilik anahtarı plot sahipliğinden ayrı)
- Çok taraflı madencilik (paylaşılan altyapı)

### Atama Mimarisi

**OP_RETURN Tabanlı Tasarım:**
- Atamalar OP_RETURN çıktılarında depolanır (UTXO yok)
- Harcama gereksinimleri yok (toz yok, tutma için ücret yok)
- CCoinsViewCache genişletilmiş durumunda izlenir
- Gecikme süresinden sonra aktive olur (varsayılan: 30 blok; regtest'te 4)

**Atama Durumları:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Atama yok
    ASSIGNING = 1,   // Atama aktivasyon bekleniyor (gecikme süresi)
    ASSIGNED = 2,    // Atama aktif, dövme izinli
    REVOKING = 3,    // İptal bekleniyor (gecikme süresi, hala aktif)
    REVOKED = 4      // İptal tamamlandı, atama artık aktif değil
};
```

### Atama Oluşturma

**İşlem Formatı:**
```cpp
Transaction {
    inputs: [...]  // plot adresinden en az bir P2WPKH girişi (sahipliği kanıtlar)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // tek bir 44 baytlık push (ASSIGNMENT_MARKER)
    ]
}
```

**Doğrulama Kuralları:**
1. Giriş plot sahibi tarafından imzalanmış olmalı (sahipliği kanıtlar): plot adresinden gelen, düz SIGHASH_ALL ile imzalanmış bir P2WPKH girişi
2. OP_RETURN geçerli atama verisi içermeli
3. Plot UNASSIGNED veya REVOKED olmalı
4. Mempool'da bekleyen yinelenen atama yok ve bir blokta plot başına en fazla bir atama
5. Minimum işlem ücreti ödenmiş

**Aktivasyon:**
- Atama, onay yüksekliğinde ASSIGNING olur
- Gecikme süresinden sonra ASSIGNED olur (4 blok regtest, 30 blok mainnet)
- Gecikme, blok yarışları sırasında hızlı yeniden atamaları önler

**Uygulama:** `src/pocx/assignments/opcodes.h`, ConnectBlock'ta doğrulama

### Atama İptali

**İşlem Formatı:**
```cpp
Transaction {
    inputs: [...]  // plot adresinden en az bir P2WPKH girişi (sahipliği kanıtlar)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // tek bir 24 baytlık push (REVOCATION_MARKER)
    ]
}
```

**Doğrulama Kuralları:**
1. Atamalardakiyle aynı sahiplik kanıtı
2. Plot ASSIGNED olmalı (hata: `"cannot-revoke-inactive"`); hâlâ aktivasyon gecikmesinde olan bir atama iptal edilemez
3. Bir blokta plot başına en fazla bir iptal; ayrıca iptal, o plot için bir atamayla aynı blokta yer alamaz

**Etki:**
- Durum REVOKING'e geçer
- `nForgingRevocationDelay` blok sonra (mainnet 720, regtest 8) REVOKED durumuna geçer
- İptal yürürlüğe girdikten sonra plot sahibi yeniden dövebilir
- Ardından yeni atama oluşturulabilir

### Madencilik Sırasında Atama Doğrulaması

**Etkin İmzalayan Belirleme:**
```cpp
// submit_nonce doğrulamasında
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Blok dövmede
coinbase_script = P2WPKH(effective_signer);  // Ödül varsayılan olarak buraya gider

// Blok imzasında
signature = effective_signer_key.SignCompact(hash);  // Etkin imzalayanla imzalamalı
```

**Blok Doğrulaması:**
```cpp
// VerifyPoCXBlockCompactSignature'da (genişletilmiş)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Temel Özellikler:**
- Kanıt her zaman orijinal plot adresini içerir
- İmza etkin imzalayandan olmalı
- Coinbase varsayılan olarak etkin imzalayana öder (isteğe bağlı `coinbase_outputs` paylaşımı, kalan etkin imzalayana; konsensüs tarafından zorunlu kılınmaz)
- Doğrulama, blok yüksekliğindeki atama durumunu kullanır

---

## Ağ Yayılımı

### Blok Duyurusu

**Standart Bitcoin P2P Protokolü:**
1. Dövülen blok `ProcessNewBlock()` ile gönderilir
2. Blok doğrulanır ve zincire eklenir
3. Ağ bildirimi: `m_options.signals->BlockConnected()`
4. P2P katmanı bloğu eşlere yayınlar

**Uygulama:** Standart Bitcoin Core net_processing

### Blok İletimi

**Kompakt Bloklar (BIP 152):**
- Verimli blok yayılımı için kullanılır
- Başlangıçta yalnızca işlem kimlikleri gönderilir
- Eşler eksik işlemleri talep eder

**Tam Blok İletimi:**
- Kompakt bloklar başarısız olduğunda yedek
- Tam blok verisi iletilir

### Zincir Yeniden Düzenlemeleri

**Yeniden Düzenleme Yönetimi:**
```cpp
// Dövücü işçi iş parçacığında
if (current_tip_hash != stored_tip_hash) {
    // Zincir yeniden düzenlemesi tespit edildi
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blok Zinciri Seviyesinde:**
- Standart Bitcoin Core yeniden düzenleme yönetimi
- En iyi zincir chainwork ile belirlenir
- Bağlantısı kesilen bloklar mempool'a döner

---

## Teknik Detaylar

### Kilitlenme Önleme

**ABBA Kilitlenme Deseni (Önlendi):**
```
İş Parçacığı A: cs_main → cs_wallet
İş Parçacığı B: cs_wallet → cs_main
```

**Çözüm:**
1. **submit_nonce:** `cs_main` iki kez kısa süreliğine alınır, kanıt doğrulaması sırasında asla tutulmaz
   - `GetNewBlockContext()` kilitlemeyi dahili olarak yönetir
   - Atama sorgusu için ikinci bir kısa edinim
   - Tüm doğrulama dövücüye gönderimden önce yapılır

2. **Dövücü:** Kuyruk tabanlı mimari
   - Tek işçi iş parçacığı (kapanışta join edilir)
   - Her erişimde taze bağlam
   - `cs_main` yalnızca kısa uç sorguları için alınır, `cs_wallet` tutulurken asla alınmaz

3. **Cüzdan kontrolleri:** Pahalı işlemlerden önce gerçekleştirilir
   - Anahtar mevcut değilse erken ret
   - Blok zinciri durum erişiminden ayrı

### Performans Optimizasyonları

**Hızlı Başarısızlık Doğrulaması:**
```
1. Format kontrolleri (anında)
2. Bağlam doğrulaması (hafif)
3. Cüzdan doğrulaması (yerel)
4. Kanıt doğrulaması (pahalı SIMD)
```

**Tek Bağlam Alma:**
- Gönderim başına bir `GetNewBlockContext()` çağrısı
- Birden fazla kontrol için sonuçları önbellekle
- Bir kısa cs_main edinimi daha (RPC'de atama sorgusu, dövücüde uç zamanı)

**Kuyruk Verimliliği:**
- Hafif gönderim yapısı
- Kuyrukta base_target/deadline yok (taze yeniden hesaplanır)
- Minimum bellek ayak izi

### Bayatlık Yönetimi

**"Sade" Dövücü Tasarımı:**
- Doğrulama arayüzü olay abonelikleri yok (tek kanca, başlık doğrulamasından çağrılan savunmacı dövme geri çağrısıdır)
- Gerektiğinde tembel doğrulama
- Bayat gönderimlerin sessiz atılması

**Faydalar:**
- Basit mimari
- Karmaşık senkronizasyon yok
- Uç durumlara karşı dayanıklı

**Yönetilen Uç Durumlar:**
- Uç hash'i değişiklikleri (yeni blok, yeni yükseklik, yeni üretim imzası) → at
- Temel hedef değişiklikleri → son tarihi yeniden hesapla
- Yeniden düzenlemeler → dövme durumunu sıfırla

### Kriptografik Detaylar

**Üretim İmzası:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Blok İmza Hash'i:**
```cpp
// Bitcoin serileştirmesiyle (uzunluk önekli dizgiler) HashWriter (çift SHA256) kullanır
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // çift SHA256
```

**Kompakt İmza Formatı:**
- 65 bayt: [recovery_id][r][s]
- Açık anahtar kurtarmaya izin verir
- Alan verimliliği için kullanılır

**Hesap Kimliği:**
- Sıkıştırılmış açık anahtarın 20 baytlık HASH160'ı
- Bir P2WPKH tanık programıyla aynı 20 baytlık anahtar hash'i; PoCX yalnızca P2WPKH (bech32) adreslerini kabul eder

### Bilinen Sınırlamalar

1. Performans metrikleri yok (gönderim oranları, son tarih dağılımları)
2. Madenciler için detaylı hata kategorilendirmesi yok
3. Sınırlı dövücü durum sorgulama (mevcut son tarih, kuyruk derinliği)

---

## Kod Referansları

**Çekirdek Uygulamalar:**
- RPC Arayüzü: `src/pocx/rpc/mining.cpp`
- Dövücü Kuyruğu: `src/pocx/mining/scheduler.cpp`
- Kanıt Doğrulaması: `src/pocx/consensus/proof.cpp`
- İmza Doğrulaması: `src/pocx/consensus/signature.cpp`
- Zaman Bükme: `src/pocx/algorithms/time_bending.cpp`
- Blok Doğrulaması: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Atama Mantığı: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Bağlam Yönetimi: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Veri Yapıları:**
- Blok Formatı: `src/primitives/block.h`
- Konsensüs Parametreleri: `src/consensus/params.h`
- Atama İzleme: `src/coins.h` (CCoinsViewCache genişletmeleri)

---

## Ek: Algoritma Spesifikasyonları

### Zaman Bükme Formülü

**Matematiksel Tanım:**
```
raw_deadline = quality / base_target  (ham)

time_bended_deadline = scale * (raw_deadline)^(1/3)

burada:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Uygulama:**
- Sabit noktalı aritmetik (Q42 formatı)
- Yalnızca tamsayı küp kök hesaplaması
- 256-bit aritmetik için optimize

### Kalite Hesaplaması

**Süreç:**
1. Üretim imzası ve yükseklikten scoop indeksini (0–4095) türet
2. Nonce'un bu scoop'unu beyan edilen ölçeklendirme seviyesinde elde et: madenci onu plot'tan okur, doğrulayıcı yeniden üretir (2^seviye temel nonce'un XOR'u)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Sonuç kalitedir (düşük olan daha iyidir)

**Ölçeklendirme:**
- Seviye X0: POC2 temel çizgisi (teorik)
- Seviye X1: XOR-transpose temel çizgisi
- Seviye Xn: 2^(n-1) × X1 işi gömülü
- Daha yüksek ölçeklendirme = daha fazla plot üretim işi

### Temel Hedef Ayarlaması

**Her blokta ayarlama:**
1. Son temel hedeflerin hareketli ortalamasını hesapla
2. Yuvarlanan pencere için hedef zaman aralığına karşı gerçek zaman aralığını hesapla
3. Temel hedefi orantılı olarak ayarla
4. Aşırı dalgalanmaları önlemek için sınırla

**Formül:**
```
avg_base_target = moving_average(recent base targets)

// Hibrit düzeltme: duvar saati süresi, bükülmüş son tarihlerle düzeltilir
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = penceredeki her bloğun quality / base_target değeri (ham, bükülmemiş son tarihi)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // asla genesis'ten daha kolay olamaz
new_base_target = max(new_base_target, 1)
```

Genesis'i izleyen blok, genesis temel hedefini değiştirmeden kullanır.

---

*Bu dokümantasyon, v31.3.1-pocx (Aralık 2026) itibarıyla PoCX konsensüs uygulamasını yansıtmaktadır.*

---

[← Önceki: Plot Formatı](2-plot-format.md) | [📘 İçindekiler](index.md) | [Sonraki: Dövme Atamaları →](4-forging-assignments.md)
