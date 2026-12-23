[← Föregående: RPC-referens](7-rpc-reference.md) | [📘 Innehållsförteckning](index.md)

---

# Kapitel 8: Plånboks- och GUI-användarguide

Fullständig guide till Bitcoin-PoCX Qt-plånboken och forging assignment-hantering.

---

## Innehållsförteckning

1. [Översikt](#översikt)
2. [Valutaenheter](#valutaenheter)
3. [Dialogrutan för forging assignment](#dialogrutan-för-forging-assignment)
4. [Transaktionshistorik](#transaktionshistorik)
5. [Adresskrav](#adresskrav)
6. [Miningintegration](#miningintegration)
7. [Felsökning](#felsökning)
8. [Säkerhetspraxis](#säkerhetspraxis)

---

## Översikt

### Bitcoin-PoCX-plånboksfunktioner

Bitcoin-PoCX Qt-plånboken (`bitcoin-qt`) tillhandahåller:
- Standard Bitcoin Core-plånboksfunktionalitet (skicka, ta emot, transaktionshantering)
- **Forging Assignment Manager**: GUI för att skapa/återkalla plottilldelningar
- **Miningfunktioner**: Mining-RPC:er och forging assignments är alltid tillgängliga vid kompilering med `ENABLE_POCX=ON`
- **Transaktionshistorik**: Visning av tilldelnings- och återkallelsetransaktioner

### Starta plånboken

**Endast nod** (ingen mining):
```bash
./build/bin/bitcoin-qt
```

**Med RPC** (för externa miners):
```bash
./build/bin/bitcoin-qt -server
```

**Kommandoradsalternativ**:
```bash
./build/bin/bitcoind
```

### Miningkrav

**För miningoperationer**:
- Plånbok med P2WPKH-adresser och privata nycklar
- Extern plotter (`pocx_plotter`) för plotgenerering
- Extern miner (`pocx_miner`) för mining

**För poolmining**:
- Skapa forgingstilldelning till pooladress
- Plånbok krävs inte på poolserver (pool hanterar nycklar)

---

## Valutaenheter

### Enhetsvisning

Bitcoin-PoCX använder valutaenheten **BTCX** (inte BTC):

| Enhet | Satoshis | Visning |
|-------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100000000 sat |

**GUI-inställningar**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Dialogrutan för forging assignment

### Åtkomst till dialogen

**Verktygsfältsflik**: Miningikon i huvudverktygsfältet (synlig vid kompilering med `ENABLE_POCX=ON`)
**Fönsterstorlek**: 600×450 pixlar

### Dialoglägen

#### Läge 1: Skapa tilldelning

**Syfte**: Delegera forgingsrättigheter till pool eller annan adress samtidigt som plotägarskap behålls.

**Användningsfall**:
- Poolmining (tilldela till pooladress)
- Kall lagring (miningnyckel separat från plotägarskap)
- Delad infrastruktur (delegera till varm plånbok)

**Krav**:
- Plotadress (P2WPKH bech32, måste äga privat nyckel)
- Forgingsadress (P2WPKH bech32, annorlunda än plotadress)
- Plånbok upplåst (om krypterad)
- Plotadress har bekräftade UTXO:er

**Steg**:
1. Välj läget "Create Assignment" (skapa tilldelning)
2. Välj plotadress från rullgardinsmeny eller ange manuellt
3. Ange forgingsadress (pool eller delegat)
4. Klicka "Send Assignment" (skicka tilldelning; knappen aktiveras när indata är giltig)
5. Transaktion sänds omedelbart
6. Tilldelning aktiv efter `nForgingAssignmentDelay` block:
   - Mainnet/Testnet: 30 block (~1 timme)
   - Regtest: 4 block (~8 minuter vid 120s-avstånd)

**Transaktionsavgift**: Fast 10× `minRelayFee` i GUI:t; RPC:erna `create_assignment` / `revoke_assignment` accepterar en valfri `fee_rate`

**Transaktionsstruktur**:
- Input: UTXO från plotadress (bevisar ägarskap)
- OP_RETURN-utdata (46-byte skript, 44-byte datanyttolast): `POCX`-markör + plot_address + forging_address
- Växelutdata: Returneras till plånbok

#### Läge 2: Återkalla tilldelning

**Syfte**: Avbryt forgingstilldelning och returnera rättigheter till plotägare.

**Krav**:
- Plotadress (måste äga privat nyckel)
- Plånbok upplåst (om krypterad)
- Plotadress har bekräftade UTXO:er

**Steg**:
1. Välj läget "Revoke Assignment" (återkalla tilldelning)
2. Välj plotadress
3. Klicka "Send Revocation" (skicka återkallelse)
4. Transaktion sänds omedelbart
5. Återkallelse effektiv efter `nForgingRevocationDelay` block:
   - Mainnet/Testnet: 720 block (~24 timmar)
   - Regtest: 8 block (~16 minuter vid 120s-avstånd)

**Effekt**:
- Forgingsadress kan fortfarande forga under fördröjningsperiod
- Plotägare återfår rättigheter efter slutförd återkallelse
- Kan skapa ny tilldelning efteråt

**Transaktionsstruktur**:
- Input: UTXO från plotadress (bevisar ägarskap)
- OP_RETURN-utdata (26-byte skript, 24-byte datanyttolast): `XCOP`-markör + plot_address
- Växelutdata: Returneras till plånbok

#### Läge 3: Kontrollera tilldelningsstatus

**Syfte**: Fråga aktuell tilldelningsstatus för vilken plotadress som helst.

**Krav**: Laddad plånbok (skrivskyddad, inga privata nycklar eller upplåsning behövs). Utan plånbok, använd `bitcoin-cli get_assignment`.

**Steg**:
1. Välj läget "Check Assignment Status" (kontrollera tilldelningsstatus)
2. Ange plotadress
3. Klicka "Check Status" (kontrollera status)
4. Statusrutan visar aktuellt tillstånd med detaljer

**Statusindikatorer** (färgkodade):

**Grå - UNASSIGNED (Otilldelad)**
```
UNASSIGNED - No assignment exists
```

**Orange - ASSIGNING (Tilldelas)**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Grön - ASSIGNED (Tilldelad)**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Rödorange - REVOKING (Återkallar)**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Röd - REVOKED (Återkallad)**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Transaktionshistorik

### Visning av tilldelningstransaktioner

**Typ**: "Assignment" (tilldelning)
**Ikon**: Miningikon (samma som minade block)

**Adresskolumn**: Plotadress (adress vars forgingsrättigheter tilldelas)
**Beloppskolumn**: Transaktionsavgift (negativ, utgående transaktion)
**Statuskolumn**: Bekräftelseräkning (0-6+)

**Detaljer** (vid klick):
- Transaktions-ID
- Tilldelningens plotadress
- Tilldelningens forgingsadress (tolkad från OP_RETURN)
- Tilldelningens aktiveringshöjd ("Pending confirmation" tills den är bekräftad)
- Transaktionsavgift
- Tidsstämpel

### Visning av återkallelsetransaktioner

**Typ**: "Revocation" (återkallelse)
**Ikon**: Miningikon

**Adresskolumn**: Plotadress
**Beloppskolumn**: Transaktionsavgift (negativ)
**Statuskolumn**: Bekräftelseräkning

**Detaljer** (vid klick):
- Transaktions-ID
- Återkallelsens plotadress
- Återkallelseeffektiv höjd
- Transaktionsavgift
- Tidsstämpel

### Transaktionsfiltrering

**Tillgängliga filter**:
- "All" (alla; standard, inkluderar tilldelningar/återkallelser)
- Datumintervall
- Minsta belopp
- Sök efter adress
- Sök efter transaktions-ID
- Sök efter etikett (om adress etiketterad)

**Notera**: Tilldelnings-/återkallelsetransaktioner visas för närvarande under filtret "All". Dedikerat typfilter inte ännu implementerat.

### Transaktionssortering

**Sorteringsordning** (efter UI-sorteringsnyckel):
- Skickad (SendToAddress, SendToOther)
- Mottagen (RecvWithAddress, RecvFromOther)
- Tilldelning (PoCXAssignment)
- Återkallelse (PoCXRevocation)
- Övrigt / Genererad

---

## Adresskrav

### Endast P2WPKH (SegWit v0)

**Forgingsoperationer kräver**:
- Bech32-kodade adresser (börjar med "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- P2WPKH (Pay-to-Witness-Public-Key-Hash)-format
- 20-byte nyckelhash

**STÖDS INTE**:
- P2PKH (legacy, börjar med "b" på mainnet)
- P2SH (wrapped SegWit, börjar med "d" på mainnet)
- P2TR (Taproot, börjar med "pocx1p")

**Motivering**: PoCX-blocksignaturer kräver specifikt witness v0-format för bevisvalidering.

### Adressrullgardinsfiltrering

**Plotadress-ComboBox**:
- Fylls automatiskt med plånbokens mottagningsadresser
- Filtrerar bort icke-P2WPKH-adresser
- Visar format: "Label (address)" (etikett och adress) om etiketterad, annars bara adress
- Första objektet: "-- Enter custom address --" (ange anpassad adress) för manuell inmatning

**Manuell inmatning**:
- Validerar format vid inmatning
- Måste vara giltig bech32 P2WPKH
- Knapp inaktiverad om ogiltigt format

### Valideringsfelmeddelanden

**Dialogfel**:
- "Plot address must be segwit v0 (bech32)"
- En ogiltig forgingsadress inaktiverar Send-knappen utan något meddelande
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Error: Please enter the wallet passphrase with walletpassphrase first." (från RPC)

---

## Miningintegration

### Konfigurationskrav

**Nodkonfiguration**:
```bash
# bitcoin.conf
server=1
```

**Plånbokskrav**:
- P2WPKH-adresser för plotägarskap
- Privata nycklar för mining (eller forgingsadress om tilldelningar används)
- Bekräftade UTXO:er för transaktionsskapande

**Externa verktyg**:
- `pocx_plotter`: Generera plotfiler
- `pocx_miner`: Skanna plottar och skicka nonces

### Arbetsflöde

#### Solomining

1. **Generera plotfiler**:
   ```bash
   pocx_plotter --account <plot_address_hash160> --seed <32_bytes> --nonces <count>
   ```

2. **Starta nod** med RPC aktiverat:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfigurera miner**:
   - Peka på nodens RPC-endpoint
   - Ange plotfilkataloger
   - Konfigurera konto-ID (från plotadress)

4. **Starta mining**:
   ```bash
   pocx_miner --rpc-url http://localhost:8332 --plots /path/to/plots
   ```

5. **Övervaka**:
   - Miner anropar `get_mining_info` varje block
   - Skannar plottar för bästa deadline
   - Anropar `submit_nonce` när lösning hittas
   - Nod validerar och forgar block automatiskt

#### Poolmining

1. **Generera plotfiler** (samma som solomining)

2. **Skapa forgingstilldelning**:
   - Öppna Forging Assignment-dialog
   - Välj plotadress
   - Ange poolens forgingsadress
   - Klicka "Send Assignment"
   - Vänta på aktiveringsfördröjning (30 block mainnet/testnet)

3. **Konfigurera miner**:
   - Peka på **pool**-endpoint (inte lokal nod)
   - Pool hanterar `submit_nonce` till kedja

4. **Pooldrift**:
   - Poolplånbok har forgingsadressens privata nycklar
   - Pool validerar inlämningar från miners
   - Pool anropar `submit_nonce` till blockchain
   - Pool distribuerar belöningar enligt poolpolicy

### Coinbase-belöningar

**Ingen tilldelning**:
- Coinbase betalar plotägaradress direkt
- Kontrollera saldo på plotadress

**Med tilldelning**:
- Coinbase betalar forgingsadress
- Pool tar emot belöningar
- Miner tar emot andel från pool

**Belöningsschema**:
- Initial: 10 BTCX per block
- Halvering: Var 1050000:e block (~4 år)
- Schema: 10 → 5 → 2.5 → 1.25 → ...

---

## Felsökning

### Vanliga problem

#### "Cannot create transactions with watch-only wallet"

**Orsak**: Plånboken importerade adressen utan privat nyckel
**Lösning**:
- Importera den privata nyckeln via RPC:n `importdescriptors` (t.ex. en `wpkh(<WIF>)`-deskriptor)
- Eller använd en annan plotadress som plånboken äger

#### "Cannot create assignment: plot is in ... state"

**Orsak**: Ploten är inte i UNASSIGNED- eller REVOKED-status
**Lösning**:
1. Återkalla befintlig tilldelning
2. Vänta på återkallelsefördröjning (720 block mainnet/testnet, 8 block regtest)
3. Skapa ny tilldelning

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

**Orsak**: Adress inte P2WPKH bech32
**Lösning**:
- Använd adresser som börjar med "pocx1q" (mainnet) eller "tpocx1q" (testnet)
- Generera ny adress vid behov: `getnewaddress "" "bech32"`

#### "min relay fee not met"

**Orsak**: Nätverksmempoolträngsel eller avgift för låg för relä
**Lösning**:
- Öka avgiftsgradsparameter
- Vänta på mempoolrensning

#### "ASSIGNING - Assignment pending activation"

**Orsak**: Aktiveringsfördröjning har inte löpt ut ännu
**Lösning**:
- Kontrollera status: block kvar till aktivering
- Vänta på att fördröjningsperiod slutförs

#### "No coins available at the plot address"

**Orsak**: Plotadress har inga bekräftade UTXO:er
**Lösning**:
1. Skicka medel till plotadress
2. Vänta på 1 bekräftelse
3. Försök skapa tilldelning igen

### Felsökningssteg

1. **Kontrollera plånboksstatus**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verifiera adressägarskap**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Kontrollera: "ismine": true, "solvable": true
   ```

3. **Kontrollera tilldelningsstatus**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Visa senaste transaktioner**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Kontrollera nodsynk**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verifiera: blocks == headers (fullt synkad)
   ```

---

## Säkerhetspraxis

### Plotadresssäkerhet

**Nyckelhantering**:
- Lagra plotadressens privata nycklar säkert
- Tilldelningstransaktioner bevisar ägarskap via signatur
- Endast plotägare kan skapa/återkalla tilldelningar

**Säkerhetskopiering**:
- Säkerhetskopiera plånbok regelbundet (`backupwallet`)
- Lagra wallet.dat på säker plats

### Forgingsadressdelegering

**Säkerhetsmodell**:
- Forgingsadress tar emot blockbelöningar
- Forgingsadress kan signera block (mining)
- Forgingsadress **kan inte** modifiera eller återkalla tilldelning
- Plotägare behåller full kontroll

**Användningsfall**:
- **Varm plånboksdelegering**: Plotnyckel i kall lagring, forgingsnyckel i varm plånbok för mining
- **Poolmining**: Delegera till pool, behåll plotägarskap
- **Delad infrastruktur**: Flera miners, en forgingsadress

### Nätverkstidssynkronisering

**Betydelse**:
- PoCX-konsensus kräver korrekt tid
- Klockdrift >10s utlöser varning
- Klockdrift >15s förhindrar mining

**Lösning**:
- Håll systemklocka synkroniserad med NTP
- Övervaka: `bitcoin-cli getnetworkinfo` för tidsavvikelsevarningar
- Använd pålitliga NTP-servrar

### Tilldelningsfördröjningar

**Aktiveringsfördröjning** (30 block mainnet/testnet):
- Förhindrar snabb omtilldelning under kedjeforks
- Tillåter nätverk att nå konsensus
- Kan inte förbigås

**Återkallelsefördröjning** (720 block mainnet/testnet):
- Ger stabilitet för miningpooler
- Förhindrar tilldelnings-"griefing"-attacker
- Forgingsadress förblir aktiv under fördröjning

### Plånbokskryptering

**Aktivera kryptering**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Lås upp för transaktioner**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Bästa praxis**:
- Använd starkt lösenord (20+ tecken)
- Lagra inte lösenord i klartext
- Lås plånbok efter att ha skapat tilldelningar

---

## Kodreferenser

**Forging Assignment-dialog**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
**Transaktionsvisning**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
**Transaktionstolkning**: `src/qt/transactionrecord.cpp`
**Plånboksintegration**: `src/pocx/assignments/transactions.cpp`
**Tilldelnings-RPC:er**: `src/pocx/rpc/assignments_wallet.cpp`
**GUI Main**: `src/qt/bitcoingui.cpp`

---

## Korsreferenser

Relaterade kapitel:
- [Kapitel 3: Konsensus och mining](3-consensus-and-mining.md) - Miningprocess
- [Kapitel 4: Forging Assignments](4-forging-assignments.md) - Tilldelningsarkitektur
- [Kapitel 6: Nätverksparametrar](6-network-parameters.md) - Tilldelningsfördröjningsvärden
- [Kapitel 7: RPC-referens](7-rpc-reference.md) - RPC-kommandodetaljer

---

[← Föregående: RPC-referens](7-rpc-reference.md) | [📘 Innehållsförteckning](index.md)
