[← Vorige: RPC-referentie](7-rpc-reference.md) | [📘 Inhoudsopgave](index.md)

---

# Hoofdstuk 8: Wallet- en GUI-gebruikershandleiding

Volledige handleiding voor Bitcoin-PoCX Qt-wallet en forging-toewijzingsbeheer.

---

## Inhoudsopgave

1. [Overzicht](#overzicht)
2. [Valuta-eenheden](#valuta-eenheden)
3. [Forging-toewijzingsdialoog](#forging-toewijzingsdialoog)
4. [Transactiegeschiedenis](#transactiegeschiedenis)
5. [Adresvereisten](#adresvereisten)
6. [Mining-integratie](#mining-integratie)
7. [Probleemoplossing](#probleemoplossing)
8. [Beveiligings-best practices](#beveiligings-best-practices)

---

## Overzicht

### Bitcoin-PoCX wallet-functies

De Bitcoin-PoCX Qt-wallet (`bitcoin-qt`) biedt:
- Standaard Bitcoin Core-walletfunctionaliteit (verzenden, ontvangen, transactiebeheer)
- **Forging-toewijzingsmanager**: GUI voor creëren/intrekken van plottoewijzingen
- **Miningfuncties**: Mining-RPC's en forging-toewijzingen zijn altijd beschikbaar wanneer gecompileerd met `ENABLE_POCX=ON`
- **Transactiegeschiedenis**: Toewijzings- en intrekkingstransactieweergave

### De wallet starten

**Alleen node** (geen mining):
```bash
./build/bin/bitcoin-qt
```

**Met RPC** (voor externe miners):
```bash
./build/bin/bitcoin-qt -server
```

**Opdrachtregelalternatief**:
```bash
./build/bin/bitcoind
```

### Miningvereisten

**Voor miningoperaties**:
- Wallet met P2WPKH-adressen en privésleutels
- Externe plotter (`pocx_plotter`) voor plotgeneratie
- Externe miner (`pocx_miner`) voor mining

**Voor pool-mining**:
- Creëer forging-toewijzing naar pooladres
- Geen wallet nodig op de miningmachine; de node van de pool bewaart de forgingsleutel in zijn wallet

---

## Valuta-eenheden

### Eenheidsweergave

Bitcoin-PoCX gebruikt de valuta-eenheid **BTCX** (niet BTC):

| Eenheid | Satoshi's | 1 BTCX weergegeven als |
|---------|-----------|----------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI-instellingen**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Forging-toewijzingsdialoog

### Toegang tot de dialoog

- **Werkbalktab**: "Forging Assignment" in de hoofdwerkbalk (zichtbaar wanneer gecompileerd met `ENABLE_POCX=ON`). Er moet eerst een wallet geladen zijn: klik bij de eerste start op "Create a new wallet" en maak daarna onder Receive een plotadres aan met adrestype "Bech32 (SegWit)".
- **Venstergrootte**: 600×450 pixels

### Dialoogmodi

#### Modus 1: Toewijzing creëren

**Doel**: Delegeer forgingrechten aan pool of ander adres terwijl ploteigenaarschap behouden blijft.

**Gebruiksscenario's**:
- Pool-mining (toewijzen aan pooladres)
- Cold storage (miningsleutel gescheiden van ploteigenaarschap)
- Gedeelde infrastructuur (delegeren aan hot wallet)

**Vereisten**:
- Plotadres (P2WPKH bech32, moet privésleutel bezitten)
- Forgingadres (P2WPKH bech32, anders dan plotadres)
- Wallet ontgrendeld (indien versleuteld). De dialoog vraagt niet om de wachtwoordzin: ontgrendel eerst via Window → Console met `walletpassphrase "your_passphrase" 300`
- Plotadres heeft bevestigde UTXO's

**Stappen**:
1. Selecteer de modus "Create Assignment" (toewijzing creëren)
2. Kies plotadres uit dropdown of voer handmatig in
3. Voer forgingadres in (pool of gedelegeerde)
4. Klik op "Send Assignment" (toewijzing verzenden; de knop heet "Send Transaction" totdat een modus is geselecteerd en is ingeschakeld wanneer de invoer geldig is)
5. Transactie wordt onmiddellijk uitgezonden
6. Toewijzing actief na `nForgingAssignmentDelay` blokken:
   - Mainnet/Testnet: 30 blokken (~1 uur)
   - Regtest: 4 blokken (~8 minuten bij 120s-interval)

**Transactiekosten**: Vast op 10× `minRelayFee` in de GUI; de RPC's `create_assignment` / `revoke_assignment` accepteren een optionele `fee_rate`

**Transactiestructuur**:
- Invoer: UTXO van plotadres (bewijst eigenaarschap)
- OP_RETURN-uitvoer (46-byte script, 44-byte data-payload): `POCX`-markering + plot_address + forging_address
- Wisselgelduitvoer: Terug naar wallet

#### Modus 2: Toewijzing intrekken

**Doel**: Annuleer forging-toewijzing en retourneer rechten naar ploteigenaar.

**Vereisten**:
- Plotadres (moet privésleutel bezitten)
- Plot is in ASSIGNED-status (een plot in ASSIGNING kan pas worden ingetrokken nadat de toewijzing is geactiveerd; anders: "Cannot revoke assignment: plot is in ... state")
- Wallet ontgrendeld (indien versleuteld); ontgrendel zoals beschreven bij Modus 1
- Plotadres heeft bevestigde UTXO's

**Stappen**:
1. Selecteer de modus "Revoke Assignment" (toewijzing intrekken)
2. Kies plotadres
3. Klik op "Send Revocation" (intrekking verzenden)
4. Transactie wordt onmiddellijk uitgezonden
5. Intrekking effectief na `nForgingRevocationDelay` blokken:
   - Mainnet/Testnet: 720 blokken (~24 uur)
   - Regtest: 8 blokken (~16 minuten bij 120s-interval)

**Effect**:
- Forgingadres kan nog steeds forgen tijdens vertragingsperiode
- Ploteigenaar krijgt rechten terug na voltooide intrekking
- Kan daarna nieuwe toewijzing maken

**Transactiestructuur**:
- Invoer: UTXO van plotadres (bewijst eigenaarschap)
- OP_RETURN-uitvoer (26-byte script, 24-byte data-payload): `XCOP`-markering + plot_address
- Wisselgelduitvoer: Terug naar wallet

#### Modus 3: Toewijzingsstatus controleren

**Doel**: Vraag huidige toewijzingsstatus op voor elk plotadres.

**Vereisten**: Geladen wallet (alleen-lezen, geen privésleutels of ontgrendeling nodig). Gebruik zonder wallet `bitcoin-cli get_assignment`.

**Stappen**:
1. Selecteer de modus "Check Assignment Status" (toewijzingsstatus controleren)
2. Voer plotadres in
3. Klik op "Check Status" (status controleren)
4. Statusvak toont huidige status met details

**Statusindicatoren** (kleurgecodeerd):

**Grijs - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Oranje - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Groen - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Rood-oranje - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Rood - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Transactiegeschiedenis

### Toewijzingstransactieweergave

- **Type**: "Assignment" (toewijzing)
- **Pictogram**: Miningpictogram (zelfde als geminde blokken)
- **Adreskolom**: Plotadres (adres waarvan forgingrechten worden toegewezen)
- **Bedragkolom**: Transactiekosten (negatief, uitgaande transactie)
- **Statuskolom**: Bevestigingsaantal (0-6+)

**Details** (wanneer aangeklikt):
- Transactie-ID
- Plotadres van toewijzing
- Forgingadres van toewijzing (geparsed uit OP_RETURN)
- Activeringshoogte van toewijzing ("Pending confirmation" tot de transactie is bevestigd)
- Transactiekosten
- Tijdstempel

### Intrekkingstransactieweergave

- **Type**: "Revocation" (intrekking)
- **Pictogram**: Miningpictogram
- **Adreskolom**: Plotadres
- **Bedragkolom**: Transactiekosten (negatief)
- **Statuskolom**: Bevestigingsaantal

**Details** (wanneer aangeklikt):
- Transactie-ID
- Plotadres van intrekking
- Effectieve hoogte van intrekking
- Transactiekosten
- Tijdstempel

### Transactiefiltering

**Beschikbare filters**:
- "All" (alle; standaard, omvat toewijzingen/intrekkingen)
- Datumbereik
- Minimumbedrag
- Zoeken op adres
- Zoeken op transactie-ID
- Zoeken op label (indien adres gelabeld)

**Opmerking**: Toewijzings-/intrekkingstransacties verschijnen momenteel onder het filter "All". Een specifiek typefilter is nog niet geïmplementeerd.

### Transactiesortering

**Sorteervolgorde** (op UI-sorteersleutel):
- Verzonden (SendToAddress, SendToOther)
- Ontvangen (RecvWithAddress, RecvFromOther)
- Toewijzing (PoCXAssignment)
- Intrekking (PoCXRevocation)
- Overig / Gegenereerd

---

## Adresvereisten

### Alleen P2WPKH (SegWit v0)

**Forgingoperaties vereisen**:
- Bech32-gecodeerde adressen (beginnend met "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) formaat
- 20-byte sleutelhash

**NIET ondersteund**:
- P2PKH (legacy, beginnend met "b" op mainnet)
- P2SH (wrapped SegWit, beginnend met "d" op mainnet)
- P2TR (Taproot, beginnend met "pocx1p")

**Rationale**: PoCX-blokhandtekeningen vereisen specifiek witness v0-formaat voor bewijsvalidatie.

### Adresdropdown-filtering

**Plotadres ComboBox**:
- Automatisch gevuld met ontvangstadressen van wallet
- Filtert niet-P2WPKH-adressen eruit
- Toont formaat: "Label (address)" indien gelabeld, anders alleen adres
- Eerste item: "-- Enter custom address --" (aangepast adres invoeren) voor handmatige invoer

**Handmatige invoer**:
- Valideert formaat wanneer ingevoerd
- Moet geldige bech32 P2WPKH zijn
- Knop uitgeschakeld bij ongeldig formaat

### Validatiefoutmeldingen

**Dialoogfouten**:
- "Plot address must be segwit v0 (bech32)"
- Een ongeldig forgingadres schakelt de verzendknop stilzwijgend uit
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (wallet is vergrendeld; de RPC's melden in plaats daarvan "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Mining-integratie

### Setupvereisten

**Node-configuratie**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Walletvereisten**:
- P2WPKH-adressen voor ploteigenaarschap
- Privésleutel van het plotadres (of van het forgingadres zolang een toewijzing actief is)
- Bevestigde UTXO's voor transactiecreatie

**Externe tools**:
- `pocx_plotter`: Genereer plotbestanden
- `pocx_miner`: Scan plots en dien nonces in

### Workflow

#### Solo-mining

1. **Genereer plotbestanden**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. De optionele `-x <scaling_level>` stelt het schaalniveau van het plot in (standaard: 1).

2. **Start node** met RPC ingeschakeld:
   ```bash
   bitcoin-qt -server
   ```

3. **Configureer miner** in `miner_config.yaml`:
   - Stel onder `chains:` het RPC-eindpunt van de node in (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), cookie-authenticatie (`rpc_auth` met `type: cookie` en `cookie_path` dat naar het `.cookie`-bestand in de datamap van de node wijst) en `submission_mode: wallet`
   - Vermeld de plotbestandsmappen onder `plot_dirs:`

4. **Start mining**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitor**:
   - Miner roept `get_mining_info` aan elk blok
   - Scant plots voor beste deadline
   - Roept `submit_nonce` aan wanneer oplossing gevonden
   - Node valideert en forgt blok automatisch

#### Pool-mining

1. **Genereer plotbestanden** (zelfde als solo-mining)

2. **Creëer forging-toewijzing**:
   - Open forging-toewijzingsdialoog
   - Selecteer plotadres
   - Voer forgingadres van pool in
   - Klik op "Send Assignment"
   - Wacht op activeringsvertraging (30 blokken mainnet/testnet)

3. **Configureer miner**:
   - Wijs naar **pool**-eindpunt (niet lokale node)
   - Pool handelt `submit_nonce` naar keten af

4. **Pool-operatie**:
   - Pool-wallet heeft privésleutels van het forgingadres
   - Pool valideert indieningen van miners
   - Pool roept `submit_nonce` aan naar blockchain
   - Pool distribueert beloningen per poolbeleid

### Coinbase-beloningen

**Geen toewijzing**:
- Coinbase betaalt ploteigenaaradres direct
- Controleer saldo in plotadres

**Met toewijzing**:
- Coinbase betaalt forgingadres
- Pool ontvangt beloningen
- Miner ontvangt aandeel van pool

Dit is het standaardgedrag van de node. Een pool kan deelnemers rechtstreeks uitbetalen via de parameter `coinbase_outputs` van `submit_nonce`, en de coinbase-bestemming wordt niet door consensus afgedwongen.

**Beloningsschema**:
- Initieel: 10 BTCX per blok
- Halvering: Elke 1050000 blokken (~4 jaar)
- Schema: 10 → 5 → 2.5 → 1.25 → ...

---

## Probleemoplossing

### Veelvoorkomende problemen

#### "Cannot create transactions with watch-only wallet"

- **Oorzaak**: De geladen wallet is aangemaakt met uitgeschakelde privésleutels
- **Oplossing**: Open of maak een wallet waarin privésleutels zijn ingeschakeld (File → Create Wallet…, laat "Disable Private Keys" uitgevinkt), importeer daar de plotsleutel met de RPC `importdescriptors` (bijv. een `wpkh(<WIF>)`-descriptor) en selecteer die wallet

#### "Cannot create assignment: plot is in ... state"

- **Oorzaak**: Plot is niet in UNASSIGNED- of REVOKED-status
- **Oplossing**:

1. Trek bestaande toewijzing in
2. Wacht op intrekkingsvertraging (720 blokken mainnet/testnet, 8 blokken regtest)
3. Creëer nieuwe toewijzing

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Oorzaak**: Adres is niet P2WPKH bech32
- **Oplossing**:
  - Gebruik adressen beginnend met "pocx1q" (mainnet) of "tpocx1q" (testnet)
  - Genereer nieuw adres indien nodig: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Oorzaak**: Netwerkmempool-congestie of kosten te laag voor relay
- **Oplossing**:
  - Gebruik de RPC `create_assignment` / `revoke_assignment` met een hogere `fee_rate` (de kosten in de dialoog zijn vast)
  - Wacht tot de mempool leger is

#### "ASSIGNING - Assignment pending activation"

- **Oorzaak**: Activeringsvertraging nog niet verstreken
- **Oplossing**:
  - Controleer status: blokken resterend tot activering
  - Wacht tot vertragingsperiode voltooid is

#### "No coins available at the plot address"

- **Oorzaak**: Plotadres heeft geen bevestigde UTXO's
- **Oplossing**:

1. Stuur fondsen naar plotadres
2. Wacht op 1 bevestiging
3. Probeer toewijzingscreatie opnieuw

### Debug-stappen

1. **Controleer walletstatus**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verifieer adreseigenaarschap**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Controleer: "ismine": true, "solvable": true
   ```

3. **Controleer toewijzingsstatus**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Bekijk recente transacties**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Controleer node-synchronisatie**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verifieer: blocks == headers (volledig gesynchroniseerd)
   ```

---

## Beveiligings-best practices

### Plotadresbeveiliging

**Sleutelbeheer**:
- Sla privésleutels van het plotadres veilig op
- Toewijzingstransacties bewijzen eigenaarschap via handtekening
- Alleen ploteigenaar kan toewijzingen creëren/intrekken

**Back-up**:
- Maak regelmatig back-up van wallet (`backupwallet`)
- Sla wallet.dat op op veilige locatie

### Forgingadresdelegatie

**Beveiligingsmodel**:
- Forgingadres ontvangt blokbeloningen
- Forgingadres kan blokken ondertekenen (mining)
- Forgingadres **kan** toewijzing **niet** wijzigen of intrekken
- Ploteigenaar behoudt volledige controle

**Gebruiksscenario's**:
- **Hot wallet-delegatie**: Plotsleutel in cold storage, forgingsleutel in hot wallet voor mining
- **Pool-mining**: Delegeer aan pool, behoud ploteigenaarschap
- **Gedeelde infrastructuur**: Meerdere miners, één forgingadres

### Netwerktijdsynchronisatie

**Belang**:
- PoCX-consensus vereist nauwkeurige tijd
- Klokverschuiving >10s triggert waarschuwing
- Klokverschuiving >15s voorkomt mining

**Oplossing**:
- Houd systeemklok gesynchroniseerd met NTP
- Monitor: `bitcoin-cli getnetworkinfo` voor tijdsverschuivingswaarschuwingen
- Gebruik betrouwbare NTP-servers

### Toewijzingsvertragingen

**Activeringsvertraging** (30 blokken mainnet/testnet):
- Voorkomt snelle hertoewijzing tijdens ketenvorken
- Staat netwerk toe consensus te bereiken
- Kan niet worden omzeild

**Intrekkingsvertraging** (720 blokken mainnet/testnet):
- Biedt stabiliteit voor miningpools
- Voorkomt toewijzings-"griefing"-aanvallen
- Forgingadres blijft actief tijdens vertraging

### Walletversleuteling

**Versleuteling inschakelen**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Ontgrendelen voor transacties**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Best practices**:
- Gebruik sterke wachtwoordzin (20+ tekens)
- Sla wachtwoordzin niet op in platte tekst
- Vergrendel de wallet na het creëren van toewijzingen, tenzij deze node solo-minet: voor het ondertekenen van blokken moet de wallet ontgrendeld zijn. Een solo-minende node moet ontgrendeld blijven (`walletpassphrase "your_passphrase" <seconds>` met een time-out die de miningsessie dekt); anders mislukt `submit_nonce` met "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Codereferenties

- **Forging-toewijzingsdialoog**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Transactieweergave**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Transactieparsing**: `src/qt/transactionrecord.cpp`
- **Wallet-integratie**: `src/pocx/assignments/transactions.cpp`
- **Toewijzings-RPC's**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI-main**: `src/qt/bitcoingui.cpp`

---

## Kruisverwijzingen

Gerelateerde hoofdstukken:
- [Hoofdstuk 3: Consensus en mining](3-consensus-and-mining.md) - Miningproces
- [Hoofdstuk 4: Forging-toewijzingen](4-forging-assignments.md) - Toewijzingsarchitectuur
- [Hoofdstuk 6: Netwerkparameters](6-network-parameters.md) - Toewijzingsvertragingswaarden
- [Hoofdstuk 7: RPC-referentie](7-rpc-reference.md) - RPC-opdrachtdetails

---

[← Vorige: RPC-referentie](7-rpc-reference.md) | [📘 Inhoudsopgave](index.md)
