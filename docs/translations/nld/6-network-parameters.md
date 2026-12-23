[← Vorige: Tijdsynchronisatie](5-timing-security.md) | [📘 Inhoudsopgave](index.md) | [Volgende: RPC-referentie →](7-rpc-reference.md)

---

# Hoofdstuk 6: Netwerkparameters en configuratie

Volledige referentie voor Bitcoin-PoCX-netwerkconfiguratie over alle netwerktypes.

---

## Inhoudsopgave

1. [Genesisblokparameters](#genesisblokparameters)
2. [Chainparams-configuratie](#chainparams-configuratie)
3. [Consensusparameters](#consensusparameters)
4. [Coinbase en blokbeloningen](#coinbase-en-blokbeloningen)
5. [Dynamische schaling](#dynamische-schaling)
6. [Netwerkconfiguratie](#netwerkconfiguratie)
7. [P2P-protocolconfiguratie](#p2p-protocolconfiguratie)
8. [Datamap-structuur](#datamap-structuur)

---

## Genesisblokparameters

### Base target-berekening

**Formule**: `genesis_base_target = 2^42 / block_time_seconds`

**Rationale**:
- Elke nonce vertegenwoordigt 256 KiB (64 bytes × 4096 scoops)
- 1 TiB = 2^22 nonces (aangenomen startnetwerkcapaciteit)
- Verwachte minimumkwaliteit voor n nonces ≈ 2^64 / n
- Voor 1 TiB: E(kwaliteit) = 2^64 / 2^22 = 2^42
- Daarom: base_target = 2^42 / bloktijd

**Berekende waarden**:
- Mainnet/Testnet/Signet (120s): `36650387592`
- Regtest (120s): Gebruikt lage-capaciteitskalibratiemodus (base_power 2^58)

### Genesisbericht

Elk netwerk heeft zijn eigen genesisbericht. Zie `src/kernel/chainparams.cpp` voor details.

---

## Chainparams-configuratie

### Mainnet-parameters

**Netwerkidentiteit**:
- **Magic bytes**: `0xa7 0x3c 0x91 0x5e`
- **Standaardpoort**: `8338`
- **Bech32 HRP**: `pocx`

**Adresvoorvoegsels** (Base58):
- PUBKEY_ADDRESS: `85` (adressen beginnen met 'b')
- SCRIPT_ADDRESS: `90` (adressen beginnen met 'd')
- SECRET_KEY: `128`

**Bloktiming**:
- **Bloktijddoel**: `120` seconden (2 minuten)
- **Doeltijdspanne**: `1209600` seconden (14 dagen)
- **MAX_FUTURE_BLOCK_TIME**: `15` seconden

**Blokbeloningen**:
- **Initiële subsidie**: `10 BTCX`
- **Halveringsinterval**: `1050000` blokken (~4 jaar)
- **Halveringsaantal**: de subsidie bereikt nul bij halvering 30 (1 satoshi tijdens halvering 29)

**Moeilijkheidsaanpassing**:
- **Rollend venster**: `24` blokken
- **Aanpassing**: Elk blok
- **Algoritme**: Gewogen voortschrijdend gemiddelde (Burstcoin-stijl, ±20% limiet per blok)

**Toewijzingsvertragingen**:
- **Activering**: `30` blokken (~1 uur)
- **Intrekking**: `720` blokken (~24 uur)

### Testnet-parameters

**Netwerkidentiteit**:
- **Magic bytes**: `0x6d 0xf2 0x48 0xb4`
- **Standaardpoort**: `18338`
- **Bech32 HRP**: `tpocx`

**Adresvoorvoegsels** (Base58):
- PUBKEY_ADDRESS: `127`
- SCRIPT_ADDRESS: `132`
- SECRET_KEY: `239`

**Bloktiming**:
- **Bloktijddoel**: `120` seconden
- **MAX_FUTURE_BLOCK_TIME**: `15` seconden
- **Sta minimummoeilijkheid toe**: `true`

**Blokbeloningen**:
- **Initiële subsidie**: `10 BTCX`
- **Halveringsinterval**: `1050000` blokken

**Moeilijkheidsaanpassing**:
- **Rollend venster**: `24` blokken

**Toewijzingsvertragingen**:
- **Activering**: `30` blokken (~1 uur)
- **Intrekking**: `720` blokken (~24 uur)

### Regtest-parameters

**Netwerkidentiteit**:
- **Magic bytes**: `0xfa 0xbf 0xb5 0xda`
- **Standaardpoort**: `18444`
- **Bech32 HRP**: `rpocx`

**Adresvoorvoegsels** (Bitcoin-compatibel):
- PUBKEY_ADDRESS: `111`
- SCRIPT_ADDRESS: `196`
- SECRET_KEY: `239`

**Bloktiming**:
- **Bloktijddoel**: `120` seconden (gemined op aanvraag via `generatetoaddress` in regtest)
- **Doeltijdspanne**: `86400` seconden (1 dag)
- **MAX_FUTURE_BLOCK_TIME**: `15` seconden

**Blokbeloningen**:
- **Initiële subsidie**: `10 BTCX`
- **Halveringsinterval**: `500` blokken

**Moeilijkheidsaanpassing**:
- **Rollend venster**: `24` blokken
- **Sta minimummoeilijkheid toe**: `true`
- **Geen hertargeting**: `true`
- **Lage-capaciteitskalibratie**: `true` (gebruikt 64-nonce kalibratie ≈ 16 MiB in plaats van 1 TiB)

**Toewijzingsvertragingen**:
- **Activering**: `4` blokken (~8 minuten bij 120s-interval)
- **Intrekking**: `8` blokken (~16 minuten bij 120s-interval)

### Signet-parameters

**Netwerkidentiteit**:
- **Magic bytes**: Eerste 4 bytes van SHA256d(signet_challenge)
- **Standaardpoort**: `38333`
- **Bech32 HRP**: `tpocx`

**Bloktiming**:
- **Bloktijddoel**: `120` seconden
- **MAX_FUTURE_BLOCK_TIME**: `15` seconden

**Blokbeloningen**:
- **Initiële subsidie**: `10 BTCX`
- **Halveringsinterval**: `1050000` blokken

**Moeilijkheidsaanpassing**:
- **Rollend venster**: `24` blokken

---

## Consensusparameters

### Timingparameters

**MAX_FUTURE_BLOCK_TIME**: `15` seconden
- PoCX-specifiek (Bitcoin gebruikt 2 uur)
- Rationale: PoC-timing vereist near real-time validatie
- Blokken meer dan 15s in de toekomst worden afgewezen

**Tijdsverschuivingswaarschuwing**: `10` seconden
- Operators worden gewaarschuwd wanneer nodeklok >10s van netwerktijd afwijkt
- Geen handhaving, alleen informatief

**Bloktijddoelen**:
- Alle netwerken: `120` seconden

**TIMESTAMP_WINDOW**: `15` seconden (gelijk aan MAX_FUTURE_BLOCK_TIME)

**Implementatie**: `src/chain.h`, `src/validation.cpp`

### Moeilijkheidsaanpassingsparameters

**Rollend venstergrootte**: `24` blokken (alle netwerken)
- Gewogen voortschrijdend gemiddelde van recente base targets (Burstcoin-stijl), geschaald met de gemeten tijdspanne van het venster
- Aanpassing elk blok
- Responsief op capaciteitswijzigingen

**Implementatie**: `src/consensus/params.h`, `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()`

### Toewijzingssysteemparameters

**nForgingAssignmentDelay** (activeringsvertraging):
- Mainnet: `30` blokken (~1 uur)
- Testnet: `30` blokken (~1 uur)
- Regtest: `4` blokken (~8 minuten bij 120s-interval)

**nForgingRevocationDelay** (intrekkingsvertraging):
- Mainnet: `720` blokken (~24 uur)
- Testnet: `720` blokken (~24 uur)
- Regtest: `8` blokken (~16 minuten bij 120s-interval)

**Rationale**:
- Activeringsvertraging voorkomt snelle hertoewijzing tijdens blokraces
- Intrekkingsvertraging biedt stabiliteit en voorkomt misbruik

**Implementatie**: `src/consensus/params.h`

---

## Coinbase en blokbeloningen

### Bloksubsidieschema

**Initiële subsidie**: `10 BTCX` (alle netwerken)

**Halveringsschema**:
- Elke `1050000` blokken (mainnet/testnet)
- Elke `500` blokken (regtest)
- De subsidie bereikt nul bij halvering 30 (blok 31500000 op mainnet/testnet)

**Halveringsprogressie**:
```
Halvering 0: 10.00000000 BTCX (blokken 0 - 1049999)
Halvering 1:  5.00000000 BTCX (blokken 1050000 - 2099999)
Halvering 2:  2.50000000 BTCX (blokken 2100000 - 3149999)
Halvering 3:  1.25000000 BTCX (blokken 3150000 - 4199999)
...
```

**Totale voorraad**: ~21 miljoen BTCX (zelfde als Bitcoin)

### Coinbase-uitvoerregels

**Betalingsbestemming**:
- **Geen toewijzing**: Coinbase betaalt plotadres (proof.account_id)
- **Met toewijzing**: Coinbase betaalt forgingadres (effectieve ondertekenaar)

**Uitvoerformaat**: Standaard P2WPKH
- Standaard: één P2WPKH-uitvoer (bech32 SegWit v0) naar de effectieve ondertekenaar
- Optionele `coinbase_outputs`-verdeling (zie `submit_nonce`): de opgegeven uitvoeren worden eerst betaald, het restant gaat naar de effectieve ondertekenaar
- Niet door consensus afgedwongen: blokvalidatie controleert de coinbase-bestemming niet

**Toewijzingsresolutie**:
```cpp
effective_signer = GetEffectiveSigner(plot_address, height, view.GetForgingAssignment(plot_address, height));
coinbase_script = P2WPKH(effective_signer);
```

**Implementatie**: `src/pocx/mining/block_builder.cpp:BuildBlock()`

---

## Dynamische schaling

### Schaalgrenzen

**Doel**: Verhoog plotgeneratiemoeilijkheid naarmate netwerk volwassen wordt om capaciteitsinflatie te voorkomen

**Structuur**:
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum geaccepteerd niveau
    uint32_t nPoCXTargetCompression;  // Aanbevolen niveau
};
```

**Relatie**: `target = min + 1` (altijd één niveau boven minimum)

### Schema voor schaalverhoging

Schaalniveaus nemen toe volgens een **schema met exponentieel groeiende intervallen** gebaseerd op halveringsintervallen:

| Tijdsperiode | Blokhoogte | Halveringen | Min | Doel |
|--------------|------------|-------------|-----|------|
| Jaren 0-4 | 0 tot 1049999 | 0 | X1 | X2 |
| Jaren 4-12 | 1050000 tot 3149999 | 1-2 | X2 | X3 |
| Jaren 12-28 | 3150000 tot 7349999 | 3-6 | X3 | X4 |
| Jaren 28-60 | 7350000 tot 15749999 | 7-14 | X4 | X5 |
| Jaren 60-124 | 15750000 tot 32549999 | 15-30 | X5 | X6 |
| Jaren 124+ | 32550000+ | 31+ | X6 | X7 |

**Belangrijke hoogtes** (jaren → halveringen → blokken):
- Jaar 4: Halvering 1 bij blok 1050000
- Jaar 12: Halvering 3 bij blok 3150000
- Jaar 28: Halvering 7 bij blok 7350000
- Jaar 60: Halvering 15 bij blok 15750000
- Jaar 124: Halvering 31 bij blok 32550000

### Schaalniveaumoeilijkheid

**PoW-schaling**:
- Schaalniveau X0: POC2-basislijn (theoretisch)
- Schaalniveau X1: XOR-transpose-basislijn
- Schaalniveau Xn: 2^(n-1) × X1-werk ingebed
- Elk niveau verdubbelt plotgeneratiewerk

**Economische afstemming**:
- Blokbeloningen halveren → plotgeneratiemoeilijkheid neemt toe
- Behoudt veiligheidsmarge: plotcreatiekosten > opzoekkosten
- Voorkomt capaciteitsinflatie door hardwareverbeteringen

### Plotvalidatie

**Validatieregels**:
- Geaccepteerd bereik: minimum ≤ schaalniveau ≤ doel
- Alles buiten dat bereik wordt afgewezen (`bad-pocx-compression`)

**Grenzenophaling**:
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
```

**Implementatie**: `src/pocx/consensus/params.h:GetPoCXCompressionBounds()`, `src/pocx/consensus/params.cpp`

---

## Netwerkconfiguratie

### Seed-nodes en DNS-seeds

**Status**: Actief (mainnet live sinds 3 mei 2026)

**Mainnet DNS-seeds**:
- `seeds.bitcoin-pocx.org`
- `bitcoin-pocx.bootseed.net`

**Testnet DNS-seeds**:
- `testnet.seeds.bitcoin-pocx.org`

**Configuratie**:
- Vaste seeds meegeleverd in `src/pocx/pocx_seeds.h` (BIP155-formaat)
- Handmatige peerverbindingen ook ondersteund via `-addnode`

**Implementatie**: `src/kernel/chainparams.cpp`

### Checkpoints

**Checkpoints**: Geen (de Bitcoin Core v31-basis heeft geen checkpointmechanisme)

**Minimum Chain Work / Assume-Valid**: `nMinimumChainWork` en `defaultAssumeValid` zijn momenteel niet ingesteld (nul) op mainnet en testnet

---

## P2P-protocolconfiguratie

### Protocolversie

**Basis**: Bitcoin Core v31.3-protocol
- **Protocolversie**: Geërfd van Bitcoin Core
- **Servicebits**: Standaard Bitcoin-services
- **Berichttypes**: Standaard Bitcoin P2P-berichten

**PoCX-extensies**:
- Blokheaders bevatten PoCX-specifieke velden
- Blokberichten bevatten PoCX-bewijsgegevens
- Validatieregels handhaven PoCX-consensus

**Compatibiliteit**: PoCX-nodes incompatibel met Bitcoin PoW-nodes (verschillende consensus)

**Implementatie**: `src/protocol.h`, `src/net_processing.cpp`

---

## Datamap-structuur

### Standaardmap

**Locatie**: `.bitcoin-pocx/` (gescheiden van Bitcoin Core)
- Linux: `~/.bitcoin-pocx/`
- macOS: `~/Library/Application Support/Bitcoin-PocX/`
- Windows: `%LOCALAPPDATA%\Bitcoin-PocX\` (`%APPDATA%\Bitcoin-PocX\` wordt gebruikt als die al bestaat)

### Mapinhoud

```
.bitcoin-pocx/
├── blocks/              # Blokgegevens
│   ├── blk*.dat        # Blokbestanden
│   ├── rev*.dat        # Undo-gegevens
│   └── index/          # Blokindex (LevelDB)
├── chainstate/         # UTXO-set + forging-toewijzingen (LevelDB)
├── wallets/            # Walletbestanden
│   └── wallet.dat      # Standaardwallet
├── bitcoin.conf        # Configuratiebestand
├── debug.log           # Debug-log
├── peers.dat           # Peeradressen
├── mempool.dat         # Mempool-persistentie
└── banlist.dat         # Verbannen peers
```

### Belangrijke verschillen met Bitcoin

**Chainstate-database**:
- Standaard: UTXO-set
- **PoCX-toevoeging**: Forging-toewijzingsstatus
- Atomische updates: UTXO + toewijzingen samen bijgewerkt
- Reorg-veilige undo-gegevens voor toewijzingen

**Blokbestanden**:
- Standaard Bitcoin-blokformaat
- **PoCX-toevoeging**: Uitgebreid met PoCX-bewijsvelden (account_id, seed, nonce, compression, quality, handtekening, pubkey)

### Configuratiebestandvoorbeeld

**bitcoin.conf**:
```ini
# Netwerkselectie
#testnet=1
#regtest=1

# RPC-instellingen
server=1
rpcuser=yourusername
rpcpassword=yourpassword
rpcallowip=127.0.0.1
rpcport=8332

# Verbindingsinstellingen
listen=1
port=8338
maxconnections=125
```

---

## Codereferenties

- **Chainparams**: `src/kernel/chainparams.cpp`
- **Consensusparameters**: `src/consensus/params.h`
- **Compressiegrenzen**: `src/pocx/consensus/params.h`, `src/pocx/consensus/params.cpp`
- **Genesis base target-berekening**: `src/pocx/consensus/params.cpp`
- **Coinbase-betalingslogica**: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- **Toewijzingsstatusopslag**: `src/coins.h`, `src/coins.cpp` (CCoinsViewCache-extensies)

---

## Kruisverwijzingen

Gerelateerde hoofdstukken:
- [Hoofdstuk 2: Plotformaat](2-plot-format.md) - Schaalniveaus in plotgeneratie
- [Hoofdstuk 3: Consensus en mining](3-consensus-and-mining.md) - Schaalvalidatie, toewijzingssysteem
- [Hoofdstuk 4: Forging-toewijzingen](4-forging-assignments.md) - Toewijzingsvertragingsparameters
- [Hoofdstuk 5: Timingbeveiliging](5-timing-security.md) - MAX_FUTURE_BLOCK_TIME-rationale

---

[← Vorige: Tijdsynchronisatie](5-timing-security.md) | [📘 Inhoudsopgave](index.md) | [Volgende: RPC-referentie →](7-rpc-reference.md)
