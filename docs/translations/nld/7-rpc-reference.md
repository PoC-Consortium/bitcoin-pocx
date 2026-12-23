[← Vorige: Netwerkparameters](6-network-parameters.md) | [📘 Inhoudsopgave](index.md) | [Volgende: Wallet-handleiding →](8-wallet-guide.md)

---

# Hoofdstuk 7: RPC-interface-referentie

Volledige referentie voor Bitcoin-PoCX RPC-opdrachten, inclusief mining-RPC's, toewijzingsbeheer en aangepaste blockchain-RPC's.

---

## Inhoudsopgave

1. [Configuratie](#configuratie)
2. [PoCX Mining-RPC's](#pocx-mining-rpcs)
3. [Toewijzings-RPC's](#toewijzings-rpcs)
4. [Aangepaste blockchain-RPC's](#aangepaste-blockchain-rpcs)
5. [Uitgeschakelde en beperkte RPC's](#uitgeschakelde-en-beperkte-rpcs)
6. [Integratievoorbeelden](#integratievoorbeelden)
7. [Foutafhandeling](#foutafhandeling)

---

## Configuratie

### Mining-RPC's

`get_mining_info` is altijd beschikbaar wanneer gecompileerd met `ENABLE_POCX=ON`; `submit_nonce` vereist daarnaast een build met wallet-ondersteuning (`ENABLE_WALLET`). Standaard RPC-authenticatie is vereist. `submit_nonce` wordt alleen begrensd door de indieningswachtrij (1000 items); als de wachtrij vol is, mislukt de aanroep en moet de miner het opnieuw proberen.

**Implementatie**: `src/pocx/rpc/mining.cpp`

---

## PoCX Mining-RPC's

### get_mining_info

**Categorie**: mining

**Vereist wallet**: Nee

**Doel**: Retourneert huidige miningparameters die nodig zijn voor externe miners om plotbestanden te scannen en deadlines te berekenen.

**Parameters**: Geen

**Retourwaarden**:
```jsonc
{
  "blocks": 12344,                           // numeriek, huidige blokhoogte
  "currentblockweight": 4000,                // numeriek, optioneel (laatst samengestelde blok)
  "currentblocktx": 0,                       // numeriek, optioneel (laatst samengestelde blok)
  "pooledtx": 3,                             // numeriek, mempool-transacties
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // netwerknaam
  "signet_challenge": "5121...",             // hex, alleen signet
  "generation_signature": "abc123...",       // hex, 64 tekens
  "base_target": 36650387592,                // numeriek
  "height": 12345,                           // numeriek, volgende blokhoogte
  "block_hash": "def456...",                 // hex, huidige ketentip
  "target_quality": 18446744073709551615,    // uint64_max (alle oplossingen geaccepteerd)
  "minimum_compression_level": 1,            // numeriek
  "target_compression_level": 2,             // numeriek
  "warnings": []                             // array van strings (netwerk- en blockchainwaarschuwingen)
}
```

**Veldbeschrijvingen**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Algemene nodevelden, zoals in `getmininginfo` van Bitcoin Core
- `generation_signature`: Deterministische mining-entropie voor deze blokhoogte
- `base_target`: Huidige moeilijkheid (hoger = makkelijker)
- `height`: Blokhoogte waar miners op moeten mikken
- `block_hash`: Hash van de huidige ketentip (het ouderblok van het blok dat wordt gemined). Moet ongewijzigd worden teruggegeven aan `submit_nonce`; een afwijkende waarde wordt als verouderd afgewezen
- `target_quality`: Kwaliteitsdrempel (momenteel uint64_max, geen filtering)
- `minimum_compression_level`: Minimaal geaccepteerd schaalniveau
- `target_compression_level`: Aanbevolen schaalniveau

**Foutcodes**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Node importeert of herindexeert blokken (wordt niet gegeven tijdens normale netwerksynchronisatie)

**Voorbeeld**:
```bash
bitcoin-cli get_mining_info
```

**Implementatie**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Categorie**: mining

**Vereist wallet**: Ja (voor privésleutels)

**Doel**: Dien een PoCX-miningoplossing in. Valideert bewijs, plaatst in wachtrij voor time-bended forging, en creëert automatisch blok op geplande tijd.

**Parameters**:
1. `block_hash` (string hex, vereist) - Hash van de huidige ketentip (`block_hash` uit `get_mining_info`)
2. `height` (numeriek, vereist) - Hoogte van het blok dat wordt gemined (`height` uit `get_mining_info`)
3. `generation_signature` (string hex, vereist) - Generatiehandtekening (64 tekens)
4. `base_target` (numeriek, vereist) - Base target voor dit blok
5. `account_id` (string hex, vereist) - Account-ID (exact 40 hex-tekens = 20 bytes; een adres wordt niet geaccepteerd)
6. `seed` (string hex, vereist) - Plotseed (64 hex-tekens = 32 bytes)
7. `nonce` (numeriek, vereist) - Mining-nonce
8. `compression` (numeriek, vereist) - Schaalniveau van het plot; moet binnen `minimum_compression_level`..`target_compression_level` uit `get_mining_info` liggen (momenteel 1-2)
9. `raw_quality` (numeriek, vereist) - Door de miner berekende kwaliteit (adviserend; de node herberekent deze)
10. `coinbase_outputs` (array, optioneel) - Uitbetalingsverdeling voor pools `[{"address": "...", "amount_sat": n}, ...]`; het restant (niet-toegewezen beloning plus alle transactiekosten) gaat naar de effectieve ondertekenaar. Weggelaten = één uitvoer naar de effectieve ondertekenaar

**Retourwaarden** (succes):
```jsonc
{
  "raw_quality": 120,       // ruwe kwaliteit uit bewijsvalidatie
  "poc_time": 45            // time-bended forgetijd in seconden
}
```

Er is geen `accepted`-veld. Bij afwijzing retourneert de RPC **geen** JSON-object — er wordt een `JSONRPCError` gegooid (zie Foutcodes hieronder).

**Validatiestappen**:
1. **Formaatvalidatie** (fail-fast):
   - Account-ID: exact 40 hex-tekens
   - Seed: exact 64 hex-tekens
2. **Contextvalidatie**:
   - Blokhash moet overeenkomen met huidige tip
   - Hoogte moet overeenkomen met huidige tip + 1
   - Generatiehandtekening moet overeenkomen met huidige
   - Base target moet overeenkomen met huidige
3. **Walletverificatie**:
   - Bepaal effectieve ondertekenaar (controleer op actieve toewijzingen)
   - Verifieer dat wallet privésleutel heeft voor effectieve ondertekenaar
4. **Bewijsvalidatie** (duur):
   - Valideer PoCX-bewijs met compressiegrenzen
   - Bereken ruwe kwaliteit
5. **Scheduler-indiening**:
   - Plaats nonce in wachtrij voor time-bended forging
   - Blok wordt automatisch gecreëerd op forge_time

**Foutcodes** (gegooid als `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Ongeldig formaat (account_id, seed), hoogte komt niet overeen (`"Invalid height: expected X, got Y"`), schaalniveau buiten [minimum, doel] of onjuist gevormd `coinbase_outputs`-item
- `RPC_VERIFY_REJECTED`: Blokhash komt niet overeen, generatiehandtekening komt niet overeen, base target komt niet overeen of bewijsvalidatie gefaald
- `RPC_INVALID_ADDRESS_OR_KEY`: Geen privésleutel voor effectieve ondertekenaar, of ongeldig adres in `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` buiten bereik in `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: De wallet met de sleutel van de effectieve ondertekenaar is vergrendeld (ontgrendel met `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Indieningswachtrij vol
- `RPC_INTERNAL_ERROR`: PoCX-scheduler kon niet worden geïnitialiseerd

**Bewijsvalidatiefoutcodes** (`error_code` in het bericht `PoCX validation failed: ...` van een `RPC_VERIFY_REJECTED`-fout; `-2`, `-107` en `-108` komen alleen voor bij blokvalidatie, nooit vanuit `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Voorbeeld**:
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

**Opmerkingen**:
- Indiening is asynchroon - RPC keert onmiddellijk terug, blok wordt later geforged
- Time Bending vertraagt goede oplossingen om netwerkbrede plotscanning mogelijk te maken
- Toewijzingssysteem: als plot is toegewezen, moet wallet forgingadressleutel hebben
- Compressiegrenzen worden dynamisch aangepast op basis van blokhoogte

**Implementatie**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Toewijzings-RPC's

### get_assignment

**Categorie**: mining

**Vereist wallet**: Nee

**Doel**: Vraag forging-toewijzingsstatus op voor een plotadres. Alleen-lezen, geen wallet vereist.

**Parameters**:
1. `plot_address` (string, vereist) - Plotadres (bech32 P2WPKH-formaat)
2. `height` (numeriek, optioneel) - Blokhoogte om op te vragen (standaard: huidige tip)

**Retourwaarden** (geen toewijzing):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Retourwaarden** (actieve toewijzing):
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

**Retourwaarden** (intrekkend):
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

**Retourwaarden** (wachtende operatie in de mempool, toegevoegd aan elk van bovenstaande):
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

`pending` verschijnt alleen wanneer geen `height` is opgegeven en de mempool een onbevestigde toewijzing of intrekking voor het plot bevat. `type` is `"assignment"` of `"revocation"`; `forging_address` is alleen aanwezig bij een toewijzing. Alle andere velden blijven de bevestigde weergave.

**Toewijzingsstatussen**:
- `UNASSIGNED`: Geen toewijzing bestaat
- `ASSIGNING`: Toewijzings-tx bevestigd, activeringsvertraging in uitvoering
- `ASSIGNED`: Toewijzing actief, forgingrechten gedelegeerd
- `REVOKING`: Intrekkings-tx bevestigd, nog actief tot vertraging verstrijkt
- `REVOKED`: Intrekking voltooid, forgingrechten terug naar ploteigenaar

**Foutcodes**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Ongeldig adres of niet P2WPKH (bech32)

**Voorbeeld**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementatie**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Categorie**: wallet

**Vereist wallet**: Ja (moet geladen en ontgrendeld zijn)

**Doel**: Creëer forging-toewijzingstransactie om forgingrechten te delegeren aan een ander adres (bijv. miningpool).

**Parameters**:
1. `plot_address` (string, vereist) - Ploteigenaaradres (moet privésleutel bezitten, P2WPKH bech32)
2. `forging_address` (string, vereist) - Adres om forgingrechten aan toe te wijzen (P2WPKH bech32)
3. `fee_rate` (numeriek, optioneel) - Kostentarief in BTCX/kvB (standaard: `0` → standaard minimumkostenschatting van de wallet; de standaard van 10× minRelayFee geldt alleen voor het Qt GUI-dialoogvenster, niet voor deze RPC)

**Retourwaarden**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Vereisten**:
- Wallet geladen en ontgrendeld
- Privésleutel voor plot_address in wallet
- Beide adressen moeten P2WPKH zijn (bech32-formaat: pocx1q... mainnet, tpocx1q... testnet)
- Plotadres moet bevestigde UTXO's hebben (bewijst eigenaarschap)
- Plot moet UNASSIGNED of REVOKED zijn (een plot in ASSIGNING, ASSIGNED of REVOKING wordt afgewezen; trek eerst in en wacht de intrekkingsvertraging af)

**Transactiestructuur**:
- Invoer: UTXO van plotadres (bewijst eigenaarschap)
- Uitvoer: OP_RETURN-script (46 bytes) = `OP_RETURN`-opcode + 1-byte push-lengte + 44-byte data-payload (`POCX`-markering 4 + plot_address 20 + forging_address 20)
- Uitvoer: Wisselgeld terug naar wallet

**Activering**:
- Toewijzing wordt ASSIGNING bij bevestiging
- Wordt ASSIGNED na `nForgingAssignmentDelay` blokken
- Vertraging voorkomt snelle hertoewijzing tijdens ketenvorken

**Foutcodes**:
- `RPC_WALLET_NOT_FOUND`: Geen wallet beschikbaar
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet versleuteld en vergrendeld
- `RPC_WALLET_ERROR`: Transactiecreatie gefaald (geen P2WPKH-adres, geen coins op plotadres, onvoldoende saldo, kostenschatting, ondertekening)
- `RPC_TRANSACTION_REJECTED`: Lokale mempool heeft de transactie afgewezen (bijv. `plot-not-available-for-assignment`, `assignment-conflict`); de wallet laat de transactie vallen (abandon), zodat de plot-coin weer besteedbaar is

Met `-walletbroadcast=0` wordt de transactie alleen in de wallet vastgelegd, niet ingediend, en vindt er geen mempool-controle plaats.

**Voorbeeld**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementatie**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Categorie**: wallet

**Vereist wallet**: Ja (moet geladen en ontgrendeld zijn)

**Doel**: Trek bestaande forging-toewijzing in, waardoor forgingrechten terugkeren naar ploteigenaar.

**Parameters**:
1. `plot_address` (string, vereist) - Plotadres (moet privésleutel bezitten, P2WPKH bech32)
2. `fee_rate` (numeriek, optioneel) - Kostentarief in BTCX/kvB (standaard: `0` → standaard minimumkostenschatting van de wallet; de standaard van 10× minRelayFee geldt alleen voor het Qt GUI-dialoogvenster, niet voor deze RPC)

**Retourwaarden**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Vereisten**:
- Wallet geladen en ontgrendeld
- Privésleutel voor plot_address in wallet
- Plotadres moet P2WPKH zijn (bech32-formaat)
- Plotadres moet bevestigde UTXO's hebben

**Transactiestructuur**:
- Invoer: UTXO van plotadres (bewijst eigenaarschap)
- Uitvoer: OP_RETURN-script (26 bytes) = `OP_RETURN`-opcode + 1-byte push-lengte + 24-byte data-payload (`XCOP`-markering 4 + plot_address 20)
- Uitvoer: Wisselgeld terug naar wallet

**Effect**:
- Status gaat over naar REVOKING zodra de intrekking is bevestigd (tot dan meldt `get_assignment` deze als `pending`)
- Forgingadres kan nog steeds forgen tijdens vertragingsperiode
- Wordt REVOKED na `nForgingRevocationDelay` blokken
- Ploteigenaar kan forgen na effectieve intrekking
- Kan nieuwe toewijzing maken na voltooide intrekking

**Foutcodes**:
- `RPC_WALLET_NOT_FOUND`: Geen wallet beschikbaar
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet versleuteld en vergrendeld
- `RPC_WALLET_ERROR`: Transactiecreatie gefaald (geen P2WPKH-adres, geen coins op plotadres, onvoldoende saldo, kostenschatting, ondertekening)
- `RPC_TRANSACTION_REJECTED`: Lokale mempool heeft de transactie afgewezen (bijv. `cannot-revoke-inactive`, `revocation-conflict`); de wallet laat de transactie vallen (abandon), zodat de plot-coin weer besteedbaar is

Met `-walletbroadcast=0` wordt de transactie alleen in de wallet vastgelegd, niet ingediend, en vindt er geen mempool-controle plaats.

**Voorbeeld**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Opmerkingen**:
- Alleen een plot in ASSIGNED-status kan worden ingetrokken; in elke andere status mislukt de aanroep met `RPC_TRANSACTION_REJECTED` en laat de wallet de transactie vallen
- Kan intrekking niet annuleren eenmaal ingediend

**Implementatie**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Aangepaste blockchain-RPC's

### getdifficulty

**PoCX-wijzigingen**:
- **Berekening**: `reference_base_target / current_base_target`
- **Referentie**: 1 TiB netwerkcapaciteit (base_target = 36650387592)
- **Interpretatie**: Geschatte netwerkopslagcapaciteit in TiB
  - Voorbeeld: `1.0` = ~1 TiB
  - Voorbeeld: `1024.0` = ~1 PiB
- **Verschil met PoW**: Vertegenwoordigt capaciteit, geen hashkracht

**Voorbeeld**:
```bash
bitcoin-cli getdifficulty
# Retourneert: 2048.5 (netwerk ~2 PiB)
```

**Implementatie**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX toegevoegde velden**:
- `time_since_last_block` (numeriek) - Seconden sinds vorig blok (toegevoegd naast mediantime)
- `poc_time` (numeriek) - Time-bended forgetijd in seconden
- `base_target` (numeriek) - PoCX-moeilijkheid base target
- `generation_signature` (string hex) - Generatiehandtekening
- `pocx_proof` (object):
  - `account_id` (string) - Plotaccount als bech32-adres
  - `seed` (string hex) - Plotseed (32 bytes)
  - `nonce` (numeriek) - Mining-nonce
  - `compression` (numeriek) - Gebruikt schaalniveau
  - `quality` (numeriek) - Geclaimde kwaliteitswaarde
- `pubkey` (string hex) - Publieke sleutel van blokondertekenaar (33 bytes)
- `signer_address` (string, optioneel) - Adres van blokondertekenaar (alleen aanwezig als pubkey geldig is)
- `signature` (string hex) - Blokhandtekening (65 bytes)

**PoCX verwijderde velden**:
- `nonce`, `bits`, `target` - Verwijderd (PoW-specifiek; `mediantime` blijft behouden)

**Voorbeeld**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementatie**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX-wijzigingen**: Zelfde als getblockheader, plus volledige transactiegegevens

**Voorbeeld**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # uitgebreid met tx-details
```

**Implementatie**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX toegevoegde velden**:
- `base_target` (numeriek) - Huidige base target
- `generation_signature` (string hex) - Huidige generatiehandtekening

**PoCX gewijzigde velden**:
- `difficulty` - Gebruikt PoCX-berekening (capaciteitsgebaseerd)

**PoCX verwijderde velden**:
- `bits`, `target` - Verwijderd (PoW-specifiek; `mediantime` blijft behouden)

**Voorbeeld**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementatie**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX toegevoegde velden** (per chainstate):
- `base_target` (numeriek) - PoCX-moeilijkheid base target
- `generation_signature` (string hex) - PoCX-generatiehandtekening

**PoCX verwijderde velden**:
- `bits`, `target` - Verwijderd (PoW-specifiek)

**Implementatie**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX toegevoegde velden**:
- `pocx_type` (string, optioneel) - `assignment` of `revocation` als de transactie een PoCX OP_RETURN-markering draagt; anders afwezig

**Implementatie**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX toegevoegde velden**:
- `generation_signature` (string hex) - Voor pool-mining
- `base_target` (numeriek) - Voor pool-mining

**PoCX verwijderde velden**:
- `target` - Verwijderd (vervangen door `base_target`)
- `noncerange` - Verwijderd (PoW-specifiek)
- `bits` - Verwijderd (PoW-specifiek)

**Opmerkingen**:
- Bevat nog steeds volledige transactiegegevens voor blokconstructie
- Gebruikt door poolservers voor gecoördineerd minen

**Voorbeeld**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementatie**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX-wijzigingen**:
- Als het ingediende blok geen handtekening bevat, ondertekent de node het ter plekke met de wallet-sleutel van de effectieve ondertekenaar (de wallet met die sleutel moet geladen en ontgrendeld zijn)
- Een blok dat al ondertekend is, wordt ongewijzigd verwerkt
- `RPC_INVALID_ADDRESS_OR_KEY` wordt gegooid als het blok niet kan worden ondertekend

**Implementatie**: `src/rpc/mining.cpp`

---

## Uitgeschakelde en beperkte RPC's

De volgende PoW-specifieke RPC's zijn uitgeschakeld of beperkt in PoCX-modus:

### getnetworkhashps
- **Reden**: Hashrate niet van toepassing op Proof of Capacity
- **Alternatief**: Gebruik `getdifficulty` voor netwerkcapaciteitsschatting

### getmininginfo
- **Reden**: Retourneert PoW-specifieke informatie
- **Alternatief**: Gebruik `get_mining_info` (PoCX-specifiek)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Status**: Beschikbaar als verborgen opdrachten (`generatetoaddress`, `generatetodescriptor`, `generateblock` functioneel in regtest voor testen; `generate` is een stub die altijd `RPC_METHOD_NOT_FOUND` retourneert, zoals in Bitcoin Core)
- **Opmerking**: Op regtest forgen deze opdrachten blokken met een deterministisch synthetisch bewijs dat is ondertekend door het ingebouwde regtest-account; er zijn geen plotbestanden en geen wallet bij betrokken. Als mocktime is ingesteld (`-mocktime` / `setmocktime`) wordt de klok vooruitgezet naar de forgetijd; anders mislukt de aanroep met "block not yet forgeable" totdat de deadline is verstreken. Zie [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Productie**: Gebruik externe plotter + miner + `submit_nonce`

**Implementatie**: `src/rpc/mining.cpp`

---

## Integratievoorbeelden

### Externe miner-integratie

**Basis mininglus**:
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

# Mininglus
while True:
    # 1. Haal miningparameters op
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Scan plotbestanden (externe implementatie)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Dien beste oplossing in (rpc_call gooit RuntimeError bij afwijzing)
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

    # 4. Wacht op volgend blok
    time.sleep(10)  # Pollinterval
```

---

### Pool-integratiepatroon

**Pool-serverworkflow**:
1. Miners creëren forging-toewijzingen naar pooladres
2. Pool draait wallet met forgingadressleutels
3. Pool roept `get_mining_info` aan en distribueert naar miners
4. Miners dienen oplossingen in via pool (niet direct naar keten)
5. Pool valideert en roept `submit_nonce` aan met poolsleutels
6. Pool distribueert beloningen volgens poolbeleid

**Toewijzingsbeheer**:
```bash
# Miner creëert toewijzing (vanuit de wallet van de miner)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Wacht op activering (30 blokken mainnet)

# Pool controleert toewijzingsstatus
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool kan nu nonces indienen voor dit plot
# (pool-wallet moet pocx1qpool... privésleutel hebben)
```

---

### Blokverkenner-queries

**PoCX-blokgegevens opvragen**:
```bash
# Haal laatste blok op
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Haal blokdetails op met PoCX-bewijs
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Extraheer PoCX-specifieke velden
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

**Toewijzingstransacties detecteren**:
```bash
# Scan transactie op OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Controleer op toewijzingsmarkering (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Foutafhandeling

### Veelvoorkomende foutpatronen

**Hoogte komt niet overeen** (gegooid `RPC_INVALID_PARAMETER`, code -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Oplossing**: Haal mining-info opnieuw op, keten is verder gegaan

**Generatiehandtekening komt niet overeen** (gegooid `RPC_VERIFY_REJECTED`, code -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Oplossing**: Haal mining-info opnieuw op, nieuw blok is gearriveerd

**Geen privésleutel**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Oplossing**: Importeer sleutel voor plot- of forgingadres

**Toewijzingsactivering wachtend**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Oplossing**: Wacht tot activeringsvertraging verstrijkt

---

## Codereferenties

- **Mining-RPC's**: `src/pocx/rpc/mining.cpp`
- **Toewijzings-RPC's**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blockchain-RPC's**: `src/rpc/blockchain.cpp`
- **Bewijsvalidatie**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Toewijzingsstatus**: `src/pocx/assignments/assignment_state.cpp`
- **Transactiecreatie**: `src/pocx/assignments/transactions.cpp`

---

## Kruisverwijzingen

Gerelateerde hoofdstukken:
- [Hoofdstuk 3: Consensus en mining](3-consensus-and-mining.md) - Miningprocesdetails
- [Hoofdstuk 4: Forging-toewijzingen](4-forging-assignments.md) - Toewijzingssysteemarchitectuur
- [Hoofdstuk 6: Netwerkparameters](6-network-parameters.md) - Toewijzingsvertragingswaarden
- [Hoofdstuk 8: Wallet-handleiding](8-wallet-guide.md) - GUI voor toewijzingsbeheer

---

[← Vorige: Netwerkparameters](6-network-parameters.md) | [📘 Inhoudsopgave](index.md) | [Volgende: Wallet-handleiding →](8-wallet-guide.md)
