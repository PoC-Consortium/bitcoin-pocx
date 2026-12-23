[← Předchozí: Reference RPC](7-rpc-reference.md) | [📘 Obsah](index.md)

---

# Kapitola 8: Průvodce peněženkou a GUI

Kompletní průvodce Qt peněženkou Bitcoin-PoCX a správou forging přiřazení.

---

## Obsah

1. [Přehled](#přehled)
2. [Měnové jednotky](#měnové-jednotky)
3. [Dialog forging přiřazení](#dialog-forging-přiřazení)
4. [Historie transakcí](#historie-transakcí)
5. [Požadavky na adresy](#požadavky-na-adresy)
6. [Integrace těžby](#integrace-těžby)
7. [Řešení problémů](#řešení-problémů)
8. [Osvědčené bezpečnostní postupy](#osvědčené-bezpečnostní-postupy)

---

## Přehled

### Funkce peněženky Bitcoin-PoCX

Qt peněženka Bitcoin-PoCX (`bitcoin-qt`) poskytuje:
- Standardní funkce peněženky Bitcoin Core (odesílání, příjem, správa transakcí)
- **Správce forging přiřazení**: GUI pro vytváření/revokaci přiřazení plotů
- **Těžební funkce**: Těžební RPC a forging přiřazení jsou vždy dostupné při kompilaci s `ENABLE_POCX=ON`
- **Historie transakcí**: Zobrazení transakcí přiřazení a revokace

### Spuštění peněženky

**Pouze uzel** (bez těžby):
```bash
./build/bin/bitcoin-qt
```

**S RPC** (pro externí těžaře):
```bash
./build/bin/bitcoin-qt -server
```

**Alternativa příkazového řádku**:
```bash
./build/bin/bitcoind
```

### Požadavky na těžbu

**Pro těžební operace**:
- Peněženka s P2WPKH adresami a privátními klíči
- Externí plotter (`pocx_plotter`) pro generování plotů
- Externí těžební software (`pocx_miner`) pro těžbu

**Pro poolovou těžbu**:
- Vytvořte forging přiřazení na adresu poolu
- Na těžebním stroji není peněženka potřeba; forging klíč drží ve své peněžence uzel poolu

---

## Měnové jednotky

### Zobrazení jednotek

Bitcoin-PoCX používá měnovou jednotku **BTCX** (ne BTC):

| Jednotka | Satoshi | 1 BTCX se zobrazí jako |
|----------|---------|-----------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Nastavení GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Dialog forging přiřazení

### Přístup k dialogu

- **Záložka v panelu nástrojů**: "Forging Assignment" v hlavním panelu nástrojů (viditelná při kompilaci s `ENABLE_POCX=ON`). Nejprve musí být načtena peněženka: při prvním spuštění klikněte na "Create a new wallet" (vytvořit novou peněženku) a poté v záložce Receive vytvořte adresu plotu s typem adresy "Bech32 (SegWit)".
- **Velikost okna**: 600×450 pixelů

### Režimy dialogu

#### Režim 1: Vytvořit přiřazení

**Účel**: Delegovat práva na forging na pool nebo jinou adresu při zachování vlastnictví plotu.

**Případy použití**:
- Poolová těžba (přiřadit na adresu poolu)
- Studené úložiště (těžební klíč oddělený od vlastnictví plotu)
- Sdílená infrastruktura (delegovat na hot wallet)

**Požadavky**:
- Adresa plotu (P2WPKH bech32, musíte vlastnit privátní klíč)
- Forging adresa (P2WPKH bech32, odlišná od adresy plotu)
- Peněženka odemčena (pokud je zašifrována). Dialog se na heslo neptá: nejprve peněženku odemkněte v Window → Console příkazem `walletpassphrase "your_passphrase" 300`
- Adresa plotu má potvrzená UTXO

**Kroky**:
1. Vyberte režim "Create Assignment" (vytvořit přiřazení)
2. Vyberte adresu plotu z rozbalovací nabídky nebo zadejte ručně
3. Zadejte forging adresu (pool nebo delegát)
4. Klikněte na "Send Assignment" (odeslat přiřazení; dokud není vybrán režim, nese tlačítko popisek "Send Transaction"; povoleno je, když jsou vstupy platné)
5. Transakce okamžitě vysílána
6. Přiřazení aktivní po `nForgingAssignmentDelay` blocích:
   - Mainnet/Testnet: 30 bloků (~1 hodina)
   - Regtest: 4 bloky (~8 minut při rozestupu 120s)

**Transakční poplatek**: V GUI pevně 10× `minRelayFee`; RPC `create_assignment` / `revoke_assignment` přijímají volitelný parametr `fee_rate`

**Struktura transakce**:
- Vstup: UTXO z adresy plotu (prokazuje vlastnictví)
- Výstup OP_RETURN (46bajtový skript, 44bajtová datová část): marker `POCX` + plot_address + forging_address
- Výstup pro zbytek: Vrácen do peněženky

#### Režim 2: Revokovat přiřazení

**Účel**: Revokovat forging přiřazení a vrátit práva vlastníkovi plotu.

**Požadavky**:
- Adresa plotu (musíte vlastnit privátní klíč)
- Plot je ve stavu ASSIGNED (plot ve stavu ASSIGNING nelze revokovat, dokud se přiřazení neaktivuje; jinak: "Cannot revoke assignment: plot is in ... state")
- Peněženka odemčena (pokud je zašifrována); odemkněte ji, jak je popsáno u režimu 1
- Adresa plotu má potvrzená UTXO

**Kroky**:
1. Vyberte režim "Revoke Assignment" (revokovat přiřazení)
2. Vyberte adresu plotu
3. Klikněte na "Send Revocation" (odeslat revokaci)
4. Transakce okamžitě vysílána
5. Revokace účinná po `nForgingRevocationDelay` blocích:
   - Mainnet/Testnet: 720 bloků (~24 hodin)
   - Regtest: 8 bloků (~16 minut při rozestupu 120s)

**Efekt**:
- Forging adresa může stále forgovat během období zpoždění
- Vlastník plotu získává zpět práva po dokončení revokace
- Poté může vytvořit nové přiřazení

**Struktura transakce**:
- Vstup: UTXO z adresy plotu (prokazuje vlastnictví)
- Výstup OP_RETURN (26bajtový skript, 24bajtová datová část): marker `XCOP` + plot_address
- Výstup pro zbytek: Vrácen do peněženky

#### Režim 3: Zkontrolovat stav přiřazení

**Účel**: Dotaz na aktuální stav přiřazení pro libovolnou adresu plotu.

**Požadavky**: Načtená peněženka (pouze pro čtení, privátní klíče ani odemčení nejsou potřeba). Bez peněženky použijte `bitcoin-cli get_assignment`.

**Kroky**:
1. Vyberte režim "Check Assignment Status" (zkontrolovat stav přiřazení)
2. Zadejte adresu plotu
3. Klikněte na "Check Status" (zkontrolovat stav)
4. Stavový box zobrazí aktuální stav s detaily

**Indikátory stavu** (barevně kódované):

**Šedá - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Oranžová - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Zelená - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Červenooranžová - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Červená - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Historie transakcí

### Zobrazení transakce přiřazení

- **Typ**: "Assignment" (přiřazení)
- **Ikona**: Ikona těžby (stejná jako vytěžené bloky)
- **Sloupec adresy**: Adresa plotu (adresa, jejíž práva na forging jsou přiřazována)
- **Sloupec částky**: Transakční poplatek (záporný, odchozí transakce)
- **Sloupec stavu**: Počet potvrzení (0-6+)

**Detaily** (po kliknutí):
- ID transakce
- Adresa plotu přiřazení
- Forging adresa přiřazení (parsována z OP_RETURN)
- Výška aktivace přiřazení ("Pending confirmation", dokud není potvrzeno)
- Transakční poplatek
- Časové razítko

### Zobrazení transakce revokace

- **Typ**: "Revocation" (revokace)
- **Ikona**: Ikona těžby
- **Sloupec adresy**: Adresa plotu
- **Sloupec částky**: Transakční poplatek (záporný)
- **Sloupec stavu**: Počet potvrzení

**Detaily** (po kliknutí):
- ID transakce
- Adresa plotu revokace
- Výška účinnosti revokace
- Transakční poplatek
- Časové razítko

### Filtrování transakcí

**Dostupné filtry**:
- "All" (vše; výchozí, zahrnuje přiřazení/revokace)
- Rozsah dat
- Minimální částka
- Hledání podle adresy
- Hledání podle ID transakce
- Hledání podle štítku (pokud je adresa označena)

**Poznámka**: Transakce přiřazení/revokace se aktuálně zobrazují pod filtrem "All". Dedikovaný filtr typu zatím není implementován.

### Řazení transakcí

**Pořadí řazení** (podle řadicího klíče UI):
- Odesláno (SendToAddress, SendToOther)
- Přijato (RecvWithAddress, RecvFromOther)
- Přiřazení (PoCXAssignment)
- Revokace (PoCXRevocation)
- Ostatní / Vygenerováno

---

## Požadavky na adresy

### Pouze P2WPKH (SegWit v0)

**Forging operace vyžadují**:
- Bech32 kódované adresy (začínající na "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- Formát P2WPKH (Pay-to-Witness-Public-Key-Hash)
- 20bajtový hash klíče

**NEPODPOROVÁNO**:
- P2PKH (legacy, na mainnetu začínající na "b")
- P2SH (zabalený SegWit, na mainnetu začínající na "d")
- P2TR (Taproot, začínající na "pocx1p")

**Zdůvodnění**: Podpisy bloků PoCX vyžadují specifický formát witness v0 pro validaci důkazu.

### Filtrování rozbalovací nabídky adres

**ComboBox adresy plotu**:
- Automaticky naplněn přijímacími adresami peněženky
- Odfiltruje non-P2WPKH adresy
- Zobrazuje formát: "Label (address)", pokud má adresa štítek, jinak pouze adresu
- První položka: "-- Enter custom address --" pro ruční zadání

**Ruční zadání**:
- Validuje formát při zadání
- Musí být platný bech32 P2WPKH
- Tlačítko zakázáno, pokud je formát neplatný

### Chybové zprávy validace

**Chyby dialogu**:
- "Plot address must be segwit v0 (bech32)"
- Neplatná forging adresa bez upozornění zakáže tlačítko pro odeslání
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (peněženka je uzamčena; RPC místo toho hlásí "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Integrace těžby

### Požadavky na nastavení

**Konfigurace uzlu**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Požadavky na peněženku**:
- P2WPKH adresy pro vlastnictví plotu
- Privátní klíč adresy plotu (nebo forging adresy, dokud je přiřazení aktivní)
- Potvrzená UTXO pro vytváření transakcí

**Externí nástroje**:
- `pocx_plotter`: Generování plot souborů
- `pocx_miner`: Skenování plotů a odesílání nonce

### Workflow

#### Sólová těžba

1. **Vygenerovat plot soubory**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Volitelný přepínač `-x <scaling_level>` nastavuje úroveň škálování plotu (výchozí: 1).

2. **Spustit uzel** s povoleným RPC:
   ```bash
   bitcoin-qt -server
   ```

3. **Nakonfigurovat těžební software** v `miner_config.yaml`:
   - Pod `chains:` nastavte RPC endpoint uzlu (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), autentizaci pomocí cookie (`rpc_auth` s `type: cookie` a `cookie_path` ukazujícím na soubor `.cookie` v datovém adresáři uzlu) a `submission_mode: wallet`
   - Pod `plot_dirs:` uveďte adresáře s plot soubory

4. **Spustit těžbu**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitorovat**:
   - Těžební software volá `get_mining_info` každý blok
   - Skenuje ploty pro nejlepší deadline
   - Volá `submit_nonce`, když je nalezeno řešení
   - Uzel automaticky validuje a forguje blok

#### Poolová těžba

1. **Vygenerovat plot soubory** (stejné jako sólová těžba)

2. **Vytvořit forging přiřazení**:
   - Otevřít dialog forging přiřazení
   - Vybrat adresu plotu
   - Zadat forging adresu poolu
   - Kliknout na "Send Assignment"
   - Čekat na zpoždění aktivace (30 bloků mainnet/testnet)

3. **Nakonfigurovat těžební software**:
   - Nasměrovat na endpoint **poolu** (ne lokální uzel)
   - Pool zpracovává `submit_nonce` do řetězce

4. **Provoz poolu**:
   - Peněženka poolu má privátní klíče forging adresy
   - Pool validuje odesílání od těžařů
   - Pool volá `submit_nonce` do blockchainu
   - Pool distribuuje odměny podle politiky poolu

### Odměny coinbase

**Bez přiřazení**:
- Coinbase platí přímo na adresu vlastníka plotu
- Zkontrolujte zůstatek na adrese plotu

**S přiřazením**:
- Coinbase platí na forging adresu
- Pool přijímá odměny
- Těžař přijímá podíl od poolu

Toto je výchozí chování uzlu. Pool může své účastníky vyplácet přímo prostřednictvím parametru `coinbase_outputs` volání `submit_nonce` a cíl coinbase není vynucován konsenzem.

**Harmonogram odměn**:
- Počáteční: 10 BTCX za blok
- Halving: Každých 1050000 bloků (~4 roky)
- Harmonogram: 10 → 5 → 2.5 → 1.25 → ...

---

## Řešení problémů

### Běžné problémy

#### "Cannot create transactions with watch-only wallet"

- **Příčina**: Načtená peněženka byla vytvořena se zakázanými privátními klíči
- **Řešení**: Otevřete nebo vytvořte peněženku s povolenými privátními klíči (File → Create Wallet…, volbu "Disable Private Keys" nechte nezaškrtnutou), importujte do ní klíč plotu přes RPC `importdescriptors` (např. deskriptor `wpkh(<WIF>)`) a tuto peněženku vyberte

#### "Cannot create assignment: plot is in ... state"

- **Příčina**: Plot není ve stavu UNASSIGNED ani REVOKED
- **Řešení**:

1. Revokujte existující přiřazení
2. Čekejte na zpoždění revokace (720 bloků mainnet/testnet, 8 bloků regtest)
3. Vytvořte nové přiřazení

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Příčina**: Adresa není P2WPKH bech32
- **Řešení**:
  - Použijte adresy začínající na "pocx1q" (mainnet) nebo "tpocx1q" (testnet)
  - V případě potřeby vygenerujte novou adresu: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Příčina**: Zatížení mempoolu sítě nebo poplatek příliš nízký pro přenos
- **Řešení**:
  - Použijte RPC `create_assignment` / `revoke_assignment` s vyšším `fee_rate` (poplatek v dialogu je pevný)
  - Čekejte na vyčištění mempoolu

#### "ASSIGNING - Assignment pending activation"

- **Příčina**: Zpoždění aktivace ještě neuplynulo
- **Řešení**:
  - Zkontrolujte stav: zbývající bloky do aktivace
  - Čekejte na dokončení období zpoždění

#### "No coins available at the plot address"

- **Příčina**: Adresa plotu nemá potvrzená UTXO
- **Řešení**:

1. Odešlete prostředky na adresu plotu
2. Čekejte na 1 potvrzení
3. Zkuste znovu vytvořit přiřazení

### Kroky ladění

1. **Zkontrolujte stav peněženky**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Ověřte vlastnictví adresy**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Zkontrolujte: "ismine": true, "solvable": true
   ```

3. **Zkontrolujte stav přiřazení**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Zobrazit nedávné transakce**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Zkontrolovat synchronizaci uzlu**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Ověřte: blocks == headers (plně synchronizováno)
   ```

---

## Osvědčené bezpečnostní postupy

### Bezpečnost adresy plotu

**Správa klíčů**:
- Ukládejte privátní klíče adresy plotu bezpečně
- Transakce přiřazení prokazují vlastnictví podpisem
- Pouze vlastník plotu může vytvářet/revokovat přiřazení

**Záloha**:
- Pravidelně zálohujte peněženku (`backupwallet`)
- Ukládejte wallet.dat na bezpečném místě

### Delegování forging adresy

**Bezpečnostní model**:
- Forging adresa přijímá odměny za bloky
- Forging adresa může podepisovat bloky (těžba)
- Forging adresa **nemůže** modifikovat nebo revokovat přiřazení
- Vlastník plotu si zachovává plnou kontrolu

**Případy použití**:
- **Delegování hot wallet**: Klíč plotu ve studeném úložišti, forging klíč v hot wallet pro těžbu
- **Poolová těžba**: Delegovat na pool, zachovat vlastnictví plotu
- **Sdílená infrastruktura**: Více těžařů, jedna forging adresa

### Synchronizace síťového času

**Důležitost**:
- Konsenzus PoCX vyžaduje přesný čas
- Drift hodin >10s spouští varování
- Drift hodin >15s zabraňuje těžbě

**Řešení**:
- Udržujte systémové hodiny synchronizované s NTP
- Monitorujte: `bitcoin-cli getnetworkinfo` pro varování o časovém offsetu
- Používejte spolehlivé NTP servery

### Zpoždění přiřazení

**Zpoždění aktivace** (30 bloků mainnet/testnet):
- Zabraňuje rychlému přeřazení během forků řetězce
- Umožňuje síti dosáhnout konsenzu
- Nelze obejít

**Zpoždění revokace** (720 bloků mainnet/testnet):
- Poskytuje stabilitu pro těžební pooly
- Zabraňuje útokům "griefingu" přiřazením
- Forging adresa zůstává aktivní během zpoždění

### Šifrování peněženky

**Povolení šifrování**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Odemčení pro transakce**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Osvědčené postupy**:
- Používejte silné heslo (20+ znaků)
- Neukládejte heslo v prostém textu
- Po vytvoření přiřazení peněženku zamkněte, ledaže tento uzel těží sólově: podepisování bloků vyžaduje odemčenou peněženku. Sólově těžící uzel musí zůstat odemčený (`walletpassphrase "your_passphrase" <seconds>` s časovým limitem pokrývajícím celou dobu těžby); jinak `submit_nonce` selže s "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Reference kódu

- **Dialog forging přiřazení**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Zobrazení transakcí**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Parsování transakcí**: `src/qt/transactionrecord.cpp`
- **Integrace peněženky**: `src/pocx/assignments/transactions.cpp`
- **RPC přiřazení**: `src/pocx/rpc/assignments_wallet.cpp`
- **Hlavní GUI**: `src/qt/bitcoingui.cpp`

---

## Křížové odkazy

Související kapitoly:
- [Kapitola 3: Konsenzus a těžba](3-consensus-and-mining.md) - Proces těžby
- [Kapitola 4: Forging přiřazení](4-forging-assignments.md) - Architektura přiřazení
- [Kapitola 6: Síťové parametry](6-network-parameters.md) - Hodnoty zpoždění přiřazení
- [Kapitola 7: Reference RPC](7-rpc-reference.md) - Detaily RPC příkazů

---

[← Předchozí: Reference RPC](7-rpc-reference.md) | [📘 Obsah](index.md)
