[← Forrige: Nettverksparametere](6-network-parameters.md) | [Innholdsfortegnelse](index.md) | [Neste: Lommebokveiledning →](8-wallet-guide.md)

---

# Kapittel 7: RPC-grensesnittreferanse

Fullstendig referanse for Bitcoin-PoCX RPC-kommandoer, inkludert mining-RPC-er, tildelingsadministrasjon og modifiserte blockchain-RPC-er.

---

## Innholdsfortegnelse

1. [Konfigurasjon](#konfigurasjon)
2. [PoCX mining-RPC-er](#pocx-mining-rpc-er)
3. [Tildelings-RPC-er](#tildelings-rpc-er)
4. [Modifiserte blockchain-RPC-er](#modifiserte-blockchain-rpc-er)
5. [Deaktiverte og begrensede RPC-er](#deaktiverte-og-begrensede-rpc-er)
6. [Integrasjonseksempler](#integrasjonseksempler)
7. [Feilhåndtering](#feilhåndtering)

---

## Konfigurasjon

### Mining-RPC-er

`get_mining_info` er alltid tilgjengelig når det er kompilert med `ENABLE_POCX=ON`; `submit_nonce` krever i tillegg et bygg med lommebokstøtte (`ENABLE_WALLET`). Standard RPC-autentisering kreves. `submit_nonce` begrenses kun av innsendingskøen (1000 oppføringer); når køen er full, feiler kallet, og mineren bør prøve igjen.

**Implementasjon**: `src/pocx/rpc/mining.cpp`

---

## PoCX mining-RPC-er

### get_mining_info

**Kategori**: mining

**Krever lommebok**: Nei

**Formål**: Returnerer gjeldende miningparametere som trengs for at eksterne minere skal skanne plotfiler og beregne deadlines.

**Parametere**: Ingen

**Returverdier**:
```jsonc
{
  "blocks": 12344,                           // numerisk, gjeldende blokkhøyde
  "currentblockweight": 4000,                // numerisk, valgfritt (sist sammensatte blokk)
  "currentblocktx": 0,                       // numerisk, valgfritt (sist sammensatte blokk)
  "pooledtx": 3,                             // numerisk, mempool-transaksjoner
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // nettverksnavn
  "signet_challenge": "5121...",             // hex, kun signet
  "generation_signature": "abc123...",       // hex, 64 tegn
  "base_target": 36650387592,                // numerisk
  "height": 12345,                           // numerisk, neste blokkhøyde
  "block_hash": "def456...",                 // hex, gjeldende kjedetipp
  "target_quality": 18446744073709551615,    // uint64_max (alle løsninger akseptert)
  "minimum_compression_level": 1,            // numerisk
  "target_compression_level": 2,             // numerisk
  "warnings": []                             // liste med strenger (nettverks- og blockchain-advarsler)
}
```

**Feltbeskrivelser**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Generelle nodefelt, som i Bitcoin Cores `getmininginfo`
- `generation_signature`: Deterministisk mining-entropi for denne blokkhøyden
- `base_target`: Gjeldende vanskelighetsgrad (høyere = enklere)
- `height`: Blokkhøyde minere bør sikte mot
- `block_hash`: Hash for gjeldende kjedetipp (forelderen til blokken som mines). Må sendes uendret tilbake til `submit_nonce`; ved mismatch avvises innsendingen som foreldet
- `target_quality`: Kvalitetsterskel (for øyeblikket uint64_max, ingen filtrering)
- `minimum_compression_level`: Minste aksepterte skaleringsnivå
- `target_compression_level`: Anbefalt skaleringsnivå

**Feilkoder**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Noden importerer eller reindekserer blokker (utløses ikke under normal nettverkssynkronisering)

**Eksempel**:
```bash
bitcoin-cli get_mining_info
```

**Implementasjon**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategori**: mining

**Krever lommebok**: Ja (for private nøkler)

**Formål**: Send inn en PoCX mining-løsning. Validerer bevis, køer for time-bended forging og oppretter automatisk blokk ved planlagt tidspunkt.

**Parametere**:
1. `block_hash` (streng hex, påkrevd) - Hash for gjeldende kjedetipp (`block_hash` fra `get_mining_info`)
2. `height` (numerisk, påkrevd) - Høyden til blokken som mines (`height` fra `get_mining_info`)
3. `generation_signature` (streng hex, påkrevd) - Generasjonssignatur (64 tegn)
4. `base_target` (numerisk, påkrevd) - Base target for denne blokken
5. `account_id` (streng hex, påkrevd) - Konto-ID (nøyaktig 40 hex-tegn = 20 bytes; en adresse godtas ikke)
6. `seed` (streng hex, påkrevd) - Plot-seed (64 hex-tegn = 32 bytes)
7. `nonce` (numerisk, påkrevd) - Mining-nonce
8. `compression` (numerisk, påkrevd) - Plottets skaleringsnivå; må ligge innenfor `minimum_compression_level`..`target_compression_level` fra `get_mining_info` (for øyeblikket 1-2)
9. `raw_quality` (numerisk, påkrevd) - Kvalitet beregnet av mineren (veiledende; noden beregner den på nytt)
10. `coinbase_outputs` (liste, valgfritt) - Fordeling av pool-utbetaling `[{"address": "...", "amount_sat": n}, ...]`; resten (ufordelt belønning pluss alle gebyrer) går til den effektive signereren. Utelatt = én utdata til den effektive signereren

**Returverdier** (suksess):
```jsonc
{
  "raw_quality": 120,       // rå kvalitet fra bevisvalidering
  "poc_time": 45            // time-bended forgetid i sekunder
}
```

Det finnes ikke noe `accepted`-felt. Ved avvisning returnerer RPC-en **ikke** et JSON-objekt — den kaster en `JSONRPCError` (se Feilkoder nedenfor).

**Valideringstrinn**:
1. **Formatvalidering** (rask-feil):
   - Konto-ID: nøyaktig 40 hex-tegn
   - Seed: nøyaktig 64 hex-tegn
2. **Kontekstvalidering**:
   - Blokkhash må samsvare med gjeldende tipp
   - Høyde må samsvare med gjeldende tipp + 1
   - Generasjonssignatur må samsvare med gjeldende
   - Base target må samsvare med gjeldende
3. **Lommebokverifisering**:
   - Bestem effektiv signerer (sjekk for aktive tildelinger)
   - Verifiser at lommebok har privat nøkkel for effektiv signerer
4. **Bevisvalidering** (dyrt):
   - Valider PoCX-bevis med komprimeringsbegrensninger
   - Beregn rå kvalitet
5. **Planleggerinnsending**:
   - Kø nonce for time-bended forging
   - Blokk vil opprettes automatisk ved forge_time

**Feilkoder** (kastet som `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Ugyldig format (account_id, seed), høydemismatch (`"Invalid height: expected X, got Y"`), skaleringsnivå utenfor [minimum, mål] eller feilformet `coinbase_outputs`-oppføring
- `RPC_VERIFY_REJECTED`: Blokkhash-mismatch, generasjonssignaturmismatch, base target-mismatch eller bevisvalidering feilet
- `RPC_INVALID_ADDRESS_OR_KEY`: Ingen privat nøkkel for effektiv signerer, eller ugyldig adresse i `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` utenfor gyldig område i `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Lommeboken som holder den effektive signererens nøkkel er låst (lås opp med `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Innsendingskø full
- `RPC_INTERNAL_ERROR`: Kunne ikke initialisere PoCX-planlegger

**Feilkoder for bevisvalidering** (`error_code` i meldingen `PoCX validation failed: ...` i en `RPC_VERIFY_REJECTED`-feil; `-2`, `-107` og `-108` forekommer kun i blokkvalidering, aldri fra `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Eksempel**:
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

**Merknader**:
- Innsending er asynkron - RPC returnerer umiddelbart, blokk forges senere
- Time Bending forsinker gode løsninger for å tillate nettverksomfattende plotskanning
- Tildelingssystem: hvis plot er tildelt, må lommebok ha forging-adressenøkkel
- Komprimeringsbegrensninger justeres dynamisk basert på blokkhøyde

**Implementasjon**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Tildelings-RPC-er

### get_assignment

**Kategori**: mining

**Krever lommebok**: Nei

**Formål**: Spør forging-tildelingsstatus for en plotadresse. Skrivebeskyttet, ingen lommebok påkrevd.

**Parametere**:
1. `plot_address` (streng, påkrevd) - Plotadresse (bech32 P2WPKH-format)
2. `height` (numerisk, valgfritt) - Blokkhøyde å spørre (standard: gjeldende tipp)

**Returverdier** (ingen tildeling):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Returverdier** (aktiv tildeling):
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

**Returverdier** (opphever):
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

**Returverdier** (ventende operasjon i mempool, legges til hvilken som helst av de ovenstående):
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

`pending` vises kun når ingen `height` er oppgitt og mempool inneholder en ubekreftet tildeling eller oppheving for plottet. `type` er `"assignment"` eller `"revocation"`; `forging_address` er kun til stede for en tildeling. Alle andre felt forblir den bekreftede visningen.

**Tildelingstilstander**:
- `UNASSIGNED`: Ingen tildeling eksisterer
- `ASSIGNING`: Tildelingstx bekreftet, aktiveringsforsinkelse pågår
- `ASSIGNED`: Tildeling aktiv, forging-rettigheter delegert
- `REVOKING`: Opphevingstx bekreftet, fortsatt aktiv til forsinkelse utløper
- `REVOKED`: Oppheving fullført, forging-rettigheter returnert til ploteier

**Feilkoder**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Ugyldig adresse eller ikke P2WPKH (bech32)

**Eksempel**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementasjon**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategori**: wallet

**Krever lommebok**: Ja (må være lastet og ulåst)

**Formål**: Opprett forging-tildelingstransaksjon for å delegere forging-rettigheter til en annen adresse (f.eks. mining-pool).

**Parametere**:
1. `plot_address` (streng, påkrevd) - Ploteieradresse (må eie privat nøkkel, P2WPKH bech32)
2. `forging_address` (streng, påkrevd) - Adresse å tildele forging-rettigheter til (P2WPKH bech32)
3. `fee_rate` (numerisk, valgfritt) - Gebyrrate i BTCX/kvB (standard: `0` → lommebokens standard minimumsgebyrestimat; standarden på 10× minRelayFee gjelder kun Qt GUI-dialogen, ikke denne RPC-en)

**Returverdier**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Krav**:
- Lommebok lastet og ulåst
- Privat nøkkel for plot_address i lommebok
- Begge adresser må være P2WPKH (bech32-format: pocx1q... mainnet, tpocx1q... testnett)
- Plotadresse må ha bekreftede UTXO-er (beviser eierskap)
- Plot må være UNASSIGNED eller REVOKED (et plot som er ASSIGNING, ASSIGNED eller REVOKING, avvises; opphev først og vent ut opphevingsforsinkelsen)

**Transaksjonsstruktur**:
- Input: UTXO fra plotadresse (beviser eierskap)
- Output: OP_RETURN-skript (46 bytes) = `OP_RETURN`-opkode + 1-byte push-lengde + 44-byte datanyttelast (`POCX`-markør 4 + plot_address 20 + forging_address 20)
- Output: Vekslepenger returnert til lommebok

**Aktivering**:
- Tildeling blir ASSIGNING ved bekreftelse
- Blir ASSIGNED etter `nForgingAssignmentDelay` blokker
- Forsinkelse forhindrer rask omtildeling under kjedegafler

**Feilkoder**:
- `RPC_WALLET_NOT_FOUND`: Ingen lommebok tilgjengelig
- `RPC_WALLET_UNLOCK_NEEDED`: Lommebok kryptert og låst
- `RPC_WALLET_ERROR`: Transaksjonsoppretting feilet (ikke-P2WPKH-adresse, ingen coins på plotadressen, utilstrekkelige midler, gebyrestimering, signering)
- `RPC_TRANSACTION_REJECTED`: Lokal mempool avviste transaksjonen (f.eks. `plot-not-available-for-assignment`, `assignment-conflict`); lommeboken forlater den, slik at plot-coinen kan brukes igjen

Med `-walletbroadcast=0` blir transaksjonen kun registrert i lommeboken, ikke sendt inn, og ingen mempool-sjekk utføres.

**Eksempel**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementasjon**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategori**: wallet

**Krever lommebok**: Ja (må være lastet og ulåst)

**Formål**: Opphev eksisterende forging-tildeling og returner forging-rettigheter til ploteier.

**Parametere**:
1. `plot_address` (streng, påkrevd) - Plotadresse (må eie privat nøkkel, P2WPKH bech32)
2. `fee_rate` (numerisk, valgfritt) - Gebyrrate i BTCX/kvB (standard: `0` → lommebokens standard minimumsgebyrestimat; standarden på 10× minRelayFee gjelder kun Qt GUI-dialogen, ikke denne RPC-en)

**Returverdier**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Krav**:
- Lommebok lastet og ulåst
- Privat nøkkel for plot_address i lommebok
- Plotadresse må være P2WPKH (bech32-format)
- Plotadresse må ha bekreftede UTXO-er

**Transaksjonsstruktur**:
- Input: UTXO fra plotadresse (beviser eierskap)
- Output: OP_RETURN-skript (26 bytes) = `OP_RETURN`-opkode + 1-byte push-lengde + 24-byte datanyttelast (`XCOP`-markør 4 + plot_address 20)
- Output: Vekslepenger returnert til lommebok

**Effekt**:
- Tilstand går til REVOKING når opphevingen er bekreftet (inntil da rapporterer `get_assignment` den som `pending`)
- Forging-adresse kan fortsatt forge under forsinkelsesperiode
- Blir REVOKED etter `nForgingRevocationDelay` blokker
- Ploteier kan forge etter at oppheving er effektiv
- Kan opprette ny tildeling etter at oppheving er fullført

**Feilkoder**:
- `RPC_WALLET_NOT_FOUND`: Ingen lommebok tilgjengelig
- `RPC_WALLET_UNLOCK_NEEDED`: Lommebok kryptert og låst
- `RPC_WALLET_ERROR`: Transaksjonsoppretting feilet (ikke-P2WPKH-adresse, ingen coins på plotadressen, utilstrekkelige midler, gebyrestimering, signering)
- `RPC_TRANSACTION_REJECTED`: Lokal mempool avviste transaksjonen (f.eks. `cannot-revoke-inactive`, `revocation-conflict`); lommeboken forlater den, slik at plot-coinen kan brukes igjen

Med `-walletbroadcast=0` blir transaksjonen kun registrert i lommeboken, ikke sendt inn, og ingen mempool-sjekk utføres.

**Eksempel**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Merknader**:
- Kun et plot i ASSIGNED-tilstand kan oppheves; i enhver annen tilstand feiler kallet med `RPC_TRANSACTION_REJECTED`, og transaksjonen forlates
- Kan ikke kansellere oppheving når den er sendt

**Implementasjon**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Modifiserte blockchain-RPC-er

### getdifficulty

**PoCX-modifikasjoner**:
- **Beregning**: `reference_base_target / current_base_target`
- **Referanse**: 1 TiB nettverkskapasitet (base_target = 36650387592)
- **Tolkning**: Estimert nettverkslagringskapasitet i TiB
  - Eksempel: `1.0` = ~1 TiB
  - Eksempel: `1024.0` = ~1 PiB
- **Forskjell fra PoW**: Representerer kapasitet, ikke hashkraft

**Eksempel**:
```bash
bitcoin-cli getdifficulty
# Returnerer: 2048.5 (nettverk ~2 PiB)
```

**Implementasjon**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX-tilføyde felt**:
- `time_since_last_block` (numerisk) - Sekunder siden forrige blokk (lagt til ved siden av mediantime)
- `poc_time` (numerisk) - Time-bended forgetid i sekunder
- `base_target` (numerisk) - base target for PoCX-vanskelighetsgrad
- `generation_signature` (streng hex) - Generasjonssignatur
- `pocx_proof` (objekt):
  - `account_id` (streng) - Plotkonto som bech32-adresse
  - `seed` (streng hex) - Plot-seed (32 bytes)
  - `nonce` (numerisk) - Mining-nonce
  - `compression` (numerisk) - Skaleringsnivå brukt
  - `quality` (numerisk) - Påstått kvalitetsverdi
- `pubkey` (streng hex) - Blokksignereres offentlige nøkkel (33 bytes)
- `signer_address` (streng, valgfritt) - Blokksignereres adresse (kun til stede hvis pubkey er gyldig)
- `signature` (streng hex) - Blokksignatur (65 bytes)

**PoCX-fjernede felt**:
- `nonce`, `bits`, `target` - Fjernet (PoW-spesifikke; `mediantime` beholdes)

**Eksempel**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementasjon**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX-modifikasjoner**: Samme som getblockheader, pluss fulle transaksjonsdata

**Eksempel**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose med tx-detaljer
```

**Implementasjon**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX-tilføyde felt**:
- `base_target` (numerisk) - Gjeldende base target
- `generation_signature` (streng hex) - Gjeldende generasjonssignatur

**PoCX-modifiserte felt**:
- `difficulty` - Bruker PoCX-beregning (kapasitetsbasert)

**PoCX-fjernede felt**:
- `bits`, `target` - Fjernet (PoW-spesifikke; `mediantime` beholdes)

**Eksempel**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementasjon**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX-tilføyde felt** (per chainstate):
- `base_target` (numerisk) - base target for PoCX-vanskelighetsgrad
- `generation_signature` (streng hex) - PoCX-generasjonssignatur

**PoCX-fjernede felt**:
- `bits`, `target` - Fjernet (PoW-spesifikke)

**Implementasjon**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX-tilføyde felt**:
- `pocx_type` (streng, valgfritt) - `assignment` eller `revocation` hvis transaksjonen bærer en PoCX OP_RETURN-markør; ellers fraværende

**Implementasjon**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX-tilføyde felt**:
- `generation_signature` (streng hex) - For pool-mining
- `base_target` (numerisk) - For pool-mining

**PoCX-fjernede felt**:
- `target` - Fjernet (erstattet av `base_target`)
- `noncerange` - Fjernet (PoW-spesifikk)
- `bits` - Fjernet (PoW-spesifikk)

**Merknader**:
- Inkluderer fortsatt fulle transaksjonsdata for blokkonstruksjon
- Brukes av pool-servere for koordinert mining

**Eksempel**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementasjon**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX-modifikasjoner**:
- Hvis den innsendte blokken ikke har noen signatur, signerer noden den på stedet med lommeboknøkkelen til den effektive signereren (lommeboken som holder nøkkelen, må være lastet og ulåst)
- En blokk som allerede er signert, behandles som den er
- `RPC_INVALID_ADDRESS_OR_KEY` kastes hvis blokken ikke kan signeres

**Implementasjon**: `src/rpc/mining.cpp`

---

## Deaktiverte og begrensede RPC-er

Følgende PoW-spesifikke RPC-er er deaktivert eller begrenset i PoCX-modus:

### getnetworkhashps
- **Årsak**: Hashrate ikke anvendelig for Proof of Capacity
- **Alternativ**: Bruk `getdifficulty` for nettverkskapasitetsestimat

### getmininginfo
- **Årsak**: Returnerer PoW-spesifikk informasjon
- **Alternativ**: Bruk `get_mining_info` (PoCX-spesifikk)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Status**: Tilgjengelige som skjulte kommandoer (`generatetoaddress`, `generatetodescriptor`, `generateblock` fungerer i regtest for testing; `generate` er en stub som alltid returnerer `RPC_METHOD_NOT_FOUND`, som i Bitcoin Core)
- **Merk**: På regtest forger disse kommandoene blokker med et deterministisk syntetisk bevis signert av den innebygde regtest-kontoen; verken plotfiler eller lommebok er involvert. Med mocktime satt (`-mocktime` / `setmocktime`) stilles klokken frem til forgetiden; ellers feiler kallet med "block not yet forgeable" til deadlinen er utløpt. Se [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Produksjon**: Bruk ekstern plotter + miner + `submit_nonce`

**Implementasjon**: `src/rpc/mining.cpp`

---

## Integrasjonseksempler

### Ekstern miner-integrasjon

**Grunnleggende miningløkke**:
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

# Miningløkke
while True:
    # 1. Hent miningparametere
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Skann plotfiler (ekstern implementasjon)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Send inn beste løsning (rpc_call kaster RuntimeError ved avvisning)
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

    # 4. Vent på neste blokk
    time.sleep(10)  # Pollingintervall
```

---

### Pool-integrasjonsmønster

**Pool-server arbeidsflyt**:
1. Minere oppretter forging-tildelinger til pool-adresse
2. Pool kjører lommebok med forging-adresse-nøkler
3. Pool kaller `get_mining_info` og distribuerer til minere
4. Minere sender inn løsninger via pool (ikke direkte til kjede)
5. Pool validerer og kaller `submit_nonce` med pools nøkler
6. Pool distribuerer belønninger i henhold til pool-policy

**Tildelingsadministrasjon**:
```bash
# Miner oppretter tildeling (fra miners lommebok)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Vent på aktivering (30 blokker mainnet)

# Pool sjekker tildelingsstatus
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool kan nå sende inn nonces for dette plottet
# (pool-lommebok må ha pocx1qpool... privat nøkkel)
```

---

### Blokkutforsker-spørringer

**Spørre PoCX-blokkdata**:
```bash
# Hent siste blokk
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Hent blokkdetaljer med PoCX-bevis
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Trekk ut PoCX-spesifikke felt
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

**Oppdage tildelingstransaksjoner**:
```bash
# Skann transaksjon for OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Sjekk for tildelingsmarkør (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Feilhåndtering

### Vanlige feilmønstre

**Høydemismatch** (kastet `RPC_INVALID_PARAMETER`, kode -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Løsning**: Hent mininginfo på nytt, kjeden har gått fremover

**Generasjonssignaturmismatch** (kastet `RPC_VERIFY_REJECTED`, kode -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Løsning**: Hent mininginfo på nytt, ny blokk har ankommet

**Ingen privat nøkkel**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Løsning**: Importer nøkkel for plot- eller forging-adresse

**Tildelingsaktivering ventende**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Løsning**: Vent til aktiveringsforsinkelse har utløpt

---

## Kodereferanser

- **Mining-RPC-er**: `src/pocx/rpc/mining.cpp`
- **Tildelings-RPC-er**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blockchain-RPC-er**: `src/rpc/blockchain.cpp`
- **Bevisvalidering**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Tildelingstilstand**: `src/pocx/assignments/assignment_state.cpp`
- **Transaksjonsoppretting**: `src/pocx/assignments/transactions.cpp`

---

## Kryssreferanser

Relaterte kapitler:
- [Kapittel 3: Konsensus og mining](3-consensus-and-mining.md) - Miningprosessdetaljer
- [Kapittel 4: Forging-tildelinger](4-forging-assignments.md) - Tildelingssystemarkitektur
- [Kapittel 6: Nettverksparametere](6-network-parameters.md) - Tildelingsforsinkelseverdier
- [Kapittel 8: Lommebokveiledning](8-wallet-guide.md) - GUI for tildelingsadministrasjon

---

[← Forrige: Nettverksparametere](6-network-parameters.md) | [Innholdsfortegnelse](index.md) | [Neste: Lommebokveiledning →](8-wallet-guide.md)
