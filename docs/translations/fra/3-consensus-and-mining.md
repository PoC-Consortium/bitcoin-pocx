[← Précédent : Format Plot](2-plot-format.md) | [📘 Table des matières](index.md) | [Suivant : Assignations de forge →](4-forging-assignments.md)

---

# Chapitre 3 : Processus de consensus et de minage Bitcoin-PoCX

Spécification technique complète du mécanisme de consensus et du processus de minage PoCX (Proof of Capacity neXt generation) intégré dans Bitcoin Core.

---

## Table des matières

1. [Aperçu](#aperçu)
2. [Architecture du consensus](#architecture-du-consensus)
3. [Processus de minage](#processus-de-minage)
4. [Validation des blocs](#validation-des-blocs)
5. [Système d'assignation](#système-dassignation)
6. [Propagation réseau](#propagation-réseau)
7. [Détails techniques](#détails-techniques)
8. [Annexe : Spécifications d'algorithmes](#annexe--spécifications-dalgorithmes)

---

## Aperçu

Bitcoin-PoCX implémente un mécanisme de consensus de preuve de capacité pur en remplacement complet de la preuve de travail de Bitcoin. Il s'agit d'une nouvelle chaîne sans exigences de rétrocompatibilité.

**Propriétés clés :**
- **Économe en énergie :** Le minage utilise des fichiers plot pré-générés au lieu du hachage computationnel
- **Deadlines time-bendées :** La transformation de distribution (exponentielle → Weibull, forme k=3) réduit la variance du temps de bloc tout en conservant la moyenne de 120 secondes
- **Support des assignations :** Les propriétaires de plots peuvent déléguer les droits de forge à d'autres adresses
- **Intégration C++ native :** Algorithmes cryptographiques implémentés en C++ pour la validation du consensus

**Flux de minage :**
```
Mineur externe → get_mining_info → Calculer Nonce → submit_nonce →
File de forge → Attente de deadline → Forge de bloc → Propagation réseau →
Validation de bloc → Extension de chaîne
```

---

## Architecture du consensus

### Structure de bloc

Les blocs PoCX étendent la structure de bloc Bitcoin avec des champs de consensus supplémentaires :

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed du plot (32 octets)
    std::array<uint8_t, 20> account_id;       // Adresse de plot (hash160 de 20 octets)
    uint32_t compression;                     // Niveau de mise à l'échelle ; doit être dans [min, cible] pour la hauteur de bloc (1-2 aujourd'hui, 7 au plus)
    uint64_t nonce;                           // Nonce de minage (64 bits)
    uint64_t quality;                         // Qualité déclarée (sortie de hachage PoC)
};

class CBlockHeader {
    // Champs Bitcoin standard
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Champs de consensus PoCX (remplacent nBits et nNonce)
    int nHeight;                              // Hauteur de bloc (validation sans contexte)
    uint256 generationSignature;              // Signature de génération (entropie de minage)
    uint64_t nBaseTarget;                     // Paramètre de difficulté (difficulté inverse)
    PoCXProof pocxProof;                      // Preuve de minage

    // Champs de signature de bloc
    std::array<uint8_t, 33> vchPubKey;        // Clé publique compressée (33 octets)
    std::array<uint8_t, 65> vchSignature;     // Signature compacte (65 octets)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transactions
};
```

**Note :** La signature (`vchSignature`) est exclue du calcul du hachage de bloc pour empêcher la malléabilité.

**Implémentation :** `src/primitives/block.h`

### Signature de génération

La signature de génération crée l'entropie de minage et empêche les attaques par pré-calcul.

**Calcul :**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Bloc Genesis :** Utilise une signature de génération initiale codée en dur

**Implémentation :** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (appelée depuis `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Cible de base (Difficulté)

La cible de base est l'inverse de la difficulté — des valeurs plus élevées signifient un minage plus facile.

**Algorithme d'ajustement :**
- Temps de bloc cible : 120 secondes (tous les réseaux)
- Intervalle d'ajustement : À chaque bloc
- Utilise une moyenne mobile des cibles de base récentes
- Limitée pour empêcher les oscillations extrêmes de difficulté

**Implémentation :** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (calculée dans `src/node/blockstorage.cpp` à la création d'une entrée d'index de bloc et mise en cache dans `CBlockIndex::nNextBaseTarget`) ; taille de la fenêtre dans `src/consensus/params.h`

### Niveaux de mise à l'échelle

PoCX supporte la preuve de travail évolutive dans les fichiers plot via les niveaux de mise à l'échelle (Xn).

Dans le code, les champs RPC et les noms d'erreur, le niveau de mise à l'échelle est appelé *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Les deux mots désignent la même chose.

**Bornes dynamiques :**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Niveau minimum accepté
    uint32_t nPoCXTargetCompression;  // Niveau recommandé
};
```

**Calendrier d'augmentation de la mise à l'échelle :**
- Aux halvings 1, 3, 7, 15 et 31 (vers les années 4, 12, 28, 60 et 124), le niveau minimum et le niveau cible augmentent chacun de 1
- Maintient la marge de sécurité entre les coûts de création et de consultation de plot
- Niveau de mise à l'échelle maximum : 7 (cible = min + 1, le min étant plafonné à 6)

**Implémentation :** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Processus de minage

### 1. Récupération des informations de minage

**Commande RPC :** `get_mining_info`

**Processus :**
1. Appeler `GetNewBlockContext(chainman)` pour récupérer l'état actuel de la blockchain
2. Calculer les bornes de compression dynamiques pour la hauteur actuelle
3. Retourner les paramètres de minage

**Réponse :**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

Seuls les champs spécifiques à PoCX sont montrés. La réponse contient également les champs standard de `getmininginfo` : `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, et éventuellement `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implémentation :** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Notes :**
- `cs_main` est maintenu pendant toute la durée de l'appel
- `target_quality` vaut toujours le maximum d'un uint64 (inutilisé)
- `block_hash` est le hachage de la pointe ; il doit être renvoyé tel quel dans `submit_nonce` et sert d'indicateur d'obsolescence

### 2. Minage externe

**Responsabilités du mineur externe :**
1. Lire les fichiers plot depuis le disque
2. Calculer le scoop basé sur la signature de génération et la hauteur
3. Trouver le nonce avec la meilleure deadline
4. Soumettre au nœud via `submit_nonce`

**Format de fichier plot :**
- Basé sur le format POC2 (Burstcoin)
- Amélioré avec des corrections de sécurité et des améliorations d'évolutivité

**Implémentation du mineur :** Externe (par ex., basé sur Scavenger)

### 3. Soumission et validation de nonce

**Commande RPC :** `submit_nonce`

**Paramètres :**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optionnel)
```

- `raw_quality` est indicatif : le nœud recalcule la qualité et n'utilise pas la valeur soumise
- `coinbase_outputs` est une répartition optionnelle des paiements de pool, un tableau de `{address, amount_sat}`

**Résultat :** `{ "raw_quality": ..., "poc_time": ... }` (qualité calculée et temps de forge time-bendé en secondes)

**Flux de validation (ordre optimisé) :**

#### Étape 1 : Validation rapide du format
```cpp
// ID de compte : 40 caractères hex = 20 octets
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed : 64 caractères hex = 32 octets
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Étape 2 : Acquisition du contexte
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Retourne : height, generation_signature, base_target, block_hash
```

**Verrouillage :** `cs_main` acquis brièvement pendant l'acquisition du contexte et la vérification du portefeuille

#### Étape 3 : Validation du contexte
```cpp
// Vérification de hauteur
if (height != context.height) reject;

// Vérification du hachage de bloc
if (block_hash != context.block_hash) reject;

// Vérification de la signature de génération
if (submitted_gen_sig != context.generation_signature) reject;

// Vérification de la cible de base
if (base_target != context.base_target) reject;
```

#### Étape 4 : Vérification du portefeuille
```cpp
// Déterminer le signataire effectif (en considérant les assignations)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Vérifier dans chaque portefeuille chargé la clé privée du signataire effectif
// haveAccountKey() retourne Available, Locked ou Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Support des assignations :** Le propriétaire du plot peut assigner les droits de forge à une autre adresse. Le portefeuille doit avoir la clé pour le signataire effectif, pas nécessairement le propriétaire du plot. Un seul portefeuille disposant d'une clé disponible suffit ; un portefeuille verrouillé est signalé séparément afin que l'opérateur puisse le déverrouiller.

#### Étape 5 : Validation de la compression
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Étape 6 : Validation de la preuve
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 octets
    block_height,
    nonce,
    seed,                // 32 octets
    compression,
    &result             // Sortie : qualité
);
```

**Algorithme :**
1. Décoder la signature de génération depuis l'hex
2. Calculer la qualité au niveau de mise à l'échelle spécifié
3. Calculer la deadline brute = quality / base_target (aucune vérification de seuil)
4. Retourner la valeur de qualité brute

**Implémentation :** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Étape 7 : Calcul du Time Bending
```cpp
// Deadline brute ajustée à la difficulté (secondes)
uint64_t raw_deadline = quality / base_target;

// Deadline time-bendée (secondes), renvoyée au mineur dans poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Formule Time Bending :**
```
Y = scale * (X^(1/3))
où :
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Objectif :** Transforme la distribution exponentielle en Weibull (forme k=3). Les très bonnes solutions forgent plus tard (le réseau a le temps de scanner ses disques) et les solutions médiocres forgent plus tôt. Cela raccourcit les longs blocs tout en conservant la moyenne de 120 secondes.

**Implémentation :** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Étape 8 : Soumission au forgeur
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // seul indicateur d'obsolescence
    coinbase_outputs  // répartition optionnelle des paiements de pool (vide = sortie unique)
);
```

**Conception basée sur file d'attente :**
- Soumission ajoutée à la file (rejetée si la file est pleine — `MAX_QUEUE_SIZE` = 1000, erreur `"Submission queue is full, please try again later"`)
- Le RPC retourne immédiatement
- Le thread worker traite de manière asynchrone

**Implémentation :** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Traitement de la file de forge

**Architecture :**
- Thread worker unique persistant
- File de soumission FIFO
- État de forge protégé par `m_forging_mutex` (écrit par le thread worker, lu par le callback de forge défensive depuis la validation)
- `cs_main` pris seulement brièvement, jamais maintenu pendant une attente

**Boucle principale du thread Worker :**
```cpp
while (!shutdown) {
    // 1. Demande de forge défensive (priorité la plus haute)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Vérifier les soumissions en file
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Attendre la deadline ou une nouvelle soumission
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // se réveille au moins toutes les 30 secondes
    }
}
```

**Forge défensive :** Lorsqu'un bloc concurrent pour la même pointe arrive, la validation appelle `TryDefensiveForge()` via un callback enregistré. Si la solution locale a une meilleure qualité (plus basse), le worker forge immédiatement au lieu d'attendre sa deadline, et le bloc entrant est rejeté avec `"pocx-defensive-forge"`. Voir [Chapitre 5 : Synchronisation temporelle et sécurité](5-timing-security.md#mécanisme-de-forge-défensive).

**Logique ProcessSubmission :**
```
1. Obtenir un contexte frais : GetNewBlockContext(*chainman)

2. Vérification d'obsolescence (rejet silencieux) :
   - block_hash différent → rejeter (couvre hauteur, gen_sig et réorgs)

3. Calculer la deadline time-bendée :
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Comparaison de qualité (plus bas = meilleur) :
   - Si quality >= current_best pour la même pointe → rejeter

5. Mettre à jour l'état de forge :
   - Annuler la forge existante (si meilleure trouvée)
   - Stocker : account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Calculer : forge_time = tip_block_time + deadline
   - Stocker le hachage de pointe pour la détection de réorg
```

**Implémentation :** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Attente de deadline et forge de bloc

**WaitForDeadlineOrNewSubmission :**

**Conditions d'attente :**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Quand la deadline est atteinte - Validation du contexte frais :**
```
1. Obtenir le contexte actuel : GetNewBlockContext(*chainman)

2. Validation du hachage de pointe (couvre hauteur, gen_sig et réorgs) :
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Cas limite de cible de base :
   if (forging_base_target != current_base_target) {
       // Recalculer la deadline avec la nouvelle cible de base
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Attendre à nouveau
   }

4. Tout valide → ForgeBlock()
```

**Processus ForgeBlock :**

```
1. Déterminer le signataire effectif (support des assignations) :
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Créer le script coinbase :
   coinbase_script = P2WPKH(effective_signer);  // Paie le signataire effectif

3. Créer le modèle de bloc :
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Répartition optionnelle des paiements de pool :
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // le reste va au signataire effectif

5. Ajouter la preuve PoCX :
   block.pocxProof.account_id = plot_address;    // Adresse de plot originale
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Recalculer la racine merkle :
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Forge défensive uniquement : avancer nTime jusqu'à la deadline d'origine (avant la signature)

8. Signer le bloc (wallet->signPoCXBlock) :
   // Utiliser la clé du signataire effectif (peut être différent du propriétaire du plot)
   block.vchPubKey = effective_signer_pubkey;    // défini en premier, le hachage du bloc le couvre
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Soumettre à la chaîne :
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Gestion du résultat :
   if (accepted) {
       log_success();
       reset_forging_state();  // Prêt pour le prochain bloc
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implémentation :**
- Orchestration : `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Étapes 1-6 : `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Signature : `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Décisions de conception clés :**
- Le coinbase paie par défaut le signataire effectif (une seule sortie, respecte les assignations) ; une répartition optionnelle `coinbase_outputs` paie les sorties listées et envoie le reste au signataire effectif. La destination du coinbase n'est pas imposée par le consensus
- La preuve contient l'adresse de plot originale (pour la validation)
- Signature de la clé du signataire effectif (preuve de propriété)
- La création de modèle inclut automatiquement les transactions du mempool

---

## Validation des blocs

### Flux de validation des blocs entrants

Quand un bloc est reçu du réseau ou soumis localement, il passe par une validation en plusieurs étapes :

### Étape 1 : Validation d'en-tête (CheckBlockHeader)

**Validation sans contexte :**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Validation PoCX (quand ENABLE_POCX est défini, fCheckPOW activé et hauteur > 0) :**

1. **Validation de signature** : Vérifier la signature du bloc via `VerifyPoCXBlockCompactSignature()` (erreur : `"bad-pocx-sig"`)
2. **Vérification de la plage de compression** : Vérifier que `compression` se situe dans les bornes de `GetPoCXCompressionBounds()` (erreur : `"bad-pocx-compression"`)
3. **Preuve de capacité** : Validation complète de la preuve PoC via `ValidateProofOfCapacity()` (erreur : `"bad-pocx-proof"`)
4. **Correspondance de qualité** : La qualité soumise doit correspondre à la qualité calculée (erreur : `"bad-pocx-quality-mismatch"`)

Les étapes 3 et 4 sont ignorées lorsque `skip_pocx_proof` est activé, c'est-à-dire lorsque la preuve de l'en-tête a déjà été validée (validation par lots pendant la synchronisation des en-têtes, `src/pocx/consensus/batch_validation.cpp`). Sur regtest, une preuve synthétique déterministe est acceptée à leur place (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implémentation :** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Étape 2 : Validation de bloc (CheckBlock)

**Valide :**
- Exactitude de la racine merkle
- Validité des transactions
- Exigences coinbase
- Limites de taille de bloc
- Règles de consensus Bitcoin standard

**Implémentation :** `src/validation.cpp:CheckBlock()`

### Étape 3 : Validation d'en-tête contextuelle (ContextualCheckBlockHeader)

**Validation spécifique PoCX :**

```cpp
#ifdef ENABLE_POCX
    // Étape 1 : Valider la hauteur de bloc
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Étape 2 : Valider la signature de génération
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Étape 3 : Valider la cible de base
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Étape 4 : Horodatage pas trop loin dans le futur (MAX_FUTURE_BLOCK_TIME = 15 secondes)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Étape 5 : L'horodatage ne recule pas
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Étape 6 : Vérifier le timing de deadline (deadline time-bendée <= temps écoulé)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Étape 7 : Forge défensive (pas une règle de validité, le pair n'est pas pénalisé)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Étapes de validation :**
1. **Hauteur :** Doit être la hauteur précédente + 1
2. **Signature de génération :** Doit correspondre à la valeur calculée à partir du bloc précédent
3. **Cible de base :** Doit correspondre à la valeur pré-calculée à partir du bloc précédent
4. **Limite dans le futur :** Horodatage au plus 15 secondes en avance sur l'horloge locale
5. **Temps monotone :** Horodatage non antérieur à celui du bloc précédent
6. **Timing de deadline :** La deadline time-bendée doit être ≤ au temps écoulé
7. **Forge défensive :** Le bloc est refusé si le forgeur local détient une meilleure solution pour la même pointe (voir [Chapitre 5](5-timing-security.md#mécanisme-de-forge-défensive))

**Implémentation :** `src/validation.cpp:ContextualCheckBlockHeader()`

### Étape 4 : Connexion de bloc (ConnectBlock)

**Validation contextuelle complète :**

```cpp
#ifdef ENABLE_POCX
    // Validation de signature étendue avec support des assignations
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Validation de signature étendue :**
1. Effectuer la validation de signature basique
2. Extraire l'ID de compte depuis la pubkey récupérée
3. Obtenir le signataire effectif pour l'adresse de plot : `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Vérifier que le compte de la pubkey correspond au signataire effectif

**Logique d'assignation :**
```cpp
// Fonction pure : l'appelant résout l'assignation via
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) et la passe en argument
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Retourner le signataire assigné
    }

    return plotAddress;  // Pas d'assignation - le propriétaire du plot signe
}
```

**Implémentation :**
- Connexion : `src/validation.cpp:ConnectBlock()`
- Validation étendue : `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Logique d'assignation : `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Étape 5 : Activation de chaîne

**Flux ProcessNewBlock :**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Valider et stocker sur disque
    2. ActivateBestChain → Mettre à jour la pointe de chaîne si c'est la meilleure chaîne
    3. Notifier le réseau du nouveau bloc
```

**Implémentation :** `src/validation.cpp:ProcessNewBlock()`

### Résumé de validation

**Chemin de validation complet :**
```
Recevoir le bloc
    ↓
CheckBlockHeader (signature, compression, preuve PoC, correspondance de qualité)
    ↓
CheckBlock (transactions, merkle)
    ↓
ContextualCheckBlockHeader (hauteur, gen sig, cible de base, deadline)
    ↓
ConnectBlock (signature étendue avec assignations, transitions d'état)
    ↓
ActivateBestChain (gestion des réorgs, extension de chaîne)
    ↓
Propagation réseau
```

---

## Système d'assignation

### Aperçu

Les assignations permettent aux propriétaires de plots de déléguer les droits de forge à d'autres adresses tout en conservant la propriété du plot.

**Cas d'utilisation :**
- Minage en pool (les plots s'assignent à l'adresse du pool)
- Stockage à froid (clé de minage séparée de la propriété du plot)
- Minage multi-parties (infrastructure partagée)

### Architecture des assignations

**Conception OP_RETURN uniquement :**
- Assignations stockées dans des sorties OP_RETURN (pas d'UTXO)
- Pas d'exigences de dépense (pas de dust, pas de frais pour détenir)
- Suivies dans l'état étendu CCoinsViewCache
- Activées après une période de délai (par défaut : 30 blocs ; 4 sur regtest)

**États d'assignation :**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Aucune assignation n'existe
    ASSIGNING = 1,   // Assignation en attente d'activation (période de délai)
    ASSIGNED = 2,    // Assignation active, forge autorisée
    REVOKING = 3,    // Révocation en attente (période de délai, toujours active)
    REVOKED = 4      // Révocation terminée, assignation plus active
};
```

### Création d'assignations

**Format de transaction :**
```cpp
Transaction {
    inputs: [...]  // au moins une entrée P2WPKH provenant de l'adresse de plot (prouve la propriété)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // un seul push de 44 octets (ASSIGNMENT_MARKER)
    ]
}
```

**Règles de validation :**
1. L'entrée doit être signée par le propriétaire du plot (prouve la propriété) : une entrée P2WPKH provenant de l'adresse de plot, signée avec un SIGHASH_ALL simple
2. OP_RETURN contient des données d'assignation valides
3. Le plot doit être UNASSIGNED ou REVOKED
4. Pas d'assignations en attente dupliquées dans le mempool, et au plus une assignation par plot dans un bloc
5. Frais de transaction minimum payés

**Activation :**
- L'assignation devient ASSIGNING à la hauteur de confirmation
- Devient ASSIGNED après la période de délai (4 blocs regtest, 30 blocs mainnet)
- Le délai empêche les réassignations rapides pendant les courses de blocs

**Implémentation :** `src/pocx/assignments/opcodes.h`, validation dans ConnectBlock

### Révocation d'assignations

**Format de transaction :**
```cpp
Transaction {
    inputs: [...]  // au moins une entrée P2WPKH provenant de l'adresse de plot (prouve la propriété)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // un seul push de 24 octets (REVOCATION_MARKER)
    ]
}
```

**Règles de validation :**
1. Même preuve de propriété que pour les assignations
2. Le plot doit être ASSIGNED (erreur : `"cannot-revoke-inactive"`) ; une assignation encore dans son délai d'activation ne peut pas être révoquée
3. Au plus une révocation par plot dans un bloc, et pas dans le même bloc qu'une assignation pour ce plot

**Effet :**
- L'état passe à REVOKING
- Après `nForgingRevocationDelay` blocs (720 mainnet, 8 regtest), passe à REVOKED
- Le propriétaire du plot peut à nouveau forger une fois la révocation effective
- Peut créer une nouvelle assignation ensuite

### Validation d'assignation pendant le minage

**Détermination du signataire effectif :**
```cpp
// Dans la validation submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Dans la forge de bloc
coinbase_script = P2WPKH(effective_signer);  // La récompense va ici par défaut

// Dans la signature de bloc
signature = effective_signer_key.SignCompact(hash);  // Doit signer avec le signataire effectif
```

**Validation de bloc :**
```cpp
// Dans VerifyPoCXBlockCompactSignature (étendu)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Propriétés clés :**
- La preuve contient toujours l'adresse de plot originale
- La signature doit provenir du signataire effectif
- Le coinbase paie par défaut le signataire effectif (répartition optionnelle `coinbase_outputs`, le reste allant au signataire effectif ; non imposé par le consensus)
- La validation utilise l'état d'assignation à la hauteur du bloc

---

## Propagation réseau

### Annonce de bloc

**Protocole P2P Bitcoin standard :**
1. Bloc forgé soumis via `ProcessNewBlock()`
2. Bloc validé et ajouté à la chaîne
3. Notification réseau : `m_options.signals->BlockConnected()`
4. La couche P2P diffuse le bloc aux pairs

**Implémentation :** net_processing Bitcoin Core standard

### Relais de bloc

**Blocs compacts (BIP 152) :**
- Utilisés pour une propagation de bloc efficace
- Seuls les IDs de transaction sont envoyés initialement
- Les pairs demandent les transactions manquantes

**Relais de bloc complet :**
- Solution de secours quand les blocs compacts échouent
- Données de bloc complètes transmises

### Réorganisations de chaîne

**Gestion des réorgs :**
```cpp
// Dans le thread worker du forgeur
if (current_tip_hash != stored_tip_hash) {
    // Réorganisation de chaîne détectée
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Niveau blockchain :**
- Gestion standard des réorgs Bitcoin Core
- Meilleure chaîne déterminée par le chainwork
- Blocs déconnectés retournés au mempool

---

## Détails techniques

### Prévention des interblocages

**Pattern d'interblocage ABBA (Prévenu) :**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Solution :**
1. **submit_nonce :** `cs_main` pris brièvement deux fois, jamais maintenu pendant la validation de la preuve
   - `GetNewBlockContext()` gère le verrouillage en interne
   - Seconde acquisition brève pour la recherche de l'assignation
   - Toute la validation avant la soumission au forgeur

2. **Forgeur :** Architecture basée sur file d'attente
   - Thread worker unique (joint à l'arrêt)
   - Contexte frais à chaque accès
   - `cs_main` pris uniquement pour de brèves consultations de la pointe, jamais en détenant `cs_wallet`

3. **Vérifications de portefeuille :** Effectuées avant les opérations coûteuses
   - Rejet précoce si aucune clé disponible
   - Séparé de l'accès à l'état blockchain

### Optimisations de performance

**Validation en échec rapide :**
```
1. Vérifications de format (immédiat)
2. Validation de contexte (léger)
3. Vérification de portefeuille (local)
4. Validation de preuve (SIMD coûteux)
```

**Récupération de contexte unique :**
- Un seul appel `GetNewBlockContext()` par soumission
- Résultats mis en cache pour plusieurs vérifications
- Une acquisition brève supplémentaire de cs_main (recherche de l'assignation dans le RPC, temps de la pointe dans le forgeur)

**Efficacité de la file :**
- Structure de soumission légère
- Pas de base_target/deadline dans la file (recalculés frais)
- Empreinte mémoire minimale

### Gestion de l'obsolescence

**Conception de forgeur « naïf » :**
- Pas d'abonnements aux événements de l'interface de validation (le seul point d'accroche est le callback de forge défensive invoqué depuis la validation d'en-tête)
- Validation paresseuse quand nécessaire
- Rejets silencieux des soumissions obsolètes

**Avantages :**
- Architecture simple
- Pas de synchronisation complexe
- Robuste contre les cas limites

**Cas limites gérés :**
- Changements du hachage de pointe (nouveau bloc, nouvelle hauteur, nouvelle signature de génération) → rejeter
- Changements de cible de base → recalculer la deadline
- Réorgs → réinitialiser l'état de forge

### Détails cryptographiques

**Signature de génération :**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hachage de signature de bloc :**
```cpp
// Utilise HashWriter (double-SHA256) avec la sérialisation Bitcoin (chaînes préfixées par leur longueur)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Format de signature compacte :**
- 65 octets : [recovery_id][r][s]
- Permet la récupération de clé publique
- Utilisé pour l'efficacité d'espace

**ID de compte :**
- HASH160 de 20 octets de la clé publique compressée
- Même hachage de clé de 20 octets qu'un programme witness P2WPKH ; PoCX n'accepte que les adresses P2WPKH (bech32)

### Limitations connues

1. Pas de métriques de performance (taux de soumission, distributions de deadline)
2. Pas de catégorisation d'erreurs détaillée pour les mineurs
3. Interrogation limitée du statut du forgeur (deadline actuelle, profondeur de file)

---

## Références de code

**Implémentations principales :**
- Interface RPC : `src/pocx/rpc/mining.cpp`
- File de forge : `src/pocx/mining/scheduler.cpp`
- Validation de preuve : `src/pocx/consensus/proof.cpp`
- Validation de signature : `src/pocx/consensus/signature.cpp`
- Time Bending : `src/pocx/algorithms/time_bending.cpp`
- Validation de bloc : `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Logique d'assignation : `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Gestion de contexte : `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Structures de données :**
- Format de bloc : `src/primitives/block.h`
- Paramètres de consensus : `src/consensus/params.h`
- Suivi d'assignation : `src/coins.h` (extensions CCoinsViewCache)

---

## Annexe : Spécifications d'algorithmes

### Formule Time Bending

**Définition mathématique :**
```
raw_deadline = quality / base_target  (brut)

time_bended_deadline = scale * (raw_deadline)^(1/3)

où :
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implémentation :**
- Arithmétique en virgule fixe (format Q42)
- Calcul de racine cubique sur entiers uniquement
- Optimisé pour l'arithmétique 256 bits

### Calcul de qualité

**Processus :**
1. Dériver l'index du scoop (0–4095) à partir de la signature de génération et de la hauteur
2. Obtenir ce scoop du nonce au niveau de mise à l'échelle déclaré : un mineur le lit dans le plot, un validateur le régénère (XOR de 2^niveau nonces de base)
3. Hachage : `Shabal256Lite(scoop_data, generation_signature)`
4. Le résultat est la qualité (plus bas = meilleur)

**Mise à l'échelle :**
- Niveau X0 : Ligne de base POC2 (théorique)
- Niveau X1 : Ligne de base XOR-transpose
- Niveau Xn : 2^(n-1) × travail X1 intégré
- Mise à l'échelle plus élevée = plus de travail de génération de plot

### Ajustement de la cible de base

**Ajustement à chaque bloc :**
1. Calculer la moyenne mobile des cibles de base récentes
2. Calculer la durée réelle vs la durée cible pour la fenêtre glissante
3. Ajuster la cible de base proportionnellement
4. Limiter pour empêcher les oscillations extrêmes

**Formule :**
```
avg_base_target = moving_average(cibles de base récentes)

// Correction hybride : temps réel ajusté par les deadlines time-bendées
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target de chaque bloc de la fenêtre (sa deadline brute, non time-bendée)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% de prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // jamais plus facile que le genesis
new_base_target = max(new_base_target, 1)
```

Le bloc qui suit le genesis utilise la cible de base du genesis sans modification.

---

*Cette documentation reflète l'implémentation du consensus PoCX à la version v31.3.1-pocx (décembre 2026).*

---

[← Précédent : Format Plot](2-plot-format.md) | [📘 Table des matières](index.md) | [Suivant : Assignations de forge →](4-forging-assignments.md)
