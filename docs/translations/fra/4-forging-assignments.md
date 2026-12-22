[← Précédent : Consensus et minage](3-consensus-and-mining.md) | [📘 Table des matières](index.md) | [Suivant : Synchronisation temporelle →](5-timing-security.md)

---

# Chapitre 4 : Système d'assignation de forge PoCX

## Résumé exécutif

Ce document décrit le système d'assignation de forge PoCX **implémenté** utilisant une architecture OP_RETURN uniquement. Le système permet aux propriétaires de plots de déléguer les droits de forge à des adresses séparées via des transactions on-chain, avec une sécurité complète face aux réorganisations et des opérations de base de données atomiques.

**Statut :** ✅ Entièrement implémenté et opérationnel

## Philosophie de conception fondamentale

**Principe clé :** Les assignations sont des permissions, pas des actifs

- Pas d'UTXOs spéciaux à suivre ou dépenser
- État d'assignation stocké séparément de l'ensemble UTXO
- Propriété prouvée par signature de transaction, pas par dépense d'UTXO
- Suivi complet de l'historique pour une piste d'audit complète
- Mises à jour de base de données atomiques via les écritures par lot LevelDB

## Structure des transactions

### Format de transaction d'assignation

```
Entrées :
  Au moins une entrée doit dépenser une sortie P2WPKH de l'adresse de plot,
  signée avec un SIGHASH_ALL simple (prouve la propriété + paie les frais).
  Le portefeuille place cette entrée en premier ; d'autres entrées peuvent couvrir les frais.

Sorties :
  [0] : OP_RETURN (marqueur POCX + adresse de plot + adresse de forge)
       Format : OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Taille : 46 octets au total (1 octet OP_RETURN + 1 octet longueur + 44 octets données)
       Valeur : 0 BTC (non dépensable, non ajouté à l'ensemble UTXO)

  [1] : Rendu de monnaie à l'utilisateur (optionnel, P2WPKH standard)
```

**Implémentation :** `src/pocx/assignments/opcodes.cpp`

### Format de transaction de révocation

```
Entrées :
  Au moins une entrée doit dépenser une sortie P2WPKH de l'adresse de plot,
  signée avec un SIGHASH_ALL simple (prouve la propriété + paie les frais).
  Le portefeuille place cette entrée en premier ; d'autres entrées peuvent couvrir les frais.

Sorties :
  [0] : OP_RETURN (marqueur XCOP + adresse de plot)
       Format : OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Taille : 26 octets au total (1 octet OP_RETURN + 1 octet longueur + 24 octets données)
       Valeur : 0 BTC (non dépensable, non ajouté à l'ensemble UTXO)

  [1] : Rendu de monnaie à l'utilisateur (optionnel, P2WPKH standard)
```

**Implémentation :** `src/pocx/assignments/opcodes.cpp`

### Marqueurs

- **Marqueur d'assignation :** `POCX` (0x50, 0x4F, 0x43, 0x58) = « Proof of Capacity neXt »
- **Marqueur de révocation :** `XCOP` (0x58, 0x43, 0x4F, 0x50) = « eXit Capacity OPeration »

**Implémentation :** `src/pocx/assignments/opcodes.cpp`

### Caractéristiques clés des transactions

