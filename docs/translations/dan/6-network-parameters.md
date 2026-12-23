[← Forrige: Tidssynkronisering](5-timing-security.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: RPC-reference →](7-rpc-reference.md)

---

# Kapitel 6: Netværksparametre og konfiguration

Komplet reference til Bitcoin-PoCX-netværkskonfiguration på tværs af alle netværkstyper.

---

## Indholdsfortegnelse

1. [Genesis-blokparametre](#genesis-blokparametre)
2. [Chainparams-konfiguration](#chainparams-konfiguration)
3. [Konsensusparametre](#konsensusparametre)
4. [Coinbase og blokbelønninger](#coinbase-og-blokbelønninger)
5. [Dynamisk skalering](#dynamisk-skalering)
6. [Netværkskonfiguration](#netværkskonfiguration)
7. [P2P-protokolkonfiguration](#p2p-protokolkonfiguration)
8. [Datamappestruktur](#datamappestruktur)

---

## Genesis-blokparametre

### Base target-beregning

**Formel**: `genesis_base_target = 2^42 / block_time_seconds`

**Rationale**:
- Hver nonce repræsenterer 256 KiB (64 bytes × 4096 scoops)
- 1 TiB = 2^22 nonces (startnetværkskapacitetsantagelse)
- Forventet minimumskvalitet for n nonces ≈ 2^64 / n
- For 1 TiB: E(quality) = 2^64 / 2^22 = 2^42
- Derfor: base_target = 2^42 / block_time

**Beregnede værdier**:
- Mainnet/Testnet/Signet (120s): `36650387592`
- Regtest (120s): Bruger lavkapacitetskalibreringstilstand (base_power 2^58)

### Genesis-meddelelse

Hvert netværk har sin egen genesis-meddelelse. Se `src/kernel/chainparams.cpp` for detaljer.

---

## Chainparams-konfiguration

### Mainnet-parametre

**Netværksidentitet**:
- **Magic bytes**: `0xa7 0x3c 0x91 0x5e`
- **Standardport**: `8338`
- **Bech32 HRP**: `pocx`

**Adressepræfikser** (Base58):
- PUBKEY_ADDRESS: `85` (adresser starter med 'b')
- SCRIPT_ADDRESS: `90` (adresser starter med 'd')
- SECRET_KEY: `128`

**Bloktiming**:
- **Bloktidsmål**: `120` sekunder (2 minutter)
- **Måltidsrum**: `1209600` sekunder (14 dage)
- **MAX_FUTURE_BLOCK_TIME**: `15` sekunder

**Blokbelønninger**:
- **Indledende subsidie**: `10 BTCX`
- **Halveringsinterval**: `1050000` blokke (~4 år)
- **Halveringsantal**: subsidien når nul ved halvering 30 (1 satoshi under halvering 29)

**Sværhedsjustering**:
- **Rullende vindue**: `24` blokke
- **Justering**: Hver blok
- **Algoritme**: Vægtet glidende gennemsnit (Burstcoin-stil, ±20% loft pr. blok)

**Assignment-forsinkelser**:
- **Aktivering**: `30` blokke (~1 time)
- **Tilbagekaldelse**: `720` blokke (~24 timer)

### Testnet-parametre

**Netværksidentitet**:
- **Magic bytes**: `0x6d 0xf2 0x48 0xb4`
- **Standardport**: `18338`
- **Bech32 HRP**: `tpocx`

**Adressepræfikser** (Base58):
- PUBKEY_ADDRESS: `127`
- SCRIPT_ADDRESS: `132`
- SECRET_KEY: `239`

**Bloktiming**:
- **Bloktidsmål**: `120` sekunder
- **MAX_FUTURE_BLOCK_TIME**: `15` sekunder
- **Tillad min. sværhedsgrad**: `true`

**Blokbelønninger**:
- **Indledende subsidie**: `10 BTCX`
- **Halveringsinterval**: `1050000` blokke

**Sværhedsjustering**:
- **Rullende vindue**: `24` blokke

**Assignment-forsinkelser**:
- **Aktivering**: `30` blokke (~1 time)
- **Tilbagekaldelse**: `720` blokke (~24 timer)

### Regtest-parametre

**Netværksidentitet**:
- **Magic bytes**: `0xfa 0xbf 0xb5 0xda`
- **Standardport**: `18444`
- **Bech32 HRP**: `rpocx`

**Adressepræfikser** (Bitcoin-kompatible):
- PUBKEY_ADDRESS: `111`
- SCRIPT_ADDRESS: `196`
- SECRET_KEY: `239`

**Bloktiming**:
- **Bloktidsmål**: `120` sekunder (mines on demand via `generatetoaddress` i regtest)
- **Måltidsrum**: `86400` sekunder (1 dag)
- **MAX_FUTURE_BLOCK_TIME**: `15` sekunder

**Blokbelønninger**:
- **Indledende subsidie**: `10 BTCX`
- **Halveringsinterval**: `500` blokke

**Sværhedsjustering**:
- **Rullende vindue**: `24` blokke
- **Tillad min. sværhedsgrad**: `true`
- **Ingen retargeting**: `true`
- **Lavkapacitetskalibrering**: `true` (bruger 64-nonce kalibrering ≈ 16 MiB i stedet for 1 TiB)

**Assignment-forsinkelser**:
- **Aktivering**: `4` blokke (~8 minutter ved 120s-afstand)
- **Tilbagekaldelse**: `8` blokke (~16 minutter ved 120s-afstand)

### Signet-parametre

**Netværksidentitet**:
- **Magic bytes**: Første 4 bytes af SHA256d(signet_challenge)
- **Standardport**: `38333`
- **Bech32 HRP**: `tpocx`

**Bloktiming**:
- **Bloktidsmål**: `120` sekunder
- **MAX_FUTURE_BLOCK_TIME**: `15` sekunder

**Blokbelønninger**:
- **Indledende subsidie**: `10 BTCX`
- **Halveringsinterval**: `1050000` blokke

**Sværhedsjustering**:
- **Rullende vindue**: `24` blokke

---

## Konsensusparametre

### Timingparametre

**MAX_FUTURE_BLOCK_TIME**: `15` sekunder
- PoCX-specifik (Bitcoin bruger 2 timer)
- Rationale: PoC-timing kræver nær-realtidsvalidering
- Blokke mere end 15s i fremtiden afvises

**Tidsforskydningsadvarsel**: `10` sekunder
- Operatører advares, når nodens ur drifter >10s fra netværkstid
- Ingen håndhævelse, kun informativ

**Bloktidsmål**:
- Alle netværk: `120` sekunder

**TIMESTAMP_WINDOW**: `15` sekunder (lig med MAX_FUTURE_BLOCK_TIME)

**Implementering**: `src/chain.h`, `src/validation.cpp`

### Sværhedsjusteringsparametre

**Rullende vinduesstørrelse**: `24` blokke (alle netværk)
- Vægtet glidende gennemsnit af nylige base targets (Burstcoin-stil), skaleret med vinduets målte tidsrum
- Justering ved hver blok
- Responsiv over for kapacitetsændringer

**Implementering**: `src/consensus/params.h`, `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()`

### Assignment-systemparametre

**nForgingAssignmentDelay** (aktiveringsforsinkelse):
- Mainnet: `30` blokke (~1 time)
- Testnet: `30` blokke (~1 time)
- Regtest: `4` blokke (~8 minutter ved 120s-afstand)

**nForgingRevocationDelay** (tilbagekaldelsesforsinkelse):
- Mainnet: `720` blokke (~24 timer)
- Testnet: `720` blokke (~24 timer)
- Regtest: `8` blokke (~16 minutter ved 120s-afstand)

**Rationale**:
- Aktiveringsforsinkelse forebygger hurtig omtildeling under blokvæddeløb
- Tilbagekaldelsesforsinkelse giver stabilitet og forebygger misbrug

**Implementering**: `src/consensus/params.h`

---

## Coinbase og blokbelønninger

### Bloksubsidietidsplan

**Indledende subsidie**: `10 BTCX` (alle netværk)

**Halveringstidsplan**:
- Hver `1050000` blok (mainnet/testnet)
- Hver `500` blok (regtest)
- Subsidien når nul ved halvering 30 (blok 31500000 på mainnet/testnet)

**Halveringsprogression**:
```
Halvering 0: 10.00000000 BTCX (blokke 0 - 1049999)
Halvering 1:  5.00000000 BTCX (blokke 1050000 - 2099999)
Halvering 2:  2.50000000 BTCX (blokke 2100000 - 3149999)
Halvering 3:  1.25000000 BTCX (blokke 3150000 - 4199999)
...
```

**Samlet forsyning**: ~21 millioner BTCX (samme som Bitcoin)

### Coinbase-outputregler

**Betalingsdestination**:
- **Ingen assignment**: Coinbase betaler plotadresse (proof.account_id)
- **Med assignment**: Coinbase betaler forging-adresse (effektiv underskriver)

**Outputformat**: P2WPKH som standard
- Standard: et enkelt P2WPKH-output (bech32 SegWit v0) til den effektive underskriver
- Valgfri `coinbase_outputs`-fordeling (se `submit_nonce`): de angivne outputs betales først, resten går til den effektive underskriver
- Håndhæves ikke af konsensus: blokvalideringen kontrollerer ikke coinbase-destinationen

**Assignment-opløsning**:
```cpp
effective_signer = GetEffectiveSigner(plot_address, height, view.GetForgingAssignment(plot_address, height));
coinbase_script = P2WPKH(effective_signer);
```

**Implementering**: `src/pocx/mining/block_builder.cpp:BuildBlock()`

---

## Dynamisk skalering

### Skaleringsgrænser

**Formål**: Øge sværhedsgraden for plotgenerering, efterhånden som netværket modnes, for at forebygge kapacitetsinflation

**Struktur**:
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum accepteret niveau
    uint32_t nPoCXTargetCompression;  // Anbefalet niveau
};
```

**Forhold**: `target = min + 1` (altid et niveau over minimum)

### Tidsplan for skaleringsforøgelse

Skaleringsniveauer stiger efter en **tidsplan med eksponentielt voksende intervaller** baseret på halveringsintervaller:

| Tidsperiode | Blokhøjde | Halveringer | Min | Mål |
|-------------|-----------|-------------|-----|-----|
| År 0-4 | 0 til 1049999 | 0 | X1 | X2 |
| År 4-12 | 1050000 til 3149999 | 1-2 | X2 | X3 |
| År 12-28 | 3150000 til 7349999 | 3-6 | X3 | X4 |
| År 28-60 | 7350000 til 15749999 | 7-14 | X4 | X5 |
| År 60-124 | 15750000 til 32549999 | 15-30 | X5 | X6 |
| År 124+ | 32550000+ | 31+ | X6 | X7 |

**Nøglehøjder** (år → halveringer → blokke):
- År 4: Halvering 1 ved blok 1050000
- År 12: Halvering 3 ved blok 3150000
- År 28: Halvering 7 ved blok 7350000
- År 60: Halvering 15 ved blok 15750000
- År 124: Halvering 31 ved blok 32550000

### Skaleringsniveausværhedsgrad

**PoW-skalering**:
- Skaleringsniveau X0: POC2-baseline (teoretisk)
- Skaleringsniveau X1: XOR-transpose-baseline
- Skaleringsniveau Xn: 2^(n-1) × X1-arbejde indlejret
- Hvert niveau fordobler plotgenereringsarbejde

**Økonomisk tilpasning**:
- Blokbelønninger halveres → plotgenereringssværhedsgrad stiger
- Opretholder sikkerhedsmargin: plotoprettelsesomkostning > opslagsomkostning
- Forebygger kapacitetsinflation fra hardwareforbedringer

### Plotvalidering

**Valideringsregler**:
- Accepteret interval: minimum ≤ skaleringsniveau ≤ mål
- Alt uden for dette interval afvises (`bad-pocx-compression`)

**Grænsehentning**:
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
```

**Implementering**: `src/pocx/consensus/params.h:GetPoCXCompressionBounds()`, `src/pocx/consensus/params.cpp`

---

## Netværkskonfiguration

### Seed-noder og DNS-seeds

**Status**: Aktiv (mainnet aktivt siden 3. maj 2026)

**Mainnet DNS-seeds**:
- `seeds.bitcoin-pocx.org`
- `bitcoin-pocx.bootseed.net`

**Testnet DNS-seeds**:
- `testnet.seeds.bitcoin-pocx.org`

**Konfiguration**:
- Faste seeds leveret i `src/pocx/pocx_seeds.h` (BIP155-format)
- Manuelle peer-forbindelser understøttes også via `-addnode`

**Implementering**: `src/kernel/chainparams.cpp`

### Checkpoints

**Checkpoints**: Ingen (Bitcoin Core v31-basen har ingen checkpoint-mekanisme)

**Minimum Chain Work / Assume-Valid**: `nMinimumChainWork` og `defaultAssumeValid` er i øjeblikket ikke sat (nul) på mainnet og testnet

---

## P2P-protokolkonfiguration

### Protokolversion

**Base**: Bitcoin Core v31.3-protokol
- **Protokolversion**: Arvet fra Bitcoin Core
- **Servicebits**: Standard Bitcoin-tjenester
- **Meddelelsestyper**: Standard Bitcoin P2P-meddelelser

**PoCX-udvidelser**:
- Blokheadere inkluderer PoCX-specifikke felter
- Blokmeddelelser inkluderer PoCX-bevisdata
- Valideringsregler håndhæver PoCX-konsensus

**Kompatibilitet**: PoCX-noder inkompatible med Bitcoin PoW-noder (forskellig konsensus)

**Implementering**: `src/protocol.h`, `src/net_processing.cpp`

---

## Datamappestruktur

### Standardmappe

**Placering**: `.bitcoin-pocx/` (adskilt fra Bitcoin Core)
- Linux: `~/.bitcoin-pocx/`
- macOS: `~/Library/Application Support/Bitcoin-PocX/`
- Windows: `%LOCALAPPDATA%\Bitcoin-PocX\` (`%APPDATA%\Bitcoin-PocX\` bruges, hvis den allerede findes)

### Mappeindhold

```
.bitcoin-pocx/
├── blocks/              # Blokdata
│   ├── blk*.dat        # Blokfiler
│   ├── rev*.dat        # Undo-data
│   └── index/          # Blokindeks (LevelDB)
├── chainstate/         # UTXO-sæt + forging assignments (LevelDB)
├── wallets/            # Wallet-filer
│   └── wallet.dat      # Standard-wallet
├── bitcoin.conf        # Konfigurationsfil
├── debug.log           # Debug log
├── peers.dat           # Peer-adresser
├── mempool.dat         # Mempool-persistens
└── banlist.dat         # Bannede peers
```

### Vigtige forskelle fra Bitcoin

**Chainstate-database**:
- Standard: UTXO-sæt
- **PoCX-tilføjelse**: Forging assignment-tilstand
- Atomare opdateringer: UTXO + assignments opdateres sammen
- Reorg-sikre undo-data til assignments

**Blokfiler**:
- Standard Bitcoin-blokformat
- **PoCX-tilføjelse**: Udvidet med PoCX-bevisfelter (account_id, seed, nonce, compression, quality, signature, pubkey)

### Konfigurationsfileksempel

**bitcoin.conf**:
```ini
# Netværksvalg
#testnet=1
#regtest=1

# RPC-indstillinger
server=1
rpcuser=yourusername
rpcpassword=yourpassword
rpcallowip=127.0.0.1
rpcport=8332

# Forbindelsesindstillinger
listen=1
port=8338
maxconnections=125
```

---

## Kodereferencer

- **Chainparams**: `src/kernel/chainparams.cpp`
- **Konsensusparametre**: `src/consensus/params.h`
- **Kompressionsgrænser**: `src/pocx/consensus/params.h`, `src/pocx/consensus/params.cpp`
- **Genesis base target-beregning**: `src/pocx/consensus/params.cpp`
- **Coinbase-betalingslogik**: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- **Assignment-tilstandslagring**: `src/coins.h`, `src/coins.cpp` (CCoinsViewCache-udvidelser)

---

## Krydsreferencer

Relaterede kapitler:
- [Kapitel 2: Plotformat](2-plot-format.md) - Skaleringsniveauer i plotgenerering
- [Kapitel 3: Konsensus og mining](3-consensus-and-mining.md) - Skaleringsvalidering, assignment-system
- [Kapitel 4: Forging Assignments](4-forging-assignments.md) - Assignment-forsinkelsesparametre
- [Kapitel 5: Timingsikkerhed](5-timing-security.md) - MAX_FUTURE_BLOCK_TIME-rationale

---

[← Forrige: Tidssynkronisering](5-timing-security.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: RPC-reference →](7-rpc-reference.md)
