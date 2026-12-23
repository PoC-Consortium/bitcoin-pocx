[← Önceki: Ağ Parametreleri](6-network-parameters.md) | [📘 İçindekiler](index.md) | [Sonraki: Cüzdan Kılavuzu →](8-wallet-guide.md)

---

# Bölüm 7: RPC Arayüzü Referansı

Madencilik RPC'leri, atama yönetimi ve değiştirilmiş blok zinciri RPC'leri dahil Bitcoin-PoCX RPC komutları için eksiksiz referans.

---

## İçindekiler

1. [Yapılandırma](#yapılandırma)
2. [PoCX Madencilik RPC'leri](#pocx-madencilik-rpcleri)
3. [Atama RPC'leri](#atama-rpcleri)
4. [Değiştirilmiş Blok Zinciri RPC'leri](#değiştirilmiş-blok-zinciri-rpcleri)
5. [Devre Dışı ve Kısıtlanmış RPC'ler](#devre-dışı-ve-kısıtlanmış-rpcler)
6. [Entegrasyon Örnekleri](#entegrasyon-örnekleri)
7. [Hata Yönetimi](#hata-yönetimi)

---

## Yapılandırma

### Madencilik RPC'leri

`get_mining_info`, `ENABLE_POCX=ON` ile derlendiğinde her zaman kullanılabilir; `submit_nonce` ayrıca cüzdan desteğiyle derlenmiş bir sürüm (`ENABLE_WALLET`) gerektirir. Standart RPC kimlik doğrulaması gereklidir. `submit_nonce` yalnızca gönderim kuyruğuyla (1000 girdi) sınırlanır; kuyruk dolduğunda çağrı başarısız olur ve madenci yeniden denemelidir.

**Uygulama**: `src/pocx/rpc/mining.cpp`

---

## PoCX Madencilik RPC'leri

### get_mining_info

**Kategori**: mining
**Cüzdan Gerekli**: Hayır

**Amaç**: Harici madencilerin plot dosyalarını taraması ve son tarihleri hesaplaması için gereken mevcut madencilik parametrelerini döndürür.

**Parametreler**: Yok

**Dönüş Değerleri**:
```jsonc
{
  "blocks": 12344,                           // sayısal, mevcut blok yüksekliği
  "currentblockweight": 4000,                // sayısal, isteğe bağlı (son oluşturulan blok)
  "currentblocktx": 0,                       // sayısal, isteğe bağlı (son oluşturulan blok)
  "pooledtx": 3,                             // sayısal, mempool işlemleri
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // ağ adı
  "signet_challenge": "5121...",             // hex, yalnızca signet
  "generation_signature": "abc123...",       // hex, 64 karakter
  "base_target": 36650387592,                // sayısal
  "height": 12345,                           // sayısal, sonraki blok yüksekliği
  "block_hash": "def456...",                 // hex, mevcut zincir ucu
  "target_quality": 18446744073709551615,    // uint64_max (tüm çözümler kabul edilir)
  "minimum_compression_level": 1,            // sayısal
  "target_compression_level": 2,             // sayısal
  "warnings": []                             // string dizisi (ağ ve blok zinciri uyarıları)
}
```

**Alan Açıklamaları**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Bitcoin Core'un `getmininginfo` komutundaki gibi genel düğüm alanları
- `generation_signature`: Bu blok yüksekliği için deterministik madencilik entropisi
- `base_target`: Mevcut zorluk (yüksek = daha kolay)
- `height`: Madencilerin hedeflemesi gereken blok yüksekliği
- `block_hash`: Mevcut zincir ucunun (madenciliği yapılan bloğun üst bloğunun) hash'i. `submit_nonce` çağrısına değiştirilmeden geri verilmelidir; uyuşmazlık bayat olarak reddedilir
- `target_quality`: Kalite eşiği (şu anda uint64_max, filtreleme yok)
- `minimum_compression_level`: Kabul edilen minimum ölçeklendirme seviyesi
- `target_compression_level`: Önerilen ölçeklendirme seviyesi

**Hata Kodları**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Düğüm blokları içe aktarıyor veya yeniden indeksliyor (normal ağ senkronizasyonu sırasında oluşmaz)

**Örnek**:
```bash
bitcoin-cli get_mining_info
```

**Uygulama**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategori**: mining

**Cüzdan Gerekli**: Evet (özel anahtarlar için)

**Amaç**: Bir PoCX madencilik çözümü gönderir. Kanıtı doğrular, zaman bükülmüş dövme için kuyruğa alır ve planlanan zamanda otomatik olarak blok oluşturur.

**Parametreler**:
1. `block_hash` (string hex, gerekli) - Mevcut zincir ucunun hash'i (`get_mining_info` yanıtındaki `block_hash`)
2. `height` (sayısal, gerekli) - Madenciliği yapılan bloğun yüksekliği (`get_mining_info` yanıtındaki `height`)
3. `generation_signature` (string hex, gerekli) - Üretim imzası (64 karakter)
4. `base_target` (sayısal, gerekli) - Bu blok için temel hedef
5. `account_id` (string hex, gerekli) - Hesap kimliği (tam 40 hex karakter = 20 bayt; adres kabul edilmez)
6. `seed` (string hex, gerekli) - Plot seed'i (64 hex karakter = 32 bayt)
7. `nonce` (sayısal, gerekli) - Madencilik nonce'u
8. `compression` (sayısal, gerekli) - Plot'un ölçeklendirme seviyesi; `get_mining_info` yanıtındaki `minimum_compression_level`..`target_compression_level` aralığında olmalıdır (şu anda 1-2)
9. `raw_quality` (sayısal, gerekli) - Madencinin hesapladığı kalite (bilgi amaçlıdır; düğüm yeniden hesaplar)
10. `coinbase_outputs` (dizi, isteğe bağlı) - Havuz ödeme paylaşımı `[{"address": "...", "amount_sat": n}, ...]`; kalan (dağıtılmamış ödül ile tüm ücretler) etkin imzalayana gider. Verilmezse = etkin imzalayana tek çıktı

**Dönüş Değerleri** (başarılı):
```jsonc
{
  "raw_quality": 120,       // kanıt doğrulamasından gelen ham kalite
  "poc_time": 45            // zaman bükülmüş dövme süresi (saniye)
}
```

`accepted` alanı yoktur. Reddedildiğinde RPC bir JSON nesnesi **döndürmez** — bir `JSONRPCError` fırlatır (aşağıdaki Hata Kodlarına bakın).

**Doğrulama Adımları**:
1. **Format Doğrulaması** (hızlı başarısızlık):
   - Hesap Kimliği: tam 40 hex karakter
   - Seed: tam 64 hex karakter
2. **Bağlam Doğrulaması**:
   - Blok hash'i mevcut uç ile eşleşmeli
   - Yükseklik mevcut uç + 1 ile eşleşmeli
   - Üretim imzası mevcut ile eşleşmeli
   - Temel hedef mevcut ile eşleşmeli
3. **Cüzdan Doğrulaması**:
   - Etkin imzalayanı belirle (aktif atamaları kontrol et)
   - Cüzdanın etkin imzalayan için özel anahtara sahip olduğunu doğrula
4. **Kanıt Doğrulaması** (pahalı):
   - Sıkıştırma sınırları ile PoCX kanıtını doğrula
   - Ham kaliteyi hesapla
5. **Zamanlayıcı Gönderimi**:
   - Zaman bükülmüş dövme için nonce'u kuyruğa al
   - Blok forge_time'da otomatik olarak oluşturulacak

**Hata Kodları** (`JSONRPCError` olarak fırlatılır):
- `RPC_INVALID_PARAMETER`: Geçersiz format (account_id, seed), yükseklik uyuşmazlığı (`"Invalid height: expected X, got Y"`), [minimum, hedef] aralığı dışında sıkıştırma seviyesi veya hatalı biçimlendirilmiş `coinbase_outputs` girdisi
- `RPC_VERIFY_REJECTED`: Blok hash'i uyuşmazlığı, üretim imzası uyuşmazlığı, temel hedef uyuşmazlığı veya kanıt doğrulama başarısız
- `RPC_INVALID_ADDRESS_OR_KEY`: Etkin imzalayan için özel anahtar yok veya `coinbase_outputs` içinde geçersiz adres
- `RPC_TYPE_ERROR`: `coinbase_outputs` içinde `amount_sat` aralık dışında
- `RPC_WALLET_UNLOCK_NEEDED`: Etkin imzalayanın anahtarını tutan cüzdan kilitli (`walletpassphrase` ile kilidini açın)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Gönderim kuyruğu dolu
- `RPC_INTERNAL_ERROR`: PoCX zamanlayıcısını başlatma başarısız

**Kanıt Doğrulama Hata Kodları** (bir `RPC_VERIFY_REJECTED` hatasının `PoCX validation failed: ...` mesajındaki `error_code`; `-2`, `-107` ve `-108` yalnızca blok doğrulamasında oluşur, `submit_nonce` bunları asla döndürmez):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Örnek**:
```bash
bitcoin-cli submit_nonce \
  "blockhash..." \
  12345 \
  "gensig..." \
  18325193796 \
  "1234567890abcdef1234567890abcdef12345678" \
  "seed..." \
  999888777 \
  1 \
  123456789
```

**Notlar**:
- Gönderim asenkron - RPC hemen döner, blok daha sonra dövülür
- Zaman Bükme, ağ genelinde plot taramaya izin vermek için iyi çözümleri geciktirir
- Atama sistemi: plot atanmışsa, cüzdan dövme adresi anahtarına sahip olmalı
- Sıkıştırma sınırları blok yüksekliğine göre dinamik olarak ayarlanır

**Uygulama**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Atama RPC'leri

### get_assignment

**Kategori**: mining
**Cüzdan Gerekli**: Hayır

**Amaç**: Bir plot adresi için dövme atama durumunu sorgular. Salt okunur, cüzdan gerekmez.

**Parametreler**:
1. `plot_address` (string, gerekli) - Plot adresi (bech32 P2WPKH formatı)
2. `height` (sayısal, isteğe bağlı) - Sorgulanacak blok yüksekliği (varsayılan: mevcut uç)

**Dönüş Değerleri** (atama yok):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Dönüş Değerleri** (aktif atama):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": false
}
```

**Dönüş Değerleri** (iptal ediliyor):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "REVOKING",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": true,
  "revocation_txid": "def456...",
  "revocation_height": 12300,
  "revocation_effective_height": 13020
}
```

**Dönüş Değerleri** (mempool'da bekleyen işlem, yukarıdakilerden herhangi birine eklenir):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": "",
  "pending": {
    "type": "assignment",
    "txid": "abc123...",
    "forging_address": "pocx1qforger..."
  }
}
```

`pending` yalnızca `height` verilmediğinde ve mempool'da plot için onaylanmamış bir atama veya iptal bulunduğunda görünür. `type` değeri `"assignment"` veya `"revocation"` olur; `forging_address` yalnızca atama için bulunur. Diğer tüm alanlar onaylanmış görünümü yansıtmaya devam eder.

**Atama Durumları**:
- `UNASSIGNED`: Atama yok
- `ASSIGNING`: Atama işlemi onaylandı, aktivasyon gecikmesi devam ediyor
- `ASSIGNED`: Atama aktif, dövme hakları devredildi
- `REVOKING`: İptal işlemi onaylandı, gecikme geçene kadar hala aktif
- `REVOKED`: İptal tamamlandı, dövme hakları plot sahibine döndü

**Hata Kodları**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Geçersiz adres veya P2WPKH (bech32) değil

**Örnek**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Uygulama**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategori**: wallet
**Cüzdan Gerekli**: Evet (yüklenmiş ve kilidi açık olmalı)

**Amaç**: Dövme haklarını başka bir adrese (örn., madencilik havuzu) devretmek için dövme atama işlemi oluşturur.

**Parametreler**:
1. `plot_address` (string, gerekli) - Plot sahibi adresi (özel anahtara sahip olmalı, P2WPKH bech32)
2. `forging_address` (string, gerekli) - Dövme haklarının atanacağı adres (P2WPKH bech32)
3. `fee_rate` (sayısal, isteğe bağlı) - BTCX/kvB olarak ücret oranı (varsayılan: `0` → cüzdanın standart minimum ücret tahmini; 10× minRelayFee varsayılanı yalnızca Qt GUI iletişim kutusu için geçerlidir, bu RPC için değil)

**Dönüş Değerleri**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Gereksinimler**:
- Cüzdan yüklenmiş ve kilidi açık
- plot_address için özel anahtar cüzdanda mevcut
- Her iki adres de P2WPKH olmalı (bech32 formatı: pocx1q... mainnet, tpocx1q... testnet)
- Plot adresinin onaylanmış UTXO'ları olmalı (sahipliği kanıtlar)
- Plot UNASSIGNED veya REVOKED olmalı (ASSIGNING, ASSIGNED veya REVOKING durumundaki bir plot reddedilir; önce iptal edin ve iptal gecikmesini bekleyin)

**İşlem Yapısı**:
- Giriş: Plot adresinden UTXO (sahipliği kanıtlar)
- Çıktı: OP_RETURN betiği (46 bayt) = `OP_RETURN` opcode + 1 baytlık push uzunluğu + 44 baytlık veri yükü (`POCX` işareti 4 + plot_address 20 + forging_address 20)
- Çıktı: Para üstü cüzdana döner

**Aktivasyon**:
- Atama onayda ASSIGNING olur
- `nForgingAssignmentDelay` bloktan sonra ASSIGNED olur
- Gecikme, zincir çatalları sırasında hızlı yeniden atamayı önler

**Hata Kodları**:
- `RPC_WALLET_NOT_FOUND`: Cüzdan mevcut değil
- `RPC_WALLET_UNLOCK_NEEDED`: Cüzdan şifreli ve kilitli
- `RPC_WALLET_ERROR`: İşlem oluşturma başarısız (P2WPKH olmayan adres, plot adresinde coin yok, yetersiz bakiye, ücret tahmini, imzalama)
- `RPC_TRANSACTION_REJECTED`: Yerel mempool işlemi reddetti (örn. `plot-not-available-for-assignment`, `assignment-conflict`); cüzdan işlemi terk eder, böylece plot coin'i yeniden harcanabilir olur

`-walletbroadcast=0` ile işlem yalnızca cüzdana kaydedilir, gönderilmez ve mempool kontrolü yapılmaz.

**Örnek**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Uygulama**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategori**: wallet
**Cüzdan Gerekli**: Evet (yüklenmiş ve kilidi açık olmalı)

**Amaç**: Mevcut dövme atamasını iptal eder, dövme haklarını plot sahibine döndürür.

**Parametreler**:
1. `plot_address` (string, gerekli) - Plot adresi (özel anahtara sahip olmalı, P2WPKH bech32)
2. `fee_rate` (sayısal, isteğe bağlı) - BTCX/kvB olarak ücret oranı (varsayılan: `0` → cüzdanın standart minimum ücret tahmini; 10× minRelayFee varsayılanı yalnızca Qt GUI iletişim kutusu için geçerlidir, bu RPC için değil)

**Dönüş Değerleri**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Gereksinimler**:
- Cüzdan yüklenmiş ve kilidi açık
- plot_address için özel anahtar cüzdanda mevcut
- Plot adresi P2WPKH olmalı (bech32 formatı)
- Plot adresinin onaylanmış UTXO'ları olmalı

**İşlem Yapısı**:
- Giriş: Plot adresinden UTXO (sahipliği kanıtlar)
- Çıktı: OP_RETURN betiği (26 bayt) = `OP_RETURN` opcode + 1 baytlık push uzunluğu + 24 baytlık veri yükü (`XCOP` işareti 4 + plot_address 20)
- Çıktı: Para üstü cüzdana döner

**Etki**:
- İptal onaylandığında durum REVOKING'e geçer (o zamana kadar `get_assignment` bunu `pending` olarak bildirir)
- Dövme adresi gecikme süresi boyunca hala dövebilir
- `nForgingRevocationDelay` bloktan sonra REVOKED olur
- Plot sahibi iptal geçerli olduktan sonra dövebilir
- Sonrasında yeni atama oluşturulabilir

**Hata Kodları**:
- `RPC_WALLET_NOT_FOUND`: Cüzdan mevcut değil
- `RPC_WALLET_UNLOCK_NEEDED`: Cüzdan şifreli ve kilitli
- `RPC_WALLET_ERROR`: İşlem oluşturma başarısız (P2WPKH olmayan adres, plot adresinde coin yok, yetersiz bakiye, ücret tahmini, imzalama)
- `RPC_TRANSACTION_REJECTED`: Yerel mempool işlemi reddetti (örn. `cannot-revoke-inactive`, `revocation-conflict`); cüzdan işlemi terk eder, böylece plot coin'i yeniden harcanabilir olur

`-walletbroadcast=0` ile işlem yalnızca cüzdana kaydedilir, gönderilmez ve mempool kontrolü yapılmaz.

**Örnek**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Notlar**:
- Yalnızca ASSIGNED durumundaki bir plot iptal edilebilir; başka herhangi bir durumda çağrı `RPC_TRANSACTION_REJECTED` ile başarısız olur ve işlem terk edilir
- Gönderildikten sonra iptal geri alınamaz

**Uygulama**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Değiştirilmiş Blok Zinciri RPC'leri

### getdifficulty

**PoCX Değişiklikleri**:
- **Hesaplama**: `reference_base_target / current_base_target`
- **Referans**: 1 TiB ağ kapasitesi (base_target = 36650387592)
- **Yorum**: Tahmini ağ depolama kapasitesi (TiB cinsinden)
  - Örnek: `1.0` = ~1 TiB
  - Örnek: `1024.0` = ~1 PiB
- **PoW'dan Farkı**: Hash gücü değil kapasiteyi temsil eder

**Örnek**:
```bash
bitcoin-cli getdifficulty
# Döndürür: 2048.5 (ağ ~2 PiB)
```

**Uygulama**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX Eklenen Alanlar**:
- `time_since_last_block` (sayısal) - Önceki bloktan bu yana saniye (mediantime'ın yanına eklenir)
- `poc_time` (sayısal) - Zaman bükülmüş dövme süresi (saniye)
- `base_target` (sayısal) - PoCX zorluk temel hedefi
- `generation_signature` (string hex) - Üretim imzası
- `pocx_proof` (nesne):
  - `account_id` (string) - bech32 adresi olarak plot hesabı
  - `seed` (string hex) - Plot seed'i (32 bayt)
  - `nonce` (sayısal) - Madencilik nonce'u
  - `compression` (sayısal) - Kullanılan ölçeklendirme seviyesi
  - `quality` (sayısal) - Talep edilen kalite değeri
- `pubkey` (string hex) - Blok imzalayanın açık anahtarı (33 bayt)
- `signer_address` (string, isteğe bağlı) - Blok imzalayanın adresi (yalnızca pubkey geçerliyse bulunur)
- `signature` (string hex) - Blok imzası (65 bayt)

**PoCX Kaldırılan Alanlar**:
- `nonce`, `bits`, `target` - Kaldırıldı (PoW'a özgü; `mediantime` korunur)

**Örnek**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Uygulama**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX Değişiklikleri**: getblockheader ile aynı, artı tam işlem verisi

**Örnek**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # işlem detaylarıyla ayrıntılı
```

**Uygulama**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX Eklenen Alanlar**:
- `base_target` (sayısal) - Mevcut temel hedef
- `generation_signature` (string hex) - Mevcut üretim imzası

**PoCX Değiştirilen Alanlar**:
- `difficulty` - PoCX hesaplamasını kullanır (kapasite tabanlı)

**PoCX Kaldırılan Alanlar**:
- `bits`, `target` - Kaldırıldı (PoW'a özgü; `mediantime` korunur)

**Örnek**:
```bash
bitcoin-cli getblockchaininfo
```

**Uygulama**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX Eklenen Alanlar** (chainstate başına):
- `base_target` (sayısal) - PoCX zorluk temel hedefi
- `generation_signature` (string hex) - PoCX üretim imzası

**PoCX Kaldırılan Alanlar**:
- `bits`, `target` - Kaldırıldı (PoW'a özgü)

**Uygulama**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX Eklenen Alanlar**:
- `pocx_type` (string, isteğe bağlı) - İşlem bir PoCX OP_RETURN işareti taşıyorsa `assignment` veya `revocation`; aksi halde bulunmaz

**Uygulama**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX Eklenen Alanlar**:
- `generation_signature` (string hex) - Havuz madenciliği için
- `base_target` (sayısal) - Havuz madenciliği için

**PoCX Kaldırılan Alanlar**:
- `target` - Kaldırıldı (yerini `base_target` aldı)
- `noncerange` - Kaldırıldı (PoW'a özgü)
- `bits` - Kaldırıldı (PoW'a özgü)

**Notlar**:
- Blok oluşturma için tam işlem verisi hala dahil
- Havuz sunucuları tarafından koordineli madencilik için kullanılır

**Örnek**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Uygulama**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX Değişiklikleri**:
- Gönderilen blok imza taşımıyorsa, düğüm onu etkin imzalayanın cüzdan anahtarıyla yerinde imzalar (bu anahtarı tutan cüzdan yüklenmiş ve kilidi açık olmalıdır)
- Zaten imzalanmış bir blok olduğu gibi işlenir
- Blok imzalanamazsa `RPC_INVALID_ADDRESS_OR_KEY` fırlatılır

**Uygulama**: `src/rpc/mining.cpp`

---

## Devre Dışı ve Kısıtlanmış RPC'ler

Aşağıdaki PoW'a özgü RPC'ler PoCX modunda devre dışıdır veya kısıtlanmıştır:

### getnetworkhashps
- **Neden**: Hash oranı Kapasite Kanıtına uygulanamaz
- **Alternatif**: Ağ kapasitesi tahmini için `getdifficulty` kullanın

### getmininginfo
- **Neden**: PoW'a özgü bilgi döndürür
- **Alternatif**: `get_mining_info` (PoCX'e özgü) kullanın

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Durum**: Gizli komutlar olarak kullanılabilir (`generatetoaddress`, `generatetodescriptor`, `generateblock` test için regtest'te işlevseldir; `generate`, Bitcoin Core'da olduğu gibi her zaman `RPC_METHOD_NOT_FOUND` döndüren bir taslaktır)
- **Not**: Regtest'te bu komutlar, yerleşik regtest hesabıyla imzalanan deterministik bir sentetik kanıtla blok döver; plot dosyaları ve cüzdan kullanılmaz. Mocktime ayarlıysa (`-mocktime` / `setmocktime`) saat dövme zamanına ilerletilir; aksi halde son tarih geçene kadar çağrı "block not yet forgeable" (blok henüz dövülemez) hatasıyla başarısız olur. Bkz. [Regtest'in Yeniden Yapılandırılması](../../rebuilding-regtest.md)
- **Üretim**: Harici plotter + madenci + `submit_nonce` kullanın

**Uygulama**: `src/rpc/mining.cpp`

---

## Entegrasyon Örnekleri

### Harici Madenci Entegrasyonu

**Temel Madencilik Döngüsü**:
```python
import requests
import time

RPC_URL = "http://user:pass@localhost:8332"

def rpc_call(method, params=[]):
    payload = {
        "jsonrpc": "2.0",
        "id": "miner",
        "method": method,
        "params": params
    }
    response = requests.post(RPC_URL, json=payload).json()
    if response.get("error"):
        raise RuntimeError(f"{response['error']['code']}: {response['error']['message']}")
    return response["result"]

# Madencilik döngüsü
while True:
    # 1. Madencilik parametrelerini al
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Plot dosyalarını tara (harici uygulama)
    best_nonce = scan_plots(gen_sig, height)

    # 3. En iyi çözümü gönder (reddedilirse rpc_call RuntimeError fırlatır)
    try:
        result = rpc_call("submit_nonce", [
            info["block_hash"],
            height,
            gen_sig,
            base_target,
            best_nonce["account_id"],
            best_nonce["seed"],
            best_nonce["nonce"],
            best_nonce["compression"],
            best_nonce["raw_quality"]
        ])
        print(f"Solution accepted! Quality: {result['raw_quality']}, "
              f"Forge time: {result['poc_time']}s")
    except RuntimeError as e:
        print(f"Rejected: {e}")

    # 4. Sonraki bloğu bekle
    time.sleep(10)  # Yoklama aralığı
```

---

### Havuz Entegrasyon Deseni

**Havuz Sunucu İş Akışı**:
1. Madenciler havuz adresine dövme atamaları oluşturur
2. Havuz, dövme adresi anahtarlarına sahip cüzdan çalıştırır
3. Havuz `get_mining_info` çağırır ve madencilere dağıtır
4. Madenciler çözümleri havuz üzerinden gönderir (doğrudan zincire değil)
5. Havuz doğrular ve havuzun anahtarlarıyla `submit_nonce` çağırır
6. Havuz, havuz politikasına göre ödülleri dağıtır

**Atama Yönetimi**:
```bash
# Madenci atama oluşturur (madencinin cüzdanından)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Aktivasyonu bekle (30 blok mainnet)

# Havuz atama durumunu kontrol eder
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Havuz artık bu plot için nonce gönderebilir
# (havuz cüzdanı pocx1qpool... özel anahtarına sahip olmalı)
```

---

### Blok Gezgini Sorguları

**PoCX Blok Verisini Sorgulama**:
```bash
# En son bloğu al
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# PoCX kanıtı ile blok detaylarını al
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# PoCX'e özgü alanları çıkar
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**Atama İşlemlerini Tespit Etme**:
```bash
# OP_RETURN için işlemi tara
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Atama işareti için kontrol et (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Hata Yönetimi

### Yaygın Hata Desenleri

**Yükseklik Uyuşmazlığı** (`RPC_INVALID_PARAMETER` fırlatılır, kod -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Çözüm**: Madencilik bilgisini yeniden al, zincir ilerledi

**Üretim İmzası Uyuşmazlığı** (`RPC_VERIFY_REJECTED` fırlatılır, kod -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Çözüm**: Madencilik bilgisini yeniden al, yeni blok geldi

**Özel Anahtar Yok**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Çözüm**: Plot veya dövme adresi için anahtar içe aktar

**Atama Aktivasyonu Bekliyor**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Çözüm**: Aktivasyon gecikmesinin geçmesini bekle

---

## Kod Referansları

- **Madencilik RPC'leri**: `src/pocx/rpc/mining.cpp`
- **Atama RPC'leri**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blok Zinciri RPC'leri**: `src/rpc/blockchain.cpp`
- **Kanıt Doğrulaması**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Atama Durumu**: `src/pocx/assignments/assignment_state.cpp`
- **İşlem Oluşturma**: `src/pocx/assignments/transactions.cpp`

---

## Çapraz Referanslar

İlgili bölümler:
- [Bölüm 3: Konsensüs ve Madencilik](3-consensus-and-mining.md) - Madencilik süreci detayları
- [Bölüm 4: Dövme Atamaları](4-forging-assignments.md) - Atama sistemi mimarisi
- [Bölüm 6: Ağ Parametreleri](6-network-parameters.md) - Atama gecikme değerleri
- [Bölüm 8: Cüzdan Kılavuzu](8-wallet-guide.md) - Atama yönetimi için GUI

---

[← Önceki: Ağ Parametreleri](6-network-parameters.md) | [📘 İçindekiler](index.md) | [Sonraki: Cüzdan Kılavuzu →](8-wallet-guide.md)
