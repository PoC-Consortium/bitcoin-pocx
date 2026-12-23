[← Précédent : Paramètres réseau](6-network-parameters.md) | [📘 Table des matières](index.md) | [Suivant : Guide du portefeuille →](8-wallet-guide.md)

---

# Chapitre 7 : Référence de l'interface RPC

Référence complète des commandes RPC Bitcoin-PoCX, incluant les RPCs de minage, la gestion des assignations et les RPCs blockchain modifiés.

---

## Table des matières

1. [Configuration](#configuration)
2. [RPCs de minage PoCX](#rpcs-de-minage-pocx)
3. [RPCs d'assignation](#rpcs-dassignation)
4. [RPCs blockchain modifiés](#rpcs-blockchain-modifiés)
5. [RPCs désactivés et restreints](#rpcs-désactivés-et-restreints)
6. [Exemples d'intégration](#exemples-dintégration)
7. [Gestion des erreurs](#gestion-des-erreurs)

---

## Configuration

### RPCs de minage

`get_mining_info` est toujours disponible lorsque la compilation est faite avec `ENABLE_POCX=ON` ; `submit_nonce` nécessite en plus une compilation avec support du portefeuille (`ENABLE_WALLET`). L'authentification RPC standard est requise. `submit_nonce` n'est limité que par la file de soumission (1000 entrées) ; lorsque la file est pleine, l'appel échoue et le mineur doit réessayer.

**Implémentation** : `src/pocx/rpc/mining.cpp`

---

## RPCs de minage PoCX

### get_mining_info

**Catégorie** : mining

**Requiert un portefeuille** : Non

**Objectif** : Retourne les paramètres de minage actuels nécessaires aux mineurs externes pour scanner les fichiers plot et calculer les deadlines.

**Paramètres** : Aucun

**Valeurs de retour** :
```jsonc
{
  "blocks": 12344,                           // numérique, hauteur de bloc actuelle
  "currentblockweight": 4000,                // numérique, optionnel (dernier bloc assemblé)
  "currentblocktx": 0,                       // numérique, optionnel (dernier bloc assemblé)
  "pooledtx": 3,                             // numérique, transactions du mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // nom du réseau
  "signet_challenge": "5121...",             // hex, signet uniquement
  "generation_signature": "abc123...",       // hex, 64 caractères
  "base_target": 36650387592,                // numérique
  "height": 12345,                           // numérique, hauteur du prochain bloc
  "block_hash": "def456...",                 // hex, pointe de chaîne actuelle
  "target_quality": 18446744073709551615,    // uint64_max (toutes solutions acceptées)
  "minimum_compression_level": 1,            // numérique
  "target_compression_level": 2,             // numérique
  "warnings": []                             // tableau de chaînes (avertissements réseau et blockchain)
}
```

**Description des champs** :
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings` : Champs généraux du nœud, comme dans `getmininginfo` de Bitcoin Core
- `generation_signature` : Entropie de minage déterministe pour cette hauteur de bloc
- `base_target` : Difficulté actuelle (plus élevé = plus facile)
- `height` : Hauteur de bloc que les mineurs doivent cibler
- `block_hash` : Hachage de la pointe de chaîne actuelle (le parent du bloc en cours de minage). Doit être renvoyé tel quel à `submit_nonce` ; une différence est rejetée comme obsolète
- `target_quality` : Seuil de qualité (actuellement uint64_max, pas de filtrage)
- `minimum_compression_level` : Niveau de mise à l'échelle minimum accepté
- `target_compression_level` : Niveau de mise à l'échelle recommandé

**Codes d'erreur** :
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD` : Le nœud importe ou réindexe des blocs (non levé pendant la synchronisation réseau normale)

**Exemple** :
```bash
bitcoin-cli get_mining_info
```

**Implémentation** : `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Catégorie** : mining

**Requiert un portefeuille** : Oui (pour les clés privées)

**Objectif** : Soumettre une solution de minage PoCX. Valide la preuve, met en file d'attente pour la forge time-bendée et crée automatiquement le bloc à l'heure planifiée.

**Paramètres** :
1. `block_hash` (chaîne hex, requis) - Hachage de la pointe de chaîne actuelle (`block_hash` de `get_mining_info`)
2. `height` (numérique, requis) - Hauteur du bloc en cours de minage (`height` de `get_mining_info`)
3. `generation_signature` (chaîne hex, requis) - Signature de génération (64 caractères)
4. `base_target` (numérique, requis) - Cible de base pour ce bloc
5. `account_id` (chaîne hex, requis) - ID de compte (exactement 40 caractères hex = 20 octets ; une adresse n'est pas acceptée)
6. `seed` (chaîne hex, requis) - Seed du plot (64 caractères hex = 32 octets)
7. `nonce` (numérique, requis) - Nonce de minage
8. `compression` (numérique, requis) - Niveau de mise à l'échelle du plot ; doit se situer dans la plage `minimum_compression_level`..`target_compression_level` de `get_mining_info` (actuellement 1-2)
9. `raw_quality` (numérique, requis) - Qualité calculée par le mineur (indicative ; le nœud la recalcule)
10. `coinbase_outputs` (tableau, optionnel) - Répartition des paiements de pool `[{"address": "...", "amount_sat": n}, ...]` ; le reste (récompense non allouée plus tous les frais) va au signataire effectif. Omis = sortie unique vers le signataire effectif

**Valeurs de retour** (succès) :
```jsonc
{
  "raw_quality": 120,       // qualité brute issue de la validation de preuve
  "poc_time": 45            // temps de forge time-bendé en secondes
}
```

Il n'y a pas de champ `accepted`. En cas de rejet, le RPC ne renvoie **pas** d'objet JSON — il lève une `JSONRPCError` (voir les codes d'erreur ci-dessous).

**Étapes de validation** :
1. **Validation de format** (échec rapide) :
   - ID de compte : exactement 40 caractères hex
   - Seed : exactement 64 caractères hex
2. **Validation de contexte** :
   - Le hachage de bloc doit correspondre à la pointe actuelle
   - La hauteur doit correspondre à la pointe actuelle + 1
   - La signature de génération doit correspondre à l'actuelle
   - La cible de base doit correspondre à l'actuelle
3. **Vérification du portefeuille** :
   - Déterminer le signataire effectif (vérifier les assignations actives)
   - Vérifier que le portefeuille a la clé privée pour le signataire effectif
4. **Validation de preuve** (coûteux) :
   - Valider la preuve PoCX avec les bornes de compression
   - Calculer la qualité brute
5. **Soumission au planificateur** :
   - Mettre le nonce en file d'attente pour la forge time-bendée
   - Le bloc sera créé automatiquement à forge_time

**Codes d'erreur** (levés en tant que `JSONRPCError`) :
- `RPC_INVALID_PARAMETER` : Format invalide (account_id, seed), différence de hauteur (`"Invalid height: expected X, got Y"`), niveau de mise à l'échelle hors de [minimum, cible], ou entrée `coinbase_outputs` mal formée
- `RPC_VERIFY_REJECTED` : Différence de hachage de bloc, différence de signature de génération, différence de cible de base, ou échec de validation de preuve
- `RPC_INVALID_ADDRESS_OR_KEY` : Pas de clé privée pour le signataire effectif, ou adresse invalide dans `coinbase_outputs`
- `RPC_TYPE_ERROR` : `amount_sat` hors limites dans `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED` : Le portefeuille détenant la clé du signataire effectif est verrouillé (déverrouiller avec `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD` : File de soumission pleine
- `RPC_INTERNAL_ERROR` : Échec d'initialisation du planificateur PoCX

**Codes d'erreur de validation de preuve** (`error_code` dans le message `PoCX validation failed: ...` d'une erreur `RPC_VERIFY_REJECTED` ; `-2`, `-107` et `-108` ne surviennent que lors de la validation de bloc, jamais depuis `submit_nonce`) :
- `0` : VALIDATION_SUCCESS
- `-1` : VALIDATION_ERROR_NULL_POINTER
- `-2` : VALIDATION_ERROR_INVALID_INPUT
- `-100` : VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101` : VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106` : VALIDATION_ERROR_QUALITY_CALCULATION
- `-107` : VALIDATION_ERROR_QUALITY_MISMATCH
- `-108` : VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Exemple** :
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

**Notes** :
- La soumission est asynchrone — le RPC retourne immédiatement, le bloc est forgé plus tard
- Le Time Bending retarde les bonnes solutions pour permettre le scan des plots à l'échelle du réseau
- Système d'assignation : si le plot est assigné, le portefeuille doit avoir la clé de l'adresse de forge
- Les bornes de compression sont ajustées dynamiquement en fonction de la hauteur de bloc

**Implémentation** : `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPCs d'assignation

### get_assignment

**Catégorie** : mining

**Requiert un portefeuille** : Non

**Objectif** : Interroger le statut d'assignation de forge pour une adresse de plot. Lecture seule, pas de portefeuille requis.

**Paramètres** :
1. `plot_address` (chaîne, requis) - Adresse de plot (format bech32 P2WPKH)
2. `height` (numérique, optionnel) - Hauteur de bloc à interroger (par défaut : pointe actuelle)

**Valeurs de retour** (pas d'assignation) :
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Valeurs de retour** (assignation active) :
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

**Valeurs de retour** (en révocation) :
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

**Valeurs de retour** (opération en attente dans le mempool, ajoutée à l'un des cas ci-dessus) :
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

`pending` n'apparaît que lorsqu'aucun `height` n'est fourni et que le mempool contient une assignation ou une révocation non confirmée pour le plot. `type` vaut `"assignment"` ou `"revocation"` ; `forging_address` n'est présent que pour une assignation. Tous les autres champs restent la vue confirmée.

**États d'assignation** :
- `UNASSIGNED` : Aucune assignation n'existe
- `ASSIGNING` : Tx d'assignation confirmée, délai d'activation en cours
- `ASSIGNED` : Assignation active, droits de forge délégués
- `REVOKING` : Tx de révocation confirmée, toujours active jusqu'à ce que le délai soit écoulé
- `REVOKED` : Révocation terminée, droits de forge retournés au propriétaire du plot

**Codes d'erreur** :
- `RPC_INVALID_ADDRESS_OR_KEY` : Adresse invalide ou pas P2WPKH (bech32)

**Exemple** :
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implémentation** : `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Catégorie** : wallet

**Requiert un portefeuille** : Oui (doit être chargé et déverrouillé)

**Objectif** : Créer une transaction d'assignation de forge pour déléguer les droits de forge à une autre adresse (par ex., pool de minage).

**Paramètres** :
1. `plot_address` (chaîne, requis) - Adresse du propriétaire du plot (doit posséder la clé privée, P2WPKH bech32)
2. `forging_address` (chaîne, requis) - Adresse à laquelle assigner les droits de forge (P2WPKH bech32)
3. `fee_rate` (numérique, optionnel) - Taux de frais en BTCX/kvB (par défaut : `0` → estimation de frais minimum standard du portefeuille ; la valeur par défaut de 10× minRelayFee s'applique uniquement à la boîte de dialogue Qt GUI, pas à ce RPC)

**Valeurs de retour** :
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Exigences** :
- Portefeuille chargé et déverrouillé
- Clé privée pour plot_address dans le portefeuille
- Les deux adresses doivent être P2WPKH (format bech32 : pocx1q... mainnet, tpocx1q... testnet)
- L'adresse de plot doit avoir des UTXOs confirmés (prouve la propriété)
- Le plot doit être UNASSIGNED ou REVOKED (un plot ASSIGNING, ASSIGNED ou REVOKING est rejeté ; révoquer d'abord et attendre le délai de révocation)

**Structure de transaction** :
- Entrée : UTXO de l'adresse de plot (prouve la propriété)
- Sortie : script OP_RETURN (46 octets) = opcode `OP_RETURN` + 1 octet de longueur de push + charge utile de 44 octets (marqueur `POCX` 4 + plot_address 20 + forging_address 20)
- Sortie : Change retourné au portefeuille

**Activation** :
- L'assignation devient ASSIGNING à la confirmation
- Devient ASSIGNED après `nForgingAssignmentDelay` blocs
- Le délai empêche la réassignation rapide lors des forks de chaîne

**Codes d'erreur** :
- `RPC_WALLET_NOT_FOUND` : Pas de portefeuille disponible
- `RPC_WALLET_UNLOCK_NEEDED` : Portefeuille chiffré et verrouillé
- `RPC_WALLET_ERROR` : Échec de création de transaction (adresse non P2WPKH, pas de coins à l'adresse de plot, fonds insuffisants, estimation des frais, signature)
- `RPC_TRANSACTION_REJECTED` : Le mempool local a rejeté la transaction (par ex. `plot-not-available-for-assignment`, `assignment-conflict`) ; le portefeuille l'abandonne, de sorte que le coin du plot est à nouveau dépensable

Avec `-walletbroadcast=0`, la transaction est seulement enregistrée dans le portefeuille, sans être soumise, et aucune vérification du mempool n'est effectuée.

**Exemple** :
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implémentation** : `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Catégorie** : wallet

**Requiert un portefeuille** : Oui (doit être chargé et déverrouillé)

**Objectif** : Révoquer l'assignation de forge existante, retournant les droits de forge au propriétaire du plot.

**Paramètres** :
1. `plot_address` (chaîne, requis) - Adresse de plot (doit posséder la clé privée, P2WPKH bech32)
2. `fee_rate` (numérique, optionnel) - Taux de frais en BTCX/kvB (par défaut : `0` → estimation de frais minimum standard du portefeuille ; la valeur par défaut de 10× minRelayFee s'applique uniquement à la boîte de dialogue Qt GUI, pas à ce RPC)

**Valeurs de retour** :
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Exigences** :
- Portefeuille chargé et déverrouillé
- Clé privée pour plot_address dans le portefeuille
- L'adresse de plot doit être P2WPKH (format bech32)
- L'adresse de plot doit avoir des UTXOs confirmés

**Structure de transaction** :
- Entrée : UTXO de l'adresse de plot (prouve la propriété)
- Sortie : script OP_RETURN (26 octets) = opcode `OP_RETURN` + 1 octet de longueur de push + charge utile de 24 octets (marqueur `XCOP` 4 + plot_address 20)
- Sortie : Change retourné au portefeuille

**Effet** :
- L'état passe à REVOKING une fois la révocation confirmée (d'ici là, `get_assignment` la signale comme `pending`)
- L'adresse de forge peut encore forger pendant la période de délai
- Devient REVOKED après `nForgingRevocationDelay` blocs
- Le propriétaire du plot peut forger après que la révocation soit effective
- Peut créer une nouvelle assignation après que la révocation soit terminée

**Codes d'erreur** :
- `RPC_WALLET_NOT_FOUND` : Pas de portefeuille disponible
- `RPC_WALLET_UNLOCK_NEEDED` : Portefeuille chiffré et verrouillé
- `RPC_WALLET_ERROR` : Échec de création de transaction (adresse non P2WPKH, pas de coins à l'adresse de plot, fonds insuffisants, estimation des frais, signature)
- `RPC_TRANSACTION_REJECTED` : Le mempool local a rejeté la transaction (par ex. `cannot-revoke-inactive`, `revocation-conflict`) ; le portefeuille l'abandonne, de sorte que le coin du plot est à nouveau dépensable

Avec `-walletbroadcast=0`, la transaction est seulement enregistrée dans le portefeuille, sans être soumise, et aucune vérification du mempool n'est effectuée.

**Exemple** :
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Notes** :
- Seul un plot ASSIGNED peut être révoqué ; dans tout autre état, l'appel échoue avec `RPC_TRANSACTION_REJECTED` et la transaction est abandonnée
- Impossible d'annuler une révocation une fois soumise

**Implémentation** : `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## RPCs blockchain modifiés

### getdifficulty

**Modifications PoCX** :
- **Calcul** : `reference_base_target / current_base_target`
- **Référence** : Capacité réseau de 1 TiB (base_target = 36650387592)
- **Interprétation** : Capacité de stockage réseau estimée en TiB
  - Exemple : `1.0` = ~1 TiB
  - Exemple : `1024.0` = ~1 PiB
- **Différence avec PoW** : Représente la capacité, pas la puissance de hachage

**Exemple** :
```bash
bitcoin-cli getdifficulty
# Retourne : 2048.5 (réseau ~2 PiB)
```

**Implémentation** : `src/rpc/blockchain.cpp`

---

### getblockheader

**Champs ajoutés PoCX** :
- `time_since_last_block` (numérique) - Secondes depuis le bloc précédent (ajouté aux côtés de mediantime)
- `poc_time` (numérique) - Temps de forge time-bendé en secondes
- `base_target` (numérique) - Cible de base de difficulté PoCX
- `generation_signature` (chaîne hex) - Signature de génération
- `pocx_proof` (objet) :
  - `account_id` (chaîne) - Compte du plot sous forme d'adresse bech32
  - `seed` (chaîne hex) - Seed du plot (32 octets)
  - `nonce` (numérique) - Nonce de minage
  - `compression` (numérique) - Niveau de mise à l'échelle utilisé
  - `quality` (numérique) - Valeur de qualité déclarée
- `pubkey` (chaîne hex) - Clé publique du signataire de bloc (33 octets)
- `signer_address` (chaîne, optionnel) - Adresse du signataire de bloc (présent uniquement si la pubkey est valide)
- `signature` (chaîne hex) - Signature de bloc (65 octets)

**Champs supprimés PoCX** :
- `nonce`, `bits`, `target` - Supprimés (spécifiques PoW ; `mediantime` est conservé)

**Exemple** :
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implémentation** : `src/rpc/blockchain.cpp`

---

### getblock

**Modifications PoCX** : Identiques à getblockheader, plus les données complètes des transactions

**Exemple** :
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbeux avec détails des tx
```

**Implémentation** : `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Champs ajoutés PoCX** :
- `base_target` (numérique) - Cible de base actuelle
- `generation_signature` (chaîne hex) - Signature de génération actuelle

**Champs modifiés PoCX** :
- `difficulty` - Utilise le calcul PoCX (basé sur la capacité)

**Champs supprimés PoCX** :
- `bits`, `target` - Supprimés (spécifiques PoW ; `mediantime` est conservé)

**Exemple** :
```bash
bitcoin-cli getblockchaininfo
```

**Implémentation** : `src/rpc/blockchain.cpp`

---

### getchainstates

**Champs ajoutés PoCX** (par chainstate) :
- `base_target` (numérique) - Cible de base de difficulté PoCX
- `generation_signature` (chaîne hex) - Signature de génération PoCX

**Champs supprimés PoCX** :
- `bits`, `target` - Supprimés (spécifiques PoW)

**Implémentation** : `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Champs ajoutés PoCX** :
- `pocx_type` (chaîne, optionnel) - `assignment` ou `revocation` si la transaction porte un marqueur OP_RETURN PoCX ; absent sinon

**Implémentation** : `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Champs ajoutés PoCX** :
- `generation_signature` (chaîne hex) - Pour le minage en pool
- `base_target` (numérique) - Pour le minage en pool

**Champs supprimés PoCX** :
- `target` - Supprimé (remplacé par `base_target`)
- `noncerange` - Supprimé (spécifique PoW)
- `bits` - Supprimé (spécifique PoW)

**Notes** :
- Inclut toujours les données complètes des transactions pour la construction de bloc
- Utilisé par les serveurs de pool pour le minage coordonné

**Exemple** :
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implémentation** : `src/rpc/mining.cpp`

---

### submitblock

**Modifications PoCX** :
- Si le bloc soumis ne porte pas de signature, le nœud le signe sur place avec la clé de portefeuille du signataire effectif (le portefeuille détenant cette clé doit être chargé et déverrouillé)
- Un bloc déjà signé est traité tel quel
- `RPC_INVALID_ADDRESS_OR_KEY` est levée si le bloc ne peut pas être signé

**Implémentation** : `src/rpc/mining.cpp`

---

## RPCs désactivés et restreints

Les RPCs spécifiques PoW suivants sont désactivés ou restreints en mode PoCX :

### getnetworkhashps
- **Raison** : Le taux de hachage n'est pas applicable à la preuve de capacité
- **Alternative** : Utilisez `getdifficulty` pour une estimation de la capacité réseau

### getmininginfo
- **Raison** : Retourne des informations spécifiques PoW
- **Alternative** : Utilisez `get_mining_info` (spécifique PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Statut** : Disponibles en tant que commandes cachées (`generatetoaddress`, `generatetodescriptor`, `generateblock` fonctionnelles en regtest pour les tests ; `generate` est un stub qui retourne toujours `RPC_METHOD_NOT_FOUND`, comme dans Bitcoin Core)
- **Note** : Sur regtest, ces commandes forgent des blocs avec une preuve synthétique déterministe signée par le compte regtest intégré ; ni fichiers plot ni portefeuille n'interviennent. Lorsque mocktime est défini (`-mocktime` / `setmocktime`), l'horloge est avancée jusqu'au temps de forge ; sinon, l'appel échoue avec "block not yet forgeable" (bloc pas encore forgeable) tant que la deadline n'est pas écoulée. Voir [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Production** : Utilisez un plotter externe + mineur + `submit_nonce`

**Implémentation** : `src/rpc/mining.cpp`

---

## Exemples d'intégration

### Intégration de mineur externe

**Boucle de minage de base** :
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

# Boucle de minage
while True:
    # 1. Obtenir les paramètres de minage
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Scanner les fichiers plot (implémentation externe)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Soumettre la meilleure solution (rpc_call lève une RuntimeError en cas de rejet)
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

    # 4. Attendre le prochain bloc
    time.sleep(10)  # Intervalle de polling
```

---

### Modèle d'intégration de pool

**Flux de travail du serveur de pool** :
1. Les mineurs créent des assignations de forge vers l'adresse du pool
2. Le pool exécute un portefeuille avec les clés de l'adresse de forge
3. Le pool appelle `get_mining_info` et distribue aux mineurs
4. Les mineurs soumettent les solutions via le pool (pas directement à la chaîne)
5. Le pool valide et appelle `submit_nonce` avec les clés du pool
6. Le pool distribue les récompenses selon la politique du pool

**Gestion des assignations** :
```bash
# Le mineur crée une assignation (depuis le portefeuille du mineur)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Attendre l'activation (30 blocs mainnet)

# Le pool vérifie le statut d'assignation
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Le pool peut maintenant soumettre des nonces pour ce plot
# (le portefeuille du pool doit avoir la clé privée de pocx1qpool...)
```

---

### Requêtes d'explorateur de blocs

**Interrogation des données de bloc PoCX** :
```bash
# Obtenir le dernier bloc
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Obtenir les détails du bloc avec la preuve PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Extraire les champs spécifiques PoCX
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

**Détection des transactions d'assignation** :
```bash
# Scanner la transaction pour OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Vérifier le marqueur d'assignation (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Gestion des erreurs

### Modèles d'erreur courants

**Différence de hauteur** (levée `RPC_INVALID_PARAMETER`, code -8) :
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Solution** : Récupérer à nouveau les infos de minage, la chaîne a avancé

**Différence de signature de génération** (levée `RPC_VERIFY_REJECTED`, code -26) :
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Solution** : Récupérer à nouveau les infos de minage, nouveau bloc arrivé

**Pas de clé privée** :
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Solution** : Importer la clé pour l'adresse de plot ou de forge

**Activation d'assignation en attente** :
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Solution** : Attendre que le délai d'activation soit écoulé

---

## Références de code

- **RPCs de minage** : `src/pocx/rpc/mining.cpp`
- **RPCs d'assignation** : `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPCs blockchain** : `src/rpc/blockchain.cpp`
- **Validation de preuve** : `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **État d'assignation** : `src/pocx/assignments/assignment_state.cpp`
- **Création de transaction** : `src/pocx/assignments/transactions.cpp`

---

## Références croisées

Chapitres connexes :
- [Chapitre 3 : Consensus et minage](3-consensus-and-mining.md) - Détails du processus de minage
- [Chapitre 4 : Assignations de forge](4-forging-assignments.md) - Architecture du système d'assignation
- [Chapitre 6 : Paramètres réseau](6-network-parameters.md) - Valeurs de délai d'assignation
- [Chapitre 8 : Guide du portefeuille](8-wallet-guide.md) - Interface graphique pour la gestion des assignations

---

[← Précédent : Paramètres réseau](6-network-parameters.md) | [📘 Table des matières](index.md) | [Suivant : Guide du portefeuille →](8-wallet-guide.md)
