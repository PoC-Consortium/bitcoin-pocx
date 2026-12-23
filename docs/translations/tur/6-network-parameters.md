[← Önceki: Zaman Senkronizasyonu](5-timing-security.md) | [📘 İçindekiler](index.md) | [Sonraki: RPC Referansı →](7-rpc-reference.md)

---

# Bölüm 6: Ağ Parametreleri ve Yapılandırma

Tüm ağ türlerinde Bitcoin-PoCX ağ yapılandırması için eksiksiz referans.

---

## İçindekiler

1. [Genesis Blok Parametreleri](#genesis-blok-parametreleri)
2. [Chainparams Yapılandırması](#chainparams-yapılandırması)
3. [Konsensüs Parametreleri](#konsensüs-parametreleri)
4. [Coinbase ve Blok Ödülleri](#coinbase-ve-blok-ödülleri)
5. [Dinamik Ölçeklendirme](#dinamik-ölçeklendirme)
6. [Ağ Yapılandırması](#ağ-yapılandırması)
7. [P2P Protokol Yapılandırması](#p2p-protokol-yapılandırması)
8. [Veri Dizini Yapısı](#veri-dizini-yapısı)

---

## Genesis Blok Parametreleri

### Temel Hedef Hesaplaması

**Formül**: `genesis_base_target = 2^42 / block_time_seconds`

**Gerekçe**:
- Her nonce 256 KiB'ı temsil eder (64 bayt × 4096 scoop)
- 1 TiB = 2^22 nonce (başlangıç ağ kapasitesi varsayımı)
- n nonce için beklenen minimum kalite ≈ 2^64 / n
- 1 TiB için: E(kalite) = 2^64 / 2^22 = 2^42
- Dolayısıyla: base_target = 2^42 / block_time

**Hesaplanan Değerler**:
- Mainnet/Testnet/Signet (120s): `36650387592`
- Regtest (120s): Düşük kapasite kalibrasyon modu kullanır (base_power 2^58)

### Genesis Mesajı

Her ağın kendi genesis mesajı vardır. Ayrıntılar için `src/kernel/chainparams.cpp` dosyasına bakın.

---

## Chainparams Yapılandırması

### Mainnet Parametreleri

**Ağ Kimliği**:
- **Sihirli Baytlar**: `0xa7 0x3c 0x91 0x5e`
- **Varsayılan Port**: `8338`
- **Bech32 HRP**: `pocx`

**Adres Önekleri** (Base58):
- PUBKEY_ADDRESS: `85` (adresler 'b' ile başlar)
- SCRIPT_ADDRESS: `90` (adresler 'd' ile başlar)
- SECRET_KEY: `128`

**Blok Zamanlaması**:
- **Blok Süresi Hedefi**: `120` saniye (2 dakika)
- **Hedef Zaman Aralığı**: `1209600` saniye (14 gün)
- **MAX_FUTURE_BLOCK_TIME**: `15` saniye

**Blok Ödülleri**:
- **Başlangıç Sübvansiyonu**: `10 BTCX`
- **Yarılanma Aralığı**: `1050000` blok (~4 yıl)
- **Yarılanma Sayısı**: sübvansiyon 30. yarılanmada sıfıra ulaşır (29. yarılanma boyunca 1 satoshi)

**Zorluk Ayarlaması**:
- **Yuvarlanan Pencere**: `24` blok
- **Ayarlama**: Her blok
- **Algoritma**: Ağırlıklı hareketli ortalama (Burstcoin tarzı, blok başına ±%20 sınır)

**Atama Gecikmeleri**:
- **Aktivasyon**: `30` blok (~1 saat)
- **İptal**: `720` blok (~24 saat)

### Testnet Parametreleri

**Ağ Kimliği**:
- **Sihirli Baytlar**: `0x6d 0xf2 0x48 0xb4`
- **Varsayılan Port**: `18338`
- **Bech32 HRP**: `tpocx`

**Adres Önekleri** (Base58):
- PUBKEY_ADDRESS: `127`
- SCRIPT_ADDRESS: `132`
- SECRET_KEY: `239`

**Blok Zamanlaması**:
- **Blok Süresi Hedefi**: `120` saniye
- **MAX_FUTURE_BLOCK_TIME**: `15` saniye
- **Minimum Zorluk İzni**: `true`

**Blok Ödülleri**:
- **Başlangıç Sübvansiyonu**: `10 BTCX`
- **Yarılanma Aralığı**: `1050000` blok

**Zorluk Ayarlaması**:
- **Yuvarlanan Pencere**: `24` blok

**Atama Gecikmeleri**:
- **Aktivasyon**: `30` blok (~1 saat)
- **İptal**: `720` blok (~24 saat)

### Regtest Parametreleri

**Ağ Kimliği**:
- **Sihirli Baytlar**: `0xfa 0xbf 0xb5 0xda`
- **Varsayılan Port**: `18444`
- **Bech32 HRP**: `rpocx`

**Adres Önekleri** (Bitcoin uyumlu):
- PUBKEY_ADDRESS: `111`
- SCRIPT_ADDRESS: `196`
- SECRET_KEY: `239`

**Blok Zamanlaması**:
- **Blok Süresi Hedefi**: `120` saniye (regtest'te `generatetoaddress` ile talep üzerine madencilik)
- **Hedef Zaman Aralığı**: `86400` saniye (1 gün)
- **MAX_FUTURE_BLOCK_TIME**: `15` saniye

**Blok Ödülleri**:
- **Başlangıç Sübvansiyonu**: `10 BTCX`
- **Yarılanma Aralığı**: `500` blok

**Zorluk Ayarlaması**:
- **Yuvarlanan Pencere**: `24` blok
- **Minimum Zorluk İzni**: `true`
- **Yeniden Hedefleme Yok**: `true`
- **Düşük Kapasite Kalibrasyonu**: `true` (1 TiB yerine 64 nonce kalibrasyonu ≈ 16 MiB kullanır)

**Atama Gecikmeleri**:
- **Aktivasyon**: `4` blok (~8 dakika 120s aralıkta)
- **İptal**: `8` blok (~16 dakika 120s aralıkta)

### Signet Parametreleri

**Ağ Kimliği**:
- **Sihirli Baytlar**: SHA256d(signet_challenge)'ın ilk 4 baytı
- **Varsayılan Port**: `38333`
- **Bech32 HRP**: `tpocx`

**Blok Zamanlaması**:
- **Blok Süresi Hedefi**: `120` saniye
- **MAX_FUTURE_BLOCK_TIME**: `15` saniye

**Blok Ödülleri**:
- **Başlangıç Sübvansiyonu**: `10 BTCX`
- **Yarılanma Aralığı**: `1050000` blok

**Zorluk Ayarlaması**:
- **Yuvarlanan Pencere**: `24` blok

---

## Konsensüs Parametreleri

### Zamanlama Parametreleri

**MAX_FUTURE_BLOCK_TIME**: `15` saniye
- PoCX'e özgü (Bitcoin 2 saat kullanır)
- Gerekçe: PoC zamanlaması neredeyse gerçek zamanlı doğrulama gerektirir
- 15s'den fazla gelecekteki bloklar reddedilir

**Zaman Ofseti Uyarısı**: `10` saniye
- Düğüm saati ağ zamanından >10s saptığında operatörler uyarılır
- Uygulama yok, yalnızca bilgilendirme

**Blok Süresi Hedefleri**:
- Tüm ağlar: `120` saniye

**TIMESTAMP_WINDOW**: `15` saniye (MAX_FUTURE_BLOCK_TIME'a eşit)

**Uygulama**: `src/chain.h`, `src/validation.cpp`

### Zorluk Ayarlama Parametreleri

**Yuvarlanan Pencere Boyutu**: `24` blok (tüm ağlar)
- Son temel hedeflerin ağırlıklı hareketli ortalaması (Burstcoin tarzı); pencerenin ölçülen zaman aralığıyla ölçeklenir
- Her blokta ayarlama
- Kapasite değişikliklerine duyarlı

**Uygulama**: `src/consensus/params.h`, `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()`

### Atama Sistemi Parametreleri

**nForgingAssignmentDelay** (aktivasyon gecikmesi):
- Mainnet: `30` blok (~1 saat)
- Testnet: `30` blok (~1 saat)
- Regtest: `4` blok (~8 dakika 120s aralıkta)

**nForgingRevocationDelay** (iptal gecikmesi):
- Mainnet: `720` blok (~24 saat)
- Testnet: `720` blok (~24 saat)
- Regtest: `8` blok (~16 dakika 120s aralıkta)

**Gerekçe**:
- Aktivasyon gecikmesi blok yarışları sırasında hızlı yeniden atamayı önler
- İptal gecikmesi kararlılık sağlar ve kötüye kullanımı önler

**Uygulama**: `src/consensus/params.h`

---

## Coinbase ve Blok Ödülleri

### Blok Sübvansiyon Programı

**Başlangıç Sübvansiyonu**: `10 BTCX` (tüm ağlar)

**Yarılanma Programı**:
- Her `1050000` blokta (mainnet/testnet)
- Her `500` blokta (regtest)
- Sübvansiyon 30. yarılanmada sıfıra ulaşır (mainnet/testnet'te blok 31500000)

**Yarılanma İlerlemesi**:
```
Yarılanma 0: 10.00000000 BTCX (bloklar 0 - 1049999)
Yarılanma 1:  5.00000000 BTCX (bloklar 1050000 - 2099999)
Yarılanma 2:  2.50000000 BTCX (bloklar 2100000 - 3149999)
Yarılanma 3:  1.25000000 BTCX (bloklar 3150000 - 4199999)
...
```

**Toplam Arz**: ~21 milyon BTCX (Bitcoin ile aynı)

### Coinbase Çıktı Kuralları

**Ödeme Hedefi**:
- **Atama Yok**: Coinbase plot adresine öder (proof.account_id)
- **Atama İle**: Coinbase dövme adresine öder (etkin imzalayan)

**Çıktı Formatı**: Varsayılan olarak P2WPKH
- Varsayılan: etkin imzalayana tek bir P2WPKH (bech32 SegWit v0) çıktısı
- İsteğe bağlı `coinbase_outputs` paylaşımı (bkz. `submit_nonce`): önce listelenen çıktılar ödenir, kalan etkin imzalayana gider
- Konsensüs tarafından zorunlu kılınmaz: blok doğrulaması coinbase hedefini kontrol etmez

**Atama Çözümlemesi**:
```cpp
effective_signer = GetEffectiveSigner(plot_address, height, view.GetForgingAssignment(plot_address, height));
coinbase_script = P2WPKH(effective_signer);
```

**Uygulama**: `src/pocx/mining/block_builder.cpp:BuildBlock()`

---

## Dinamik Ölçeklendirme

### Ölçeklendirme Sınırları

**Amaç**: Ağ olgunlaştıkça kapasite enflasyonunu önlemek için plot üretim zorluğunu artırır

**Yapı**:
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Kabul edilen minimum seviye
    uint32_t nPoCXTargetCompression;  // Önerilen seviye
};
```

**İlişki**: `target = min + 1` (her zaman minimumun bir seviye üstünde)

### Ölçeklendirme Artış Programı

Ölçeklendirme seviyeleri, yarılanma aralıklarına dayalı, **üstel olarak aralıklanmış bir programa** göre artar:

| Zaman Dönemi | Blok Yüksekliği | Yarılanmalar | Min | Hedef |
|--------------|-----------------|--------------|-----|-------|
| Yıl 0-4 | 0 ile 1049999 | 0 | X1 | X2 |
| Yıl 4-12 | 1050000 ile 3149999 | 1-2 | X2 | X3 |
| Yıl 12-28 | 3150000 ile 7349999 | 3-6 | X3 | X4 |
| Yıl 28-60 | 7350000 ile 15749999 | 7-14 | X4 | X5 |
| Yıl 60-124 | 15750000 ile 32549999 | 15-30 | X5 | X6 |
| Yıl 124+ | 32550000+ | 31+ | X6 | X7 |

**Anahtar Yükseklikler** (yıllar → yarılanmalar → bloklar):
- Yıl 4: Yarılanma 1, blok 1050000
- Yıl 12: Yarılanma 3, blok 3150000
- Yıl 28: Yarılanma 7, blok 7350000
- Yıl 60: Yarılanma 15, blok 15750000
- Yıl 124: Yarılanma 31, blok 32550000

### Ölçeklendirme Seviyesi Zorluğu

**PoW Ölçeklendirmesi**:
- Ölçeklendirme seviyesi X0: POC2 temel çizgisi (teorik)
- Ölçeklendirme seviyesi X1: XOR-transpose temel çizgisi
- Ölçeklendirme seviyesi Xn: 2^(n-1) × X1 işi gömülü
- Her seviye plot üretim işini iki katına çıkarır

**Ekonomik Uyum**:
- Blok ödülleri yarılanır → plot üretim zorluğu artar
- Güvenlik marjını korur: plot oluşturma maliyeti > arama maliyeti
- Donanım iyileştirmelerinden kaynaklanan kapasite enflasyonunu önler

### Plot Doğrulaması

**Doğrulama Kuralları**:
- Kabul edilen aralık: minimum ≤ ölçeklendirme seviyesi ≤ hedef
- Bu aralığın dışındaki her şey reddedilir (`bad-pocx-compression`)

**Sınır Alımı**:
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
```

**Uygulama**: `src/pocx/consensus/params.h:GetPoCXCompressionBounds()`, `src/pocx/consensus/params.cpp`

---

## Ağ Yapılandırması

### Seed Düğümler ve DNS Seed'leri

**Durum**: Aktif (ana ağ 3 Mayıs 2026'dan beri yayında)

**Ana Ağ DNS Seed'leri**:
- `seeds.bitcoin-pocx.org`
- `bitcoin-pocx.bootseed.net`

**Testnet DNS Seed'leri**:
- `testnet.seeds.bitcoin-pocx.org`

**Yapılandırma**:
- Sabit seed'ler `src/pocx/pocx_seeds.h` içinde gönderilir (BIP155 formatı)
- `-addnode` ile manuel eş bağlantıları da desteklenir

**Uygulama**: `src/kernel/chainparams.cpp`

### Kontrol Noktaları

**Kontrol Noktaları**: Yok (Bitcoin Core v31 tabanında kontrol noktası mekanizması bulunmaz)

**Minimum Zincir İşi / Assume-Valid**: `nMinimumChainWork` ve `defaultAssumeValid` şu anda mainnet ve testnet'te ayarlanmamıştır (sıfır)

---

## P2P Protokol Yapılandırması

### Protokol Sürümü

**Temel**: Bitcoin Core v31.3 protokolü
- **Protokol Sürümü**: Bitcoin Core'dan miras
- **Servis Bitleri**: Standart Bitcoin servisleri
- **Mesaj Türleri**: Standart Bitcoin P2P mesajları

**PoCX Uzantıları**:
- Blok başlıkları PoCX'e özgü alanlar içerir
- Blok mesajları PoCX kanıt verisini içerir
- Doğrulama kuralları PoCX konsensüsünü uygular

**Uyumluluk**: PoCX düğümleri Bitcoin PoW düğümleriyle uyumsuz (farklı konsensüs)

**Uygulama**: `src/protocol.h`, `src/net_processing.cpp`

---

## Veri Dizini Yapısı

### Varsayılan Dizin

**Konum**: `.bitcoin-pocx/` (Bitcoin Core'dan ayrı)
- Linux: `~/.bitcoin-pocx/`
- macOS: `~/Library/Application Support/Bitcoin-PocX/`
- Windows: `%LOCALAPPDATA%\Bitcoin-PocX\` (zaten mevcutsa `%APPDATA%\Bitcoin-PocX\` kullanılır)

### Dizin İçeriği

```
.bitcoin-pocx/
├── blocks/              # Blok verisi
│   ├── blk*.dat        # Blok dosyaları
│   ├── rev*.dat        # Geri alma verisi
│   └── index/          # Blok indeksi (LevelDB)
├── chainstate/         # UTXO kümesi + dövme atamaları (LevelDB)
├── wallets/            # Cüzdan dosyaları
│   └── wallet.dat      # Varsayılan cüzdan
├── bitcoin.conf        # Yapılandırma dosyası
├── debug.log           # Hata ayıklama günlüğü
├── peers.dat           # Eş adresleri
├── mempool.dat         # Mempool kalıcılığı
└── banlist.dat         # Yasaklı eşler
```

### Bitcoin'den Temel Farklar

**Chainstate Veritabanı**:
- Standart: UTXO kümesi
- **PoCX Eklemesi**: Dövme atama durumu
- Atomik güncellemeler: UTXO + atamalar birlikte güncellenir
- Atamalar için yeniden düzenleme güvenli geri alma verisi

**Blok Dosyaları**:
- Standart Bitcoin blok formatı
- **PoCX Eklemesi**: PoCX kanıt alanlarıyla genişletilmiş (account_id, seed, nonce, compression, quality, imza, pubkey)

### Yapılandırma Dosyası Örneği

**bitcoin.conf**:
```ini
# Ağ seçimi
#testnet=1
#regtest=1

# RPC ayarları
server=1
rpcuser=yourusername
rpcpassword=yourpassword
rpcallowip=127.0.0.1
rpcport=8332

# Bağlantı ayarları
listen=1
port=8338
maxconnections=125
```

---

## Kod Referansları

- **Chainparams**: `src/kernel/chainparams.cpp`
- **Konsensüs Parametreleri**: `src/consensus/params.h`
- **Sıkıştırma Sınırları**: `src/pocx/consensus/params.h`, `src/pocx/consensus/params.cpp`
- **Genesis Temel Hedef Hesaplaması**: `src/pocx/consensus/params.cpp`
- **Coinbase Ödeme Mantığı**: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- **Atama Durumu Depolama**: `src/coins.h`, `src/coins.cpp` (CCoinsViewCache uzantıları)

---

## Çapraz Referanslar

İlgili bölümler:
- [Bölüm 2: Plot Formatı](2-plot-format.md) - Plot üretiminde ölçeklendirme seviyeleri
- [Bölüm 3: Konsensüs ve Madencilik](3-consensus-and-mining.md) - Ölçeklendirme doğrulaması, atama sistemi
- [Bölüm 4: Dövme Atamaları](4-forging-assignments.md) - Atama gecikme parametreleri
- [Bölüm 5: Zamanlama Güvenliği](5-timing-security.md) - MAX_FUTURE_BLOCK_TIME gerekçesi

---

[← Önceki: Zaman Senkronizasyonu](5-timing-security.md) | [📘 İçindekiler](index.md) | [Sonraki: RPC Referansı →](7-rpc-reference.md)