- Transactions Bitcoin standard (pas de changements de protocole)
- Les sorties OP_RETURN sont prouvablement non dépensables (jamais ajoutées à l'ensemble UTXO)
- Propriété du plot prouvée par une signature SIGHASH_ALL sur n'importe quelle entrée dépensant depuis l'adresse du plot
- Faible coût (~200 octets, typiquement <0,0001 BTC de frais)
- Le portefeuille sélectionne automatiquement le plus grand UTXO de l'adresse de plot pour prouver la propriété

## Architecture de base de données

### Structure de stockage

Toutes les données d'assignation sont stockées dans la même base de données LevelDB que l'ensemble UTXO (`chainstate/`), mais avec des préfixes de clé séparés :

```
chainstate/ LevelDB :
├─ Ensemble UTXO (standard Bitcoin Core)
│  └─ préfixe 'C' : COutPoint → Coin
│
└─ État d'assignation (ajouts PoCX)
   └─ préfixe 'A' : (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Historique complet : toutes les assignations par plot au fil du temps
```

**Implémentation :** `src/txdb.cpp`

### Structure ForgingAssignment

```cpp
struct ForgingAssignment {
    // Identité
    std::array<uint8_t, 20> plotAddress;      // Propriétaire du plot (hash P2WPKH de 20 octets)
    std::array<uint8_t, 20> forgingAddress;   // Détenteur des droits de forge (hash P2WPKH de 20 octets)

    // Cycle de vie de l'assignation
    uint256 assignment_txid;                   // Transaction qui a créé l'assignation
    int assignment_height;                     // Hauteur de bloc de création
    int assignment_effective_height;           // Quand elle devient active (hauteur + délai)

    // Cycle de vie de la révocation
    bool revoked;                              // A-t-elle été révoquée ?
    uint256 revocation_txid;                   // Transaction qui l'a révoquée
    int revocation_height;                     // Hauteur de bloc de révocation
    int revocation_effective_height;           // Quand la révocation est effective (hauteur + délai)

    // Méthodes de requête d'état
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implémentation :** `src/coins.h`

### États d'assignation

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Aucune assignation n'existe
    ASSIGNING = 1,   // Assignation créée, en attente du délai d'activation
    ASSIGNED = 2,    // Assignation active, forge autorisée
    REVOKING = 3,    // Révoquée, mais toujours active pendant la période de délai
    REVOKED = 4      // Entièrement révoquée, plus active
};
```

**Implémentation :** `src/coins.h`

### Clés de base de données

```cpp
// Clé d'historique : stocke l'enregistrement d'assignation complet
// Format de clé : (préfixe, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Adresse de plot (20 octets)
    int assignment_height;                // Hauteur pour optimisation du tri
    uint256 assignment_txid;              // ID de transaction
};
```

**Implémentation :** `src/txdb.cpp`

### Suivi de l'historique

- Chaque assignation stockée de manière permanente (jamais supprimée sauf réorg)
- Plusieurs assignations par plot suivies au fil du temps
- Permet une piste d'audit complète et des requêtes d'état historique
- Les assignations révoquées restent dans la base de données avec `revoked=true`

## Traitement des blocs

### Intégration ConnectBlock

Les OP_RETURNs d'assignation et de révocation sont traités pendant la connexion de bloc dans `validation.cpp` :

```cpp
// Emplacement : Après la validation de script, avant UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parser les données OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Vérifier la propriété (tx doit être signée par le propriétaire du plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Vérifier l'état du plot (doit être UNASSIGNED ou REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Au plus une assignation par plot et par bloc
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Créer une nouvelle assignation
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Stocker les données d'annulation
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parser les données OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Vérifier la propriété
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Obtenir l'assignation actuelle - doit être à l'état ASSIGNED pour révoquer
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Au plus une révocation par plot et par bloc, et aucune pour un
            // plot assigné dans le même bloc
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Stocker l'ancien état pour annulation
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Marquer comme révoquée
            ForgingAssignment revoked = *existing;
            revoked.revoked = true;
            revoked.revocation_txid = tx.GetHash();
            revoked.revocation_height = height;
            revoked.revocation_effective_height = height + consensus.nForgingRevocationDelay;

            view.UpdateForgingAssignment(revoked);
        }
    }
}
#endif

// UpdateCoins procède normalement (ignore automatiquement les sorties OP_RETURN)
```

**Implémentation :** `src/validation.cpp:ConnectBlock()`

### Vérification de propriété

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Vérifier qu'au moins une entrée est signée par le propriétaire du plot avec un SIGHASH_ALL simple
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Check if P2WPKH witness program matches plot address
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // Le witness P2WPKH est <signature> <pubkey> ; le dernier octet de la
            // signature est le type de hachage. La validation de script vérifie la signature elle-même.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Seul un `SIGHASH_ALL` simple autorise le marqueur : `NONE` et `SINGLE` n'engagent pas la sortie OP_RETURN, et `ALL|ANYONECANPAY` est exclu en tant que règle délibérément plus stricte.

**Implémentation :** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Délais d'activation

Les assignations et révocations ont des délais d'activation configurables pour empêcher les attaques de réorg :

```cpp
// Paramètres de consensus (configurables par réseau)
// Valeurs mainnet/testnet (temps de bloc de 2 minutes) ; regtest utilise 4 et 8
consensus.nForgingAssignmentDelay = 30;    // Délai d'activation d'assignation (~1 heure)
consensus.nForgingRevocationDelay = 720;   // Délai d'activation de révocation (~1 jour)
```

**Transitions d'état :**
- Assignation : `UNASSIGNED → ASSIGNING (délai) → ASSIGNED`
- Révocation : `ASSIGNED → REVOKING (délai) → REVOKED`

**Implémentation :** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Validation du mempool

Les transactions d'assignation et de révocation sont validées à l'acceptation du mempool pour rejeter les transactions invalides avant la propagation réseau.

### Vérifications au niveau transaction (CheckTransaction)

Effectuées dans `src/consensus/tx_check.cpp` sans accès à l'état de chaîne :

1. **Maximum un OP_RETURN POCX :** La transaction ne peut pas contenir plusieurs marqueurs POCX/XCOP

**Implémentation :** `src/consensus/tx_check.cpp`

### Vérifications d'acceptation du mempool (PreChecks)

Effectuées dans `src/validation.cpp` avec accès complet à l'état de chaîne et du mempool :

#### Validation d'assignation

1. **Propriété du plot :** La transaction doit être signée par le propriétaire du plot (SIGHASH_ALL simple)
2. **État du plot :** Le plot doit être UNASSIGNED (0) ou REVOKED (4)
3. **Conflits de mempool :** Pas d'autre assignation pour ce plot dans le mempool (`assignment-conflict`), sauf si cette transaction la remplace via RBF

#### Validation de révocation

1. **Propriété du plot :** La transaction doit être signée par le propriétaire du plot (SIGHASH_ALL simple)
2. **Assignation active :** Le plot doit être à l'état ASSIGNED (2) uniquement
3. **Conflits de mempool :** Pas d'autre révocation pour ce plot dans le mempool (`revocation-conflict`), sauf si cette transaction la remplace via RBF

Les transactions d'assignation et de révocation construites par le portefeuille signalent RBF, de sorte qu'une transaction bloquée peut voir ses frais augmentés. Les paquets sont vérifiés de la même manière : deux transactions d'un même paquet ne peuvent pas cibler le même plot (`package-assignment-conflict`).

**Implémentation :** `src/validation.cpp:PreChecks()`

### Éviction du mempool

Après la connexion d'un bloc ou la fin d'une réorg, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` évince les transactions d'assignation et de révocation que l'état de leur plot n'autorise plus à la hauteur suivante (par exemple, une seconde assignation pour un plot qui vient d'être assigné dans le bloc).

**Implémentation :** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Flux de validation

```
Diffusion de transaction
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Maximum un OP_RETURN POCX
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Vérifier la propriété du plot
  ✓ Vérifier l'état d'assignation
  ✓ Vérifier les conflits de mempool
       ↓
   Valide → Accepter dans le mempool
   Invalide → Rejeter (ne pas propager)
       ↓
Minage de bloc
       ↓
ConnectBlock() [validation.cpp]
  ✓ Re-valider toutes les vérifications (défense en profondeur)
  ✓ Appliquer les changements d'état
  ✓ Enregistrer les infos d'annulation
```

### Défense en profondeur

Toutes les vérifications de validation du mempool sont ré-exécutées pendant `ConnectBlock()` pour se protéger contre :
- Les attaques de contournement du mempool
- Les blocs invalides de mineurs malveillants
- Les cas limites pendant les scénarios de réorg

La validation de bloc reste autoritaire pour le consensus.

## Mises à jour atomiques de base de données

### Architecture à trois couches

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Cache mémoire)       │  ← Changements d'assignation suivis en mémoire
│   - Coins: cacheCoins                   │
│   - Assignations: pendingAssignments    │
│   - Suivi dirty: dirtyPlots             │
│   - Suppressions: deletedAssignments    │
│   - Suivi mémoire: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Couche base de données) │  ← Écriture atomique unique
│   - BatchWrite(): UTXOs + Assignations  │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Stockage disque)             │  ← Garanties ACID
│   - Transaction atomique                │
└─────────────────────────────────────────┘
```

### Processus de flush

Quand `view.Flush()` est appelé pendant la connexion de bloc :

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Collecter les lignes d'assignation de tous les plots dirty
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Un seul appel transmet les coins, les écritures d'assignation et les tombstones à la vue de base
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite lève une exception en cas d'échec ; arriver ici signifie donc que l'écriture est validée
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implémentation :** `src/coins.cpp:Flush()`

### Écriture par lot de base de données

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Marquer l'état de transition
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Écrire tous les changements de coins (les gros flushs sont répartis sur plusieurs lots)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Ajouter les changements d'assignation au lot final
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Marquer l'état cohérent
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (lève une exception en cas d'échec)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // ensemble de clés de ligne (plot, height, txid)
{
    // Écrire les lignes d'historique, en sautant celles qui sont sur le point d'être effacées
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Effacer les lignes marquées par un tombstone ; chaque tombstone désigne sa ligne physique
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implémentation :** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Garanties d'atomicité

- Les écritures et effacements d'assignation sont placés dans le lot final des coins et sont validés de manière atomique avec le marqueur `DB_BEST_BLOCK`
- Les coins et les assignations ne sont jamais écrits dans des opérations séparées
- Si un flush est interrompu, la récupération après crash `DB_HEAD_BLOCKS` de Bitcoin Core rejoue les blocs concernés, reconstruisant à la fois les coins et les assignations à partir des données de bloc (`ApplyAssignmentEffectsForReplay` dans `src/pocx/assignments/replay.cpp`)

## Gestion des réorganisations

### Structure de données d'annulation

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // L'assignation a été ajoutée (supprimer lors de l'annulation)
        MODIFIED = 1,   // L'assignation a été modifiée (restaurer lors de l'annulation)
        REVOKED = 2     // L'assignation a été révoquée (annuler la révocation lors de l'annulation)
    };

    UndoType type;
    ForgingAssignment assignment;  // État complet avant le changement
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Données d'annulation UTXO
    std::vector<ForgingUndo> vforgingundo;  // Données d'annulation d'assignation
};
```

**Implémentation :** `src/undo.h`

### Processus DisconnectBlock

Quand un bloc est déconnecté lors d'une réorg :

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... déconnexion UTXO standard ...

    // Lire les données d'annulation depuis le disque
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Annuler les changements d'assignation (traiter dans l'ordre inverse)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // L'assignation a été ajoutée - la supprimer
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // L'assignation a été révoquée - restaurer l'état non révoqué
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // L'assignation a été modifiée - restaurer l'état précédent
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implémentation :** `src/validation.cpp:DisconnectBlock()`

### Gestion du cache pendant les réorgs

```cpp
class CCoinsViewCache {
private:
    // Caches d'assignation
    mutable PendingAssignmentsMap pendingAssignments;      // plot → lignes d'assignation en attente
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Suivre les plots modifiés
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstones : lignes (plot, height, txid) à effacer au flush
    mutable size_t cachedAssignmentsUsage{0};              // Suivi mémoire

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Annuler un tombstone pour la même ligne physique (tx re-minée à la même hauteur)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Retirer la ligne de pendingAssignments si elle y est présente
        // 2. Marquer d'un tombstone chaque ligne déjà flushée portant ce txid, par sa clé physique
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Journaliser un avertissement si l'assignation n'a été trouvée à aucun des deux endroits
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Remplacer sur place une ligne en attente existante pour ce txid (conserve une
        // seule ligne par plot et par txid) ; n'ajouter que s'il n'y en a aucune
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implémentation :** `src/coins.cpp`

## Interface RPC

### Commandes nœud (pas de portefeuille requis)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Retourne le statut d'assignation confirmé pour une adresse de plot, à la pointe actuelle ou à la hauteur `height` optionnelle :
```json
{
  "plot_address": "pocx1qplot...",
  "height": 130,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 100,
  "activation_height": 130,
  "revoked": false
}
```

- Une assignation révoquée rapporte en plus `revocation_txid`, `revocation_height` et `revocation_effective_height`
- Un plot sans assignation retourne `has_assignment: false`, `state: "UNASSIGNED"` et un `forging_address` vide
- Lorsque `height` est omis et que le mempool contient une assignation ou une révocation non confirmée pour le plot, un objet `pending` est ajouté : `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` uniquement pour les assignations). Tous les autres champs restent la vue confirmée.

**Implémentation :** `src/pocx/rpc/assignments.cpp`

### Commandes portefeuille (portefeuille requis)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Crée une transaction d'assignation :
- Sélectionne automatiquement le plus grand UTXO de l'adresse de plot pour prouver la propriété
- Construit la transaction avec OP_RETURN + sortie de change (le change est omis s'il s'agirait de dust)
- Signe avec la clé du propriétaire du plot
- Diffuse sur le réseau

Retourne `txid`, `hex`, `plot_address` et `forging_address`. Le `fee_rate` optionnel est exprimé en BTCX/kvB.

**Implémentation :** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Crée une transaction de révocation :
- Sélectionne automatiquement le plus grand UTXO de l'adresse de plot pour prouver la propriété
- Construit la transaction avec OP_RETURN + sortie de change (le change est omis s'il s'agirait de dust)
- Signe avec la clé du propriétaire du plot
- Diffuse sur le réseau

Retourne `txid`, `hex` et `plot_address`.

**Implémentation :** `src/pocx/rpc/assignments_wallet.cpp`

#### Transactions rejetées

Si le mempool local n'accepte pas la transaction (par exemple `plot-not-available-for-assignment`, `cannot-revoke-inactive` ou un conflit de mempool), les deux commandes échouent avec `RPC_TRANSACTION_REJECTED` et le portefeuille abandonne la transaction, de sorte que ses entrées sont à nouveau dépensables et qu'elle n'est pas resoumise ultérieurement. Avec `-walletbroadcast=0`, la transaction est seulement enregistrée dans le portefeuille et aucune vérification n'est effectuée.

### Création de transaction portefeuille

Le processus de création de transaction portefeuille :

```cpp
1. Parser et valider les adresses (doivent être P2WPKH bech32)
2. Construire la sortie OP_RETURN
3. Déterminer le taux de frais ; seuls les coins confirmés sont utilisés
4. Commencer par le plus grand UTXO de l'adresse de plot (prouve la propriété)
5. Ajouter d'autres entrées du plot, puis d'autres entrées du portefeuille, jusqu'à ce que les frais soient couverts
6. Ajouter une sortie de change, ou s'en passer si le change serait du dust
7. Signer une seule fois avec SIGHASH_ALL
8. Le RPC valide (commit) et diffuse la transaction
```

**Insight clé :** Le portefeuille doit dépenser depuis l'adresse de plot pour prouver la propriété, donc il force automatiquement la sélection de coin depuis cette adresse.

**Implémentation :** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Structure des fichiers

### Fichiers d'implémentation principaux

```
src/
├── coins.h                        # Structure ForgingAssignment, méthodes CCoinsViewCache
├── coins.cpp                      # Gestion du cache, écritures par lot
│
├── txdb.h                         # Méthodes d'assignation CCoinsViewDB
├── txdb.cpp                       # Lecture/écriture base de données
│
├── undo.h                         # Structure ForgingUndo pour les réorgs
│
├── validation.cpp                 # Intégration ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Format OP_RETURN, parsing, vérification
    │   ├── opcodes.cpp            # Définitions de marqueurs, ops OP_RETURN, vérification de propriété
    │   ├── assignment_state.h     # Helpers GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Fonctions de requête d'état d'assignation
    │   ├── replay.h               # Réorganisation/rejeu des effets d'assignation
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (chemin de réorg)
    │   ├── transactions.h         # API de création de transaction portefeuille
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Commandes RPC nœud (sans portefeuille)
    │   ├── assignments.cpp        # RPCs get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Commandes RPC portefeuille
    │   └── assignments_wallet.cpp # RPCs create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, cible de base genesis, calendrier de compression
```

> **Note :** Les constantes de délai `nForgingAssignmentDelay` / `nForgingRevocationDelay` se trouvent dans `Consensus::Params` de Bitcoin Core (`src/consensus/params.h`) et sont définies par réseau dans `src/kernel/chainparams.cpp` — pas dans `pocx/consensus/params.h`.

## Caractéristiques de performance

### Opérations de base de données

- **Obtenir l'assignation actuelle :** O(n) - scanner toutes les assignations pour l'adresse de plot pour trouver la plus récente
- **Obtenir l'historique d'assignation :** O(n) - itérer toutes les assignations pour le plot
- **Créer une assignation :** O(1) - insertion unique
- **Révoquer une assignation :** O(1) - mise à jour unique
- **Réorg (par assignation) :** O(1) - application directe des données d'annulation

Où n = nombre d'assignations pour un plot (typiquement petit, < 10)

### Utilisation mémoire

- **Par assignation :** ~160 octets (structure ForgingAssignment)
- **Surcharge de cache :** Surcharge de hash map pour le suivi dirty
- **Bloc typique :** <10 assignations = <2 Ko mémoire

### Utilisation disque

- **Par assignation :** ~200 octets sur disque (avec surcharge LevelDB)
- **10000 assignations :** ~2 Mo d'espace disque
- **Négligeable comparé à l'ensemble UTXO :** <0,001 % du chainstate typique

## Limitations actuelles et travail futur

### Élagage de l'historique d'assignation

**Actuel :** Toutes les assignations stockées indéfiniment

**Impact :** ~200 octets par assignation pour toujours

**Futur :** Élagage optionnel des assignations entièrement révoquées plus anciennes que N blocs

**Note :** Peu probable d'être nécessaire - même 1 million d'assignations = 200 Mo

## Statut des tests

### Tests implémentés

✅ Parsing et validation OP_RETURN
✅ Vérification de propriété
✅ Création d'assignation ConnectBlock
✅ Révocation ConnectBlock
✅ Gestion des réorgs DisconnectBlock
✅ Opérations de lecture/écriture base de données
✅ Transitions d'état (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ Commandes RPC (get_assignment, create_assignment, revoke_assignment)
✅ Création de transaction portefeuille

### Domaines de couverture de tests

- Tests unitaires : `src/pocx/test/pocx_*_tests.cpp`
- Tests d'intégration : `test/pocx/functional/feature_pocx_*.py`

## Règles de consensus

### Règles de création d'assignation

1. **Propriété :** La transaction doit être signée par le propriétaire du plot (entrée P2WPKH provenant de l'adresse de plot, SIGHASH_ALL simple)
2. **État :** Le plot doit être à l'état UNASSIGNED ou REVOKED
3. **Format :** OP_RETURN valide avec marqueur POCX + 2× adresses de 20 octets
4. **Unicité :** Une seule assignation active par plot à la fois, et au plus une assignation par plot et par bloc

### Règles de révocation

1. **Propriété :** La transaction doit être signée par le propriétaire du plot (entrée P2WPKH provenant de l'adresse de plot, SIGHASH_ALL simple)
2. **État :** Le plot doit être à l'état ASSIGNED (et non ASSIGNING, REVOKING ou REVOKED)
3. **Format :** OP_RETURN valide avec marqueur XCOP + adresse de 20 octets
4. **Unicité :** Au plus une révocation par plot et par bloc, et aucune pour un plot assigné dans le même bloc

### Règles d'activation

- **Activation d'assignation :** `assignment_height + nForgingAssignmentDelay`
- **Activation de révocation :** `revocation_height + nForgingRevocationDelay`
- **Délais :** Configurables par réseau (mainnet/testnet : 30 blocs ≈ 1 heure pour les assignations, 720 blocs ≈ 1 jour pour les révocations ; regtest : 4 et 8)

### Validation de bloc

- Assignation/révocation invalide → bloc rejeté (échec de consensus)
- Les sorties OP_RETURN automatiquement exclues de l'ensemble UTXO (comportement Bitcoin standard)
- Le traitement d'assignation se produit avant les mises à jour UTXO dans ConnectBlock

## Conclusion

Le système d'assignation de forge PoCX tel qu'implémenté fournit :

✅ **Simplicité :** Transactions Bitcoin standard, pas d'UTXOs spéciaux
✅ **Économique :** Pas d'exigence de dust, seulement des frais de transaction
✅ **Sécurité face aux réorgs :** Données d'annulation complètes restaurent l'état correct
✅ **Mises à jour atomiques :** Cohérence de base de données via les lots LevelDB
✅ **Historique complet :** Piste d'audit complète de toutes les assignations au fil du temps
✅ **Architecture propre :** Modifications minimales de Bitcoin Core, code PoCX isolé
✅ **Prêt pour la production :** Entièrement implémenté, testé et opérationnel

### Qualité d'implémentation

- **Organisation du code :** Excellente - séparation claire entre Bitcoin Core et PoCX
- **Gestion des erreurs :** Validation de consensus complète
- **Documentation :** Commentaires de code et structure bien documentés
- **Tests :** Fonctionnalités principales testées, intégration vérifiée

### Décisions de conception clés validées

1. ✅ Approche OP_RETURN uniquement (vs basée sur UTXO)
2. ✅ Stockage de base de données séparé (vs extraData Coin)
3. ✅ Suivi d'historique complet (vs actuel uniquement)
4. ✅ Propriété par signature (vs dépense d'UTXO)
5. ✅ Délais d'activation (empêche les attaques de réorg)

Le système atteint avec succès tous les objectifs architecturaux avec une implémentation propre et maintenable.

---

[← Précédent : Consensus et minage](3-consensus-and-mining.md) | [📘 Table des matières](index.md) | [Suivant : Synchronisation temporelle →](5-timing-security.md)
