[← Önceki: RPC Referansı](7-rpc-reference.md) | [📘 İçindekiler](index.md)

---

# Bölüm 8: Cüzdan ve Arayüz Kullanım Kılavuzu

Bitcoin-PoCX Qt cüzdanı ve dövme atama yönetimi için eksiksiz kılavuz.

---

## İçindekiler

1. [Genel Bakış](#genel-bakış)
2. [Para Birimi Birimleri](#para-birimi-birimleri)
3. [Dövme Atama Penceresi](#dövme-atama-penceresi)
4. [İşlem Geçmişi](#i̇şlem-geçmişi)
5. [Adres Gereksinimleri](#adres-gereksinimleri)
6. [Madencilik Entegrasyonu](#madencilik-entegrasyonu)
7. [Sorun Giderme](#sorun-giderme)
8. [Güvenlik En İyi Uygulamaları](#güvenlik-en-i̇yi-uygulamaları)

---

## Genel Bakış

### Bitcoin-PoCX Cüzdan Özellikleri

Bitcoin-PoCX Qt cüzdanı (`bitcoin-qt`) şunları sağlar:
- Standart Bitcoin Core cüzdan işlevselliği (gönderme, alma, işlem yönetimi)
- **Dövme Atama Yöneticisi**: Plot atamalarını oluşturma/iptal etme için GUI
- **Madencilik Özellikleri**: Madencilik RPC'leri ve dövme atamaları, `ENABLE_POCX=ON` ile derlendiğinde her zaman kullanılabilir
- **İşlem Geçmişi**: Atama ve iptal işlemi görüntüleme

### Cüzdanı Başlatma

**Yalnızca Düğüm** (madencilik yok):
```bash
./build/bin/bitcoin-qt
```

**RPC ile** (harici madenciler için):
```bash
./build/bin/bitcoin-qt -server
```

**Komut Satırı Alternatifi**:
```bash
./build/bin/bitcoind
```

### Madencilik Gereksinimleri

**Madencilik İşlemleri İçin**:
- P2WPKH adresleri ve özel anahtarlara sahip cüzdan
- Plot üretimi için harici plotter (`pocx_plotter`)
- Madencilik için harici madenci (`pocx_miner`)

**Havuz Madenciliği İçin**:
- Havuz adresine dövme ataması oluştur
- Havuz sunucusunda cüzdan gerekmez (havuz anahtarları yönetir)

---

## Para Birimi Birimleri

### Birim Görüntüleme

Bitcoin-PoCX **BTCX** para birimi birimini kullanır (BTC değil):

| Birim | Satoshi | Görüntüleme |
|-------|---------|-------------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100000000 sat |

**GUI Ayarları**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Dövme Atama Penceresi

### Pencereye Erişim

**Araç Çubuğu Sekmesi**: Ana araç çubuğundaki madencilik simgesi (`ENABLE_POCX=ON` ile derlendiğinde görünür)
**Pencere Boyutu**: 600×450 piksel

### Pencere Modları

#### Mod 1: Atama Oluşturma

**Amaç**: Plot sahipliğini koruyarak dövme haklarını havuza veya başka bir adrese devretme.

**Kullanım Alanları**:
- Havuz madenciliği (havuz adresine ata)
- Soğuk depolama (madencilik anahtarı plot sahipliğinden ayrı)
- Paylaşılan altyapı (sıcak cüzdana devret)

**Gereksinimler**:
- Plot adresi (P2WPKH bech32, özel anahtara sahip olmalı)
- Dövme adresi (P2WPKH bech32, plot adresinden farklı)
- Cüzdan kilidi açık (şifreliyse)
- Plot adresinin onaylanmış UTXO'ları var

**Adımlar**:
1. "Create Assignment" (Atama Oluştur) modunu seç
2. Açılır listeden plot adresini seç veya manuel gir
3. Dövme adresini gir (havuz veya temsilci)
4. "Send Assignment" (Atama Gönder) düğmesine tıkla (girişler geçerli olduğunda düğme etkin)
5. İşlem hemen yayınlanır
6. `nForgingAssignmentDelay` bloktan sonra atama aktif olur:
   - Mainnet/Testnet: 30 blok (~1 saat)
   - Regtest: 4 blok (~8 dakika 120s aralıkta)

**İşlem Ücreti**: GUI'de 10× `minRelayFee` olarak sabittir; `create_assignment` / `revoke_assignment` RPC'leri isteğe bağlı bir `fee_rate` kabul eder

**İşlem Yapısı**:
- Giriş: Plot adresinden UTXO (sahipliği kanıtlar)
- OP_RETURN çıktısı (46 baytlık betik, 44 baytlık veri yükü): `POCX` işareti + plot_address + forging_address
- Para üstü çıktısı: Cüzdana döner

#### Mod 2: Atama İptali

**Amaç**: Dövme atamasını iptal et ve hakları plot sahibine döndür.

**Gereksinimler**:
- Plot adresi (özel anahtara sahip olmalı)
- Cüzdan kilidi açık (şifreliyse)
- Plot adresinin onaylanmış UTXO'ları var

**Adımlar**:
1. "Revoke Assignment" (Atamayı İptal Et) modunu seç
2. Plot adresini seç
3. "Send Revocation" (İptal Gönder) düğmesine tıkla
4. İşlem hemen yayınlanır
5. `nForgingRevocationDelay` bloktan sonra iptal geçerli olur:
   - Mainnet/Testnet: 720 blok (~24 saat)
   - Regtest: 8 blok (~16 dakika 120s aralıkta)

**Etki**:
- Dövme adresi gecikme süresi boyunca hala dövebilir
- Plot sahibi iptal tamamlandıktan sonra hakları geri alır
- Ardından yeni atama oluşturulabilir

**İşlem Yapısı**:
- Giriş: Plot adresinden UTXO (sahipliği kanıtlar)
- OP_RETURN çıktısı (26 baytlık betik, 24 baytlık veri yükü): `XCOP` işareti + plot_address
- Para üstü çıktısı: Cüzdana döner

#### Mod 3: Atama Durumunu Kontrol Et

**Amaç**: Herhangi bir plot adresi için mevcut atama durumunu sorgula.

**Gereksinimler**: Yüklü bir cüzdan (salt okunur, özel anahtar veya kilit açma gerekmez). Cüzdan olmadan `bitcoin-cli get_assignment` kullanın.

**Adımlar**:
1. "Check Assignment Status" (Atama Durumunu Kontrol Et) modunu seç
2. Plot adresini gir
3. "Check Status" (Durumu Kontrol Et) düğmesine tıkla
4. Durum kutusu detaylarla mevcut durumu görüntüler

**Durum Göstergeleri** (renk kodlu):

**Gri - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Turuncu - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Yeşil - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Kırmızı-Turuncu - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Kırmızı - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## İşlem Geçmişi

### Atama İşlemi Görüntüleme

**Tür**: "Assignment" (Atama)
**Simge**: Madencilik simgesi (madencilik yapılmış bloklarla aynı)

**Adres Sütunu**: Plot adresi (dövme hakları atanan adres)
**Miktar Sütunu**: İşlem ücreti (negatif, giden işlem)
**Durum Sütunu**: Onay sayısı (0-6+)

**Detaylar** (tıklandığında):
- İşlem kimliği
- Atama plot adresi
- Atama dövme adresi (OP_RETURN'dan ayrıştırılmış)
- Atama aktivasyon yüksekliği (onaylanana kadar "Pending confirmation")
- İşlem ücreti
- Zaman damgası

### İptal İşlemi Görüntüleme

**Tür**: "Revocation" (İptal)
**Simge**: Madencilik simgesi

**Adres Sütunu**: Plot adresi
**Miktar Sütunu**: İşlem ücreti (negatif)
**Durum Sütunu**: Onay sayısı

**Detaylar** (tıklandığında):
- İşlem kimliği
- İptal plot adresi
- İptal geçerlilik yüksekliği
- İşlem ücreti
- Zaman damgası

### İşlem Filtreleme

**Mevcut Filtreler**:
- "All" (Tümü; varsayılan, atamaları/iptalleri içerir)
- Tarih aralığı
- Minimum miktar
- Adrese göre ara
- İşlem kimliğine göre ara
- Etikete göre ara (adres etiketliyse)

**Not**: Atama/İptal işlemleri şu anda "All" filtresi altında görünür. Özel tür filtresi henüz uygulanmadı.

### İşlem Sıralaması

**Sıralama Düzeni** (arayüz sıralama anahtarına göre):
- Gönderilen (SendToAddress, SendToOther)
- Alınan (RecvWithAddress, RecvFromOther)
- Atama (PoCXAssignment)
- İptal (PoCXRevocation)
- Diğer / Üretilen

---

## Adres Gereksinimleri

### Yalnızca P2WPKH (SegWit v0)

**Dövme işlemleri şunları gerektirir**:
- Bech32 kodlu adresler (mainnet'te "pocx1q", testnet'te "tpocx1q", regtest'te "rpocx1q" ile başlar)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) formatı
- 20 baytlık anahtar hash'i

**DESTEKLENMİYOR**:
- P2PKH (eski, mainnet'te "b" ile başlar)
- P2SH (sarılmış SegWit, mainnet'te "d" ile başlar)
- P2TR (Taproot, "pocx1p" ile başlar)

**Gerekçe**: PoCX blok imzaları, kanıt doğrulaması için belirli witness v0 formatı gerektirir.

### Adres Açılır Liste Filtreleme

**Plot Adresi ComboBox**:
- Cüzdanın alıcı adresleriyle otomatik doldurulur
- P2WPKH olmayan adresleri filtreler
- Gösterim biçimi: etiketliyse "Label (address)", değilse sadece adres
- İlk öğe: manuel giriş için "-- Enter custom address --"

**Manuel Giriş**:
- Girildiğinde formatı doğrular
- Geçerli bech32 P2WPKH olmalı
- Format geçersizse düğme devre dışı

### Doğrulama Hata Mesajları

**Pencere Hataları**:
- "Plot address must be segwit v0 (bech32)"
- Geçersiz bir dövme adresi, Send düğmesini sessizce devre dışı bırakır
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Error: Please enter the wallet passphrase with walletpassphrase first." (RPC'den)

---

## Madencilik Entegrasyonu

### Kurulum Gereksinimleri

**Düğüm Yapılandırması**:
```bash
# bitcoin.conf
server=1
```

**Cüzdan Gereksinimleri**:
- Plot sahipliği için P2WPKH adresleri
- Madencilik için özel anahtarlar (veya atama kullanılıyorsa dövme adresi)
- İşlem oluşturma için onaylanmış UTXO'lar

**Harici Araçlar**:
- `pocx_plotter`: Plot dosyaları oluştur
- `pocx_miner`: Plot'ları tara ve nonce gönder

### İş Akışı

#### Solo Madencilik

1. **Plot Dosyaları Oluştur**:
   ```bash
   pocx_plotter --account <plot_address_hash160> --seed <32_bytes> --nonces <count>
   ```

2. **Düğümü Başlat** (RPC etkin olarak):
   ```bash
   bitcoin-qt -server
   ```

3. **Madenciyi Yapılandır**:
   - Düğüm RPC uç noktasına yönlendir
   - Plot dosya dizinlerini belirt
   - Hesap kimliğini yapılandır (plot adresinden)

4. **Madenciliği Başlat**:
   ```bash
   pocx_miner --rpc-url http://localhost:8332 --plots /path/to/plots
   ```

5. **İzle**:
   - Madenci her blokta `get_mining_info` çağırır
   - En iyi son tarih için plot'ları tarar
   - Çözüm bulunduğunda `submit_nonce` çağırır
   - Düğüm bloğu otomatik olarak doğrular ve döver

#### Havuz Madenciliği

1. **Plot Dosyaları Oluştur** (solo madencilikle aynı)

2. **Dövme Ataması Oluştur**:
   - Dövme Atama Penceresini aç
   - Plot adresini seç
   - Havuzun dövme adresini gir
   - "Send Assignment" düğmesine tıkla
   - Aktivasyon gecikmesini bekle (mainnet/testnet'te 30 blok)

3. **Madenciyi Yapılandır**:
   - **Havuz** uç noktasına yönlendir (yerel düğüm değil)
   - Havuz zincire `submit_nonce` işlemini yönetir

4. **Havuz İşleyişi**:
   - Havuz cüzdanı dövme adresi özel anahtarlarına sahip
   - Havuz madencilerden gelen gönderimleri doğrular
   - Havuz blok zincirine `submit_nonce` çağırır
   - Havuz, havuz politikasına göre ödülleri dağıtır

### Coinbase Ödülleri

**Atama Yok**:
- Coinbase doğrudan plot sahibi adresine öder
- Plot adresinde bakiye kontrol edin

**Atama İle**:
- Coinbase dövme adresine öder
- Havuz ödülleri alır
- Madenci havuzdan pay alır

**Ödül Programı**:
- Başlangıç: Blok başına 10 BTCX
- Yarılanma: Her 1050000 blokta (~4 yıl)
- Program: 10 → 5 → 2.5 → 1.25 → ...

---

## Sorun Giderme

### Yaygın Sorunlar

#### "Cannot create transactions with watch-only wallet"

**Neden**: Cüzdan, adresi özel anahtar olmadan içe aktarmış
**Çözüm**:
- `importdescriptors` RPC ile özel anahtarı içe aktar (örn. bir `wpkh(<WIF>)` tanımlayıcısı)
- Veya cüzdana ait farklı plot adresi kullan

#### "Cannot create assignment: plot is in ... state"

**Neden**: Plot, UNASSIGNED veya REVOKED durumunda değil
**Çözüm**:
1. Mevcut atamayı iptal et
2. İptal gecikmesini bekle (mainnet/testnet'te 720 blok, regtest'te 8 blok)
3. Yeni atama oluştur

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

**Neden**: Adres P2WPKH bech32 değil
**Çözüm**:
- "pocx1q" (mainnet) veya "tpocx1q" (testnet) ile başlayan adresler kullan
- Gerekirse yeni adres oluştur: `getnewaddress "" "bech32"`

#### "min relay fee not met"

**Neden**: Ağ mempool tıkanıklığı veya iletim için ücret çok düşük
**Çözüm**:
- Ücret oranı parametresini artır
- Mempool temizlenmesini bekle

#### "ASSIGNING - Assignment pending activation"

**Neden**: Aktivasyon gecikmesi henüz geçmedi
**Çözüm**:
- Durumu kontrol et: aktivasyona kaç blok kaldı
- Gecikme süresinin tamamlanmasını bekle

#### "No coins available at the plot address"

**Neden**: Plot adresinin onaylanmış UTXO'su yok
**Çözüm**:
1. Plot adresine fon gönder
2. 1 onay bekle
3. Atama oluşturmayı tekrar dene

### Hata Ayıklama Adımları

1. **Cüzdan Durumunu Kontrol Et**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Adres Sahipliğini Doğrula**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Kontrol: "ismine": true, "solvable": true
   ```

3. **Atama Durumunu Kontrol Et**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Son İşlemleri Görüntüle**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Düğüm Senkronizasyonunu Kontrol Et**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Doğrula: blocks == headers (tam senkronize)
   ```

---

## Güvenlik En İyi Uygulamaları

### Plot Adresi Güvenliği

**Anahtar Yönetimi**:
- Plot adresi özel anahtarlarını güvenli şekilde saklayın
- Atama işlemleri imza ile sahipliği kanıtlar
- Yalnızca plot sahibi atama oluşturabilir/iptal edebilir

**Yedekleme**:
- Cüzdanı düzenli olarak yedekleyin (`backupwallet`)
- wallet.dat'ı güvenli konumda saklayın

### Dövme Adresi Devri

**Güvenlik Modeli**:
- Dövme adresi blok ödüllerini alır
- Dövme adresi blokları imzalayabilir (madencilik)
- Dövme adresi atamayı değiştiremez veya iptal **edemez**
- Plot sahibi tam kontrolü korur

**Kullanım Alanları**:
- **Sıcak Cüzdan Devri**: Plot anahtarı soğuk depoda, dövme anahtarı madencilik için sıcak cüzdanda
- **Havuz Madenciliği**: Havuza devret, plot sahipliğini koru
- **Paylaşılan Altyapı**: Birden fazla madenci, tek dövme adresi

### Ağ Zaman Senkronizasyonu

**Önemi**:
- PoCX konsensüsü doğru zaman gerektirir
- Saat sapması >10s uyarı tetikler
- Saat sapması >15s madenciliği önler

**Çözüm**:
- Sistem saatini NTP ile senkronize tutun
- İzleme: zaman ofseti uyarıları için `bitcoin-cli getnetworkinfo`
- Güvenilir NTP sunucuları kullanın

### Atama Gecikmeleri

**Aktivasyon Gecikmesi** (mainnet/testnet'te 30 blok):
- Zincir çatalları sırasında hızlı yeniden atamayı önler
- Ağın konsensüse ulaşmasını sağlar
- Atlanamaz

**İptal Gecikmesi** (mainnet/testnet'te 720 blok):
- Madencilik havuzları için kararlılık sağlar
- Atama "griefing" saldırılarını önler
- Gecikme sırasında dövme adresi aktif kalır

### Cüzdan Şifreleme

**Şifrelemeyi Etkinleştir**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**İşlemler İçin Kilidi Aç**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**En İyi Uygulamalar**:
- Güçlü parola kullanın (20+ karakter)
- Parolayı düz metin olarak saklamayın
- Atama oluşturduktan sonra cüzdanı kilitleyin

---

## Kod Referansları

**Dövme Atama Penceresi**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
**İşlem Görüntüleme**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
**İşlem Ayrıştırma**: `src/qt/transactionrecord.cpp`
**Cüzdan Entegrasyonu**: `src/pocx/assignments/transactions.cpp`
**Atama RPC'leri**: `src/pocx/rpc/assignments_wallet.cpp`
**GUI Ana**: `src/qt/bitcoingui.cpp`

---

## Çapraz Referanslar

İlgili bölümler:
- [Bölüm 3: Konsensüs ve Madencilik](3-consensus-and-mining.md) - Madencilik süreci
- [Bölüm 4: Dövme Atamaları](4-forging-assignments.md) - Atama mimarisi
- [Bölüm 6: Ağ Parametreleri](6-network-parameters.md) - Atama gecikme değerleri
- [Bölüm 7: RPC Referansı](7-rpc-reference.md) - RPC komut detayları

---

[← Önceki: RPC Referansı](7-rpc-reference.md) | [📘 İçindekiler](index.md)
