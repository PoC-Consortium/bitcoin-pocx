[← Forrige: RPC-referanse](7-rpc-reference.md) | [Innholdsfortegnelse](index.md)

---

# Kapittel 8: Lommebok- og GUI-brukerveiledning

Fullstendig veiledning for Bitcoin-PoCX Qt-lommeboken og administrasjon av forging-tildelinger.

---

## Innholdsfortegnelse

1. [Oversikt](#oversikt)
2. [Valutaenheter](#valutaenheter)
3. [Dialogen for forging-tildelinger](#dialogen-for-forging-tildelinger)
4. [Transaksjonshistorikk](#transaksjonshistorikk)
5. [Adressekrav](#adressekrav)
6. [Mining-integrasjon](#mining-integrasjon)
7. [Feilsøking](#feilsøking)
8. [Sikkerhetens beste praksis](#sikkerhetens-beste-praksis)

---

## Oversikt

### Bitcoin-PoCX lommebokfunksjoner

Bitcoin-PoCX Qt-lommeboken (`bitcoin-qt`) gir:
- Standard Bitcoin Core-lommebokfunksjonalitet (send, motta, transaksjonsadministrasjon)
- **Administrasjon av forging-tildelinger**: GUI for å opprette/oppheve plottildelinger
- **Mining-funksjoner**: Mining-RPC-er og forging-tildelinger er alltid tilgjengelige når det er kompilert med `ENABLE_POCX=ON`
- **Transaksjonshistorikk**: Visning av tildelings- og opphevingstransaksjoner

### Starte lommeboken

**Kun node** (ingen mining):
```bash
./build/bin/bitcoin-qt
```

**Med RPC** (for eksterne minere):
```bash
./build/bin/bitcoin-qt -server
```

**Kommandolinjealternativ**:
```bash
./build/bin/bitcoind
```

### Mining-krav

**For miningoperasjoner**:
- Lommebok med P2WPKH-adresser og private nøkler
- Ekstern plotter (`pocx_plotter`) for plotgenerering
- Ekstern miner (`pocx_miner`) for mining

**For pool-mining**:
- Opprett forging-tildeling til pool-adresse
- Ingen lommebok trengs på miningmaskinen; poolens node holder forging-nøkkelen i sin lommebok

---

## Valutaenheter

### Enhetsvisning

Bitcoin-PoCX bruker valutaenheten **BTCX** (ikke BTC):

| Enhet | Satoshis | 1 BTCX vises som |
|-------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI-innstillinger**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Dialogen for forging-tildelinger

### Åpne dialogen

- **Verktøylinjefane**: "Forging Assignment" i hovedverktøylinjen (synlig når det er kompilert med `ENABLE_POCX=ON`). En lommebok må være lastet først: ved første oppstart klikker du "Create a new wallet" og oppretter deretter en plotadresse under Receive med adressetypen "Bech32 (SegWit)".
- **Vindusstørrelse**: 600×450 piksler

### Dialogmoduser

#### Modus 1: Opprett tildeling

**Formål**: Deleger forging-rettigheter til pool eller en annen adresse mens du beholder ploteierskap.

**Bruksområder**:
- Pool-mining (tildel til pool-adresse)
- Kald lagring (mining-nøkkel atskilt fra ploteierskap)
- Delt infrastruktur (deleger til varm lommebok)

**Krav**:
- Plotadresse (P2WPKH bech32, må eie privat nøkkel)
- Forging-adresse (P2WPKH bech32, forskjellig fra plotadresse)
- Lommebok ulåst (hvis kryptert). Dialogen ber ikke om passfrasen: lås opp først i Window → Console med `walletpassphrase "your_passphrase" 300`
- Plotadresse har bekreftede UTXO-er

**Trinn**:
1. Velg modusen "Create Assignment" (opprett tildeling)
2. Velg plotadresse fra rullegardinmeny eller skriv inn manuelt
3. Skriv inn forging-adresse (pool eller delegat)
4. Klikk "Send Assignment" (knappen heter "Send Transaction" til en modus er valgt; den aktiveres når inndataene er gyldige)
5. Transaksjon kringkastes umiddelbart
6. Tildeling aktiv etter `nForgingAssignmentDelay` blokker:
   - Mainnet/Testnett: 30 blokker (~1 time)
   - Regtest: 4 blokker (~8 minutter ved 120s-intervall)

**Transaksjonsgebyr**: Fast på 10× `minRelayFee` i GUI-et; RPC-ene `create_assignment` / `revoke_assignment` godtar en valgfri `fee_rate`

**Transaksjonsstruktur**:
- Input: UTXO fra plotadresse (beviser eierskap)
- OP_RETURN-output (46-byte skript, 44-byte datanyttelast): `POCX`-markør + plot_address + forging_address
- Vekslepenge-output: Returnert til lommebok

#### Modus 2: Opphev tildeling

**Formål**: Kanseller forging-tildeling og returner rettigheter til ploteier.

**Krav**:
- Plotadresse (må eie privat nøkkel)
- Plottet er i tilstanden ASSIGNED (et plot som er ASSIGNING, kan ikke oppheves før tildelingen er aktivert; ellers: "Cannot revoke assignment: plot is in ... state")
- Lommebok ulåst (hvis kryptert); lås opp som beskrevet under Modus 1
- Plotadresse har bekreftede UTXO-er

**Trinn**:
1. Velg modusen "Revoke Assignment" (opphev tildeling)
2. Velg plotadresse
3. Klikk "Send Revocation"
4. Transaksjon kringkastes umiddelbart
5. Oppheving effektiv etter `nForgingRevocationDelay` blokker:
   - Mainnet/Testnett: 720 blokker (~24 timer)
   - Regtest: 8 blokker (~16 minutter ved 120s-intervall)

**Effekt**:
- Forging-adresse kan fortsatt forge under forsinkelsesperiode
- Ploteier gjenvinner rettigheter etter at oppheving er fullført
- Kan opprette ny tildeling etterpå

**Transaksjonsstruktur**:
- Input: UTXO fra plotadresse (beviser eierskap)
- OP_RETURN-output (26-byte skript, 24-byte datanyttelast): `XCOP`-markør + plot_address
- Vekslepenge-output: Returnert til lommebok

#### Modus 3: Sjekk tildelingsstatus

**Formål**: Spør gjeldende tildelingstilstand for enhver plotadresse.

**Krav**: Lastet lommebok (skrivebeskyttet, ingen private nøkler eller opplåsing nødvendig). Uten lommebok brukes `bitcoin-cli get_assignment`.

**Trinn**:
1. Velg modusen "Check Assignment Status" (sjekk tildelingsstatus)
2. Skriv inn plotadresse
3. Klikk "Check Status"
4. Statusboks viser gjeldende tilstand med detaljer

**Tilstandsindikatorer** (fargekodede):

**Grå - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Oransje - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Grønn - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Rød-oransje - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Rød - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Transaksjonshistorikk

### Visning av tildelingstransaksjon

- **Type**: "Assignment" (tildeling)
- **Ikon**: Mining-ikon (samme som for minede blokker)
- **Adressekolonne**: Plotadresse (adresse hvis forging-rettigheter tildeles)
- **Beløpskolonne**: Transaksjonsgebyr (negativt, utgående transaksjon)
- **Statuskolonne**: Bekreftelsesantall (0-6+)

**Detaljer** (når klikket):
- Transaksjons-ID
- Plotadresse for tildelingen
- Forging-adresse for tildelingen (parset fra OP_RETURN)
- Aktiveringshøyde for tildelingen ("Pending confirmation" inntil bekreftet)
- Transaksjonsgebyr
- Tidsstempel

### Visning av opphevingstransaksjon

- **Type**: "Revocation" (oppheving)
- **Ikon**: Mining-ikon
- **Adressekolonne**: Plotadresse
- **Beløpskolonne**: Transaksjonsgebyr (negativt)
- **Statuskolonne**: Bekreftelsesantall

**Detaljer** (når klikket):
- Transaksjons-ID
- Plotadresse for opphevingen
- Høyden der opphevingen trer i kraft
- Transaksjonsgebyr
- Tidsstempel

### Transaksjonsfiltrering

**Tilgjengelige filtre**:
- "All" (standard, inkluderer tildelinger/opphevinger)
- Datoområde
- Minimumsbeløp
- Søk etter adresse
- Søk etter transaksjons-ID
- Søk etter etikett (hvis adresse er merket)

**Merk**: Tildelings-/opphevingstransaksjoner vises for øyeblikket under filteret "All". Dedikert typefilter er ennå ikke implementert.

### Transaksjonssortering

**Sorteringsrekkefølge** (etter UI-sorteringsnøkkel):
- Sendt (SendToAddress, SendToOther)
- Mottatt (RecvWithAddress, RecvFromOther)
- Tildeling (PoCXAssignment)
- Oppheving (PoCXRevocation)
- Annet / Generert

---

## Adressekrav

### Kun P2WPKH (SegWit v0)

**Forging-operasjoner krever**:
- Bech32-kodede adresser (starter med "pocx1q" mainnet, "tpocx1q" testnett, "rpocx1q" regtest)
- P2WPKH (Pay-to-Witness-Public-Key-Hash)-format
- 20-byte nøkkelhash

**IKKE støttet**:
- P2PKH (legacy, starter med "b" på mainnet)
- P2SH (wrapped SegWit, starter med "d" på mainnet)
- P2TR (Taproot, starter med "pocx1p")

**Begrunnelse**: PoCX-blokksignaturer krever spesifikt witness v0-format for bevisvalidering.

### Adresserullegardin-filtrering

**Plotadresse-ComboBox**:
- Fylles automatisk med lommebokens mottaksadresser
- Filtrerer ut ikke-P2WPKH-adresser
- Viser format: "Label (address)" hvis merket, ellers bare adresse
- Første element: "-- Enter custom address --" for manuell innføring

**Manuell innføring**:
- Validerer format når skrevet inn
- Må være gyldig bech32 P2WPKH
- Knapp deaktivert hvis ugyldig format

### Valideringsfeilmeldinger

**Dialogfeil**:
- "Plot address must be segwit v0 (bech32)"
- Ugyldig forging-adresse deaktiverer Send-knappen uten melding
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (lommeboken er låst; RPC-ene rapporterer i stedet "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Mining-integrasjon

### Oppsettskrav

**Nodekonfigurasjon**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Lommebokkrav**:
- P2WPKH-adresser for ploteierskap
- Privat nøkkel for plotadressen (eller for forging-adressen mens en tildeling er aktiv)
- Bekreftede UTXO-er for transaksjonsoppretting

**Eksterne verktøy**:
- `pocx_plotter`: Generer plotfiler
- `pocx_miner`: Skann plotter og send inn nonces

### Arbeidsflyt

#### Solomining

1. **Generer plotfiler**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Det valgfrie `-x <scaling_level>` angir plottets skaleringsnivå (standard: 1).

2. **Start node** med RPC aktivert:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfigurer miner** i `miner_config.yaml`:
   - Under `chains:` angir du nodens RPC-endepunkt (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), cookie-autentisering (`rpc_auth` med `type: cookie` og `cookie_path` som peker til `.cookie`-filen i nodens datamappe) og `submission_mode: wallet`
   - List opp plotfilkatalogene under `plot_dirs:`

4. **Start mining**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Overvåk**:
   - Miner kaller `get_mining_info` hver blokk
   - Skanner plotter for beste deadline
   - Kaller `submit_nonce` når løsning finnes
   - Node validerer og forger blokk automatisk

#### Pool-mining

1. **Generer plotfiler** (samme som solomining)

2. **Opprett forging-tildeling**:
   - Åpne dialogen for forging-tildelinger
   - Velg plotadresse
   - Skriv inn pools forging-adresse
   - Klikk "Send Assignment"
   - Vent på aktiveringsforsinkelse (30 blokker mainnet/testnett)

3. **Konfigurer miner**:
   - Pek til **pool**-endepunkt (ikke lokal node)
   - Pool håndterer `submit_nonce` til kjede

4. **Pool-operasjon**:
   - Pool-lommebok har forging-adresse private nøkler
   - Pool validerer innsendinger fra minere
   - Pool kaller `submit_nonce` til blockchain
   - Pool distribuerer belønninger per pool-policy

### Coinbase-belønninger

**Ingen tildeling**:
- Coinbase betaler ploteieradresse direkte
- Sjekk saldo på plotadresse

**Med tildeling**:
- Coinbase betaler forging-adresse
- Pool mottar belønninger
- Miner mottar andel fra pool

Dette er nodens standardoppførsel. En pool kan betale deltakerne direkte gjennom parameteren `coinbase_outputs` i `submit_nonce`, og coinbase-destinasjonen håndheves ikke av konsensus.

**Belønningsplan**:
- Initial: 10 BTCX per blokk
- Halvering: Hver 1050000 blokk (~4 år)
- Plan: 10 → 5 → 2.5 → 1.25 → ...

---

## Feilsøking

### Vanlige problemer

#### "Cannot create transactions with watch-only wallet"

- **Årsak**: Den lastede lommeboken ble opprettet med private nøkler deaktivert
- **Løsning**: Åpne eller opprett en lommebok som har private nøkler aktivert (File → Create Wallet…, la "Disable Private Keys" stå uavkrysset), importer plotnøkkelen dit med RPC-en `importdescriptors` (f.eks. en `wpkh(<WIF>)`-deskriptor), og velg denne lommeboken

#### "Cannot create assignment: plot is in ... state"

- **Årsak**: Plottet er ikke i tilstanden UNASSIGNED eller REVOKED
- **Løsning**:

1. Opphev eksisterende tildeling
2. Vent på opphevingsforsinkelse (720 blokker mainnet/testnett, 8 blokker regtest)
3. Opprett ny tildeling

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Årsak**: Adresse ikke P2WPKH bech32
- **Løsning**:
  - Bruk adresser som starter med "pocx1q" (mainnet) eller "tpocx1q" (testnett)
  - Generer ny adresse om nødvendig: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Årsak**: Overbelastet mempool i nettverket eller for lavt gebyr for relé
- **Løsning**:
  - Bruk RPC-en `create_assignment` / `revoke_assignment` med en høyere `fee_rate` (gebyret i dialogen er fast)
  - Vent til mempoolen har tømt seg

#### "ASSIGNING - Assignment pending activation"

- **Årsak**: Aktiveringsforsinkelse ikke ennå utløpt
- **Løsning**:
  - Sjekk status: blokker gjenstår til aktivering
  - Vent til forsinkelsesperioden er fullført

#### "No coins available at the plot address"

- **Årsak**: Plotadresse har ingen bekreftede UTXO-er
- **Løsning**:

1. Send midler til plotadresse
2. Vent på 1 bekreftelse
3. Prøv tildelingsoppretting på nytt

### Feilsøkingstrinn

1. **Sjekk lommebokstatus**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verifiser adresseeierskap**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Sjekk: "ismine": true, "solvable": true
   ```

3. **Sjekk tildelingsstatus**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Se nylige transaksjoner**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Sjekk nodesynkronisering**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verifiser: blocks == headers (fullstendig synkronisert)
   ```

---

## Sikkerhetens beste praksis

### Plotadressesikkerhet

**Nøkkeladministrasjon**:
- Lagre plotadresse private nøkler sikkert
- Tildelingstransaksjoner beviser eierskap via signatur
- Kun ploteier kan opprette/oppheve tildelinger

**Sikkerhetskopiering**:
- Sikkerhetskopier lommebok regelmessig (`backupwallet`)
- Lagre wallet.dat på sikker plassering

### Forging-adressedelegering

**Sikkerhetsmodell**:
- Forging-adresse mottar blokkbelønninger
- Forging-adresse kan signere blokker (mining)
- Forging-adresse **kan ikke** modifisere eller oppheve tildeling
- Ploteier beholder full kontroll

**Bruksområder**:
- **Delegering til varm lommebok**: Plotnøkkel i kald lagring, forging-nøkkel i varm lommebok for mining
- **Pool-mining**: Deleger til pool, behold ploteierskap
- **Delt infrastruktur**: Flere minere, én forging-adresse

### Nettverkstidssynkronisering

**Viktighet**:
- PoCX-konsensus krever nøyaktig tid
- Klokkeavvik >10s utløser advarsel
- Klokkeavvik >15s forhindrer mining

**Løsning**:
- Hold systemklokken synkronisert med NTP
- Overvåk: `bitcoin-cli getnetworkinfo` for tidsavvik-advarsler
- Bruk pålitelige NTP-servere

### Tildelingsforsinkelser

**Aktiveringsforsinkelse** (30 blokker mainnet/testnett):
- Forhindrer rask omtildeling under kjedegafler
- Lar nettverk oppnå konsensus
- Kan ikke omgås

**Opphevingsforsinkelse** (720 blokker mainnet/testnett):
- Gir stabilitet for mining-pooler
- Forhindrer tildelings-«griefing»-angrep
- Forging-adresse forblir aktiv under forsinkelse

### Lommebokkryptering

**Aktiver kryptering**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Lås opp for transaksjoner**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Beste praksis**:
- Bruk sterk passfrase (20+ tegn)
- Ikke lagre passfrase i ren tekst
- Lås lommeboken etter å ha opprettet tildelinger, med mindre denne noden driver solomining: blokksignering krever at lommeboken er ulåst. En node som solominer, må forbli ulåst (`walletpassphrase "your_passphrase" <seconds>` med et tidsavbrudd som dekker miningøkten); ellers feiler `submit_nonce` med "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Kodereferanser

- **Dialogen for forging-tildelinger**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Transaksjonsvisning**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Transaksjonsparsing**: `src/qt/transactionrecord.cpp`
- **Lommebokintegrasjon**: `src/pocx/assignments/transactions.cpp`
- **Tildelings-RPC-er**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI hoved**: `src/qt/bitcoingui.cpp`

---

## Kryssreferanser

Relaterte kapitler:
- [Kapittel 3: Konsensus og mining](3-consensus-and-mining.md) - Miningprosess
- [Kapittel 4: Forging-tildelinger](4-forging-assignments.md) - Tildelingsarkitektur
- [Kapittel 6: Nettverksparametere](6-network-parameters.md) - Tildelingsforsinkelseverdier
- [Kapittel 7: RPC-referanse](7-rpc-reference.md) - RPC-kommandodetaljer

---

[← Forrige: RPC-referanse](7-rpc-reference.md) | [Innholdsfortegnelse](index.md)
