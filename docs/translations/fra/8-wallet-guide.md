[← Précédent : Référence RPC](7-rpc-reference.md) | [📘 Table des matières](index.md)

---

# Chapitre 8 : Guide utilisateur du portefeuille et de l'interface graphique

Guide complet du portefeuille Qt Bitcoin-PoCX et de la gestion des assignations de forge.

---

## Table des matières

1. [Aperçu](#aperçu)
2. [Unités de devise](#unités-de-devise)
3. [Dialogue d'assignation de forge](#dialogue-dassignation-de-forge)
4. [Historique des transactions](#historique-des-transactions)
5. [Exigences d'adresse](#exigences-dadresse)
6. [Intégration du minage](#intégration-du-minage)
7. [Dépannage](#dépannage)
8. [Bonnes pratiques de sécurité](#bonnes-pratiques-de-sécurité)

---

## Aperçu

### Fonctionnalités du portefeuille Bitcoin-PoCX

Le portefeuille Qt Bitcoin-PoCX (`bitcoin-qt`) fournit :
- Fonctionnalités standard du portefeuille Bitcoin Core (envoi, réception, gestion des transactions)
- **Gestionnaire d'assignation de forge** : Interface graphique pour créer/révoquer les assignations de plot
- **Fonctionnalités de minage** : Les RPCs de minage et les assignations de forge sont toujours disponibles lorsque la compilation est faite avec `ENABLE_POCX=ON`
- **Historique des transactions** : Affichage des transactions d'assignation et de révocation

### Démarrage du portefeuille

**Nœud uniquement** (sans minage) :
```bash
./build/bin/bitcoin-qt
```

**Avec RPC** (pour les mineurs externes) :
```bash
./build/bin/bitcoin-qt -server
```

**Alternative en ligne de commande** :
```bash
./build/bin/bitcoind
```

### Exigences de minage

**Pour les opérations de minage** :
- Portefeuille avec adresses P2WPKH et clés privées
- Plotter externe (`pocx_plotter`) pour la génération de plot
- Mineur externe (`pocx_miner`) pour le minage

**Pour le minage en pool** :
- Créer une assignation de forge vers l'adresse du pool
- Portefeuille non requis sur le serveur du pool (le pool gère les clés)

---

## Unités de devise

### Affichage des unités

Bitcoin-PoCX utilise l'unité de devise **BTCX** (pas BTC) :

| Unité | Satoshis | Affichage |
|-------|----------|-----------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100000000 sat |

**Paramètres de l'interface** : Settings → Options… → Display → Unit to show amounts in (macOS : Preferences)

---

## Dialogue d'assignation de forge

### Accès au dialogue

**Onglet de la barre d'outils** : Icône de minage dans la barre d'outils principale (visible lorsque la compilation est faite avec `ENABLE_POCX=ON`)
**Taille de fenêtre** : 600×450 pixels

### Modes du dialogue

#### Mode 1 : Créer une assignation

**Objectif** : Déléguer les droits de forge à un pool ou une autre adresse tout en conservant la propriété du plot.

**Cas d'utilisation** :
- Minage en pool (assigner à l'adresse du pool)
- Stockage à froid (clé de minage séparée de la propriété du plot)
- Infrastructure partagée (déléguer à un portefeuille chaud)

**Exigences** :
- Adresse de plot (P2WPKH bech32, doit posséder la clé privée)
- Adresse de forge (P2WPKH bech32, différente de l'adresse de plot)
- Portefeuille déverrouillé (si chiffré)
- L'adresse de plot a des UTXOs confirmés

**Étapes** :
1. Sélectionner le mode "Create Assignment" (créer une assignation)
2. Choisir l'adresse de plot dans la liste déroulante ou entrer manuellement
3. Entrer l'adresse de forge (pool ou délégué)
4. Cliquer sur "Send Assignment" (envoyer l'assignation ; bouton activé quand les entrées sont valides)
5. Transaction diffusée immédiatement
6. Assignation active après `nForgingAssignmentDelay` blocs :
   - Mainnet/Testnet : 30 blocs (~1 heure)
   - Regtest : 4 blocs (~8 minutes à un espacement de 120s)

**Frais de transaction** : Fixés à 10× `minRelayFee` dans l'interface graphique ; les RPCs `create_assignment` / `revoke_assignment` acceptent un `fee_rate` optionnel

**Structure de transaction** :
- Entrée : UTXO de l'adresse de plot (prouve la propriété)
- Sortie OP_RETURN (script de 46 octets, charge utile de 44 octets) : marqueur `POCX` + plot_address + forging_address
- Sortie de change : Retourné au portefeuille

#### Mode 2 : Révoquer une assignation

**Objectif** : Annuler l'assignation de forge et retourner les droits au propriétaire du plot.

**Exigences** :
- Adresse de plot (doit posséder la clé privée)
- Portefeuille déverrouillé (si chiffré)
- L'adresse de plot a des UTXOs confirmés

**Étapes** :
1. Sélectionner le mode "Revoke Assignment" (révoquer l'assignation)
2. Choisir l'adresse de plot
3. Cliquer sur "Send Revocation" (envoyer la révocation)
4. Transaction diffusée immédiatement
5. Révocation effective après `nForgingRevocationDelay` blocs :
   - Mainnet/Testnet : 720 blocs (~24 heures)
   - Regtest : 8 blocs (~16 minutes à un espacement de 120s)

**Effet** :
- L'adresse de forge peut encore forger pendant la période de délai
- Le propriétaire du plot retrouve ses droits après que la révocation soit terminée
- Peut créer une nouvelle assignation ensuite

**Structure de transaction** :
- Entrée : UTXO de l'adresse de plot (prouve la propriété)
- Sortie OP_RETURN (script de 26 octets, charge utile de 24 octets) : marqueur `XCOP` + plot_address
- Sortie de change : Retourné au portefeuille

#### Mode 3 : Vérifier le statut d'assignation

**Objectif** : Interroger l'état d'assignation actuel pour n'importe quelle adresse de plot.

**Exigences** : Portefeuille chargé (lecture seule, ni clés privées ni déverrouillage nécessaires). Sans portefeuille, utiliser `bitcoin-cli get_assignment`.

**Étapes** :
1. Sélectionner le mode "Check Assignment Status" (vérifier le statut d'assignation)
2. Entrer l'adresse de plot
3. Cliquer sur "Check Status" (vérifier le statut)
4. La boîte de statut affiche l'état actuel avec les détails

**Indicateurs d'état** (code couleur) :

**Gris - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Orange - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Vert - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Rouge-orange - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Rouge - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Historique des transactions

### Affichage des transactions d'assignation

**Type** : "Assignment" (assignation)
**Icône** : Icône de minage (identique aux blocs minés)

**Colonne Adresse** : Adresse de plot (adresse dont les droits de forge sont assignés)
**Colonne Montant** : Frais de transaction (négatif, transaction sortante)
**Colonne Statut** : Nombre de confirmations (0-6+)

**Détails** (au clic) :
- ID de transaction
- Adresse de plot de l'assignation
- Adresse de forge de l'assignation (parsée depuis l'OP_RETURN)
- Hauteur d'activation de l'assignation ("Pending confirmation", en attente de confirmation, jusqu'à la confirmation)
- Frais de transaction
- Horodatage

### Affichage des transactions de révocation

**Type** : "Revocation" (révocation)
**Icône** : Icône de minage

**Colonne Adresse** : Adresse de plot
**Colonne Montant** : Frais de transaction (négatif)
**Colonne Statut** : Nombre de confirmations

**Détails** (au clic) :
- ID de transaction
- Adresse de plot de la révocation
- Hauteur effective de révocation
- Frais de transaction
- Horodatage

### Filtrage des transactions

**Filtres disponibles** :
- "All" (toutes ; par défaut, inclut assignations/révocations)
- Plage de dates
- Montant minimum
- Recherche par adresse
- Recherche par ID de transaction
- Recherche par libellé (si adresse libellée)

**Note** : Les transactions d'assignation/révocation apparaissent actuellement sous le filtre "All". Le filtre par type dédié n'est pas encore implémenté.

### Tri des transactions

**Ordre de tri** (par clé de tri de l'interface) :
- Envoyée (SendToAddress, SendToOther)
- Reçue (RecvWithAddress, RecvFromOther)
- Assignation (PoCXAssignment)
- Révocation (PoCXRevocation)
- Autre / Générée

---

## Exigences d'adresse

### P2WPKH (SegWit v0) uniquement

**Les opérations de forge nécessitent** :
- Adresses encodées bech32 (commençant par « pocx1q » mainnet, « tpocx1q » testnet, « rpocx1q » regtest)
- Format P2WPKH (Pay-to-Witness-Public-Key-Hash)
- Hachage de clé de 20 octets

**NON supporté** :
- P2PKH (legacy, commençant par « b » sur mainnet)
- P2SH (SegWit enveloppé, commençant par « d » sur mainnet)
- P2TR (Taproot, commençant par « pocx1p »)

**Justification** : Les signatures de bloc PoCX nécessitent le format witness v0 spécifique pour la validation de preuve.

### Filtrage de la liste déroulante d'adresses

**ComboBox d'adresse de plot** :
- Automatiquement peuplée avec les adresses de réception du portefeuille
- Filtre les adresses non-P2WPKH
- Affiche le format : "Label (address)" si libellée, sinon juste l'adresse
- Premier élément : "-- Enter custom address --" (entrer une adresse personnalisée) pour la saisie manuelle

**Saisie manuelle** :
- Valide le format à la saisie
- Doit être un P2WPKH bech32 valide
- Bouton désactivé si format invalide

### Messages d'erreur de validation

**Erreurs du dialogue** :
- "Plot address must be segwit v0 (bech32)" (l'adresse de plot doit être segwit v0, bech32)
- Une adresse de forge invalide désactive silencieusement le bouton Send
- "Invalid address format" (format d'adresse invalide)
- "No coins available at the plot address. Cannot prove ownership." (aucun coin disponible à l'adresse de plot ; impossible de prouver la propriété)
- "Cannot create transactions with watch-only wallet" (impossible de créer des transactions avec un portefeuille en lecture seule)
- "Wallet not available" (portefeuille non disponible)
- "Error: Please enter the wallet passphrase with walletpassphrase first." (depuis RPC)

---

## Intégration du minage

### Exigences de configuration

**Configuration du nœud** :
```bash
# bitcoin.conf
server=1
```

**Exigences du portefeuille** :
- Adresses P2WPKH pour la propriété du plot
- Clés privées pour le minage (ou adresse de forge si utilisation des assignations)
- UTXOs confirmés pour la création de transaction

**Outils externes** :
- `pocx_plotter` : Générer les fichiers plot
- `pocx_miner` : Scanner les plots et soumettre les nonces

### Flux de travail

#### Minage solo

1. **Générer les fichiers Plot** :
   ```bash
   pocx_plotter --account <plot_address_hash160> --seed <32_bytes> --nonces <count>
   ```

2. **Démarrer le nœud** avec RPC activé :
   ```bash
   bitcoin-qt -server
   ```

3. **Configurer le mineur** :
   - Pointer vers le point de terminaison RPC du nœud
   - Spécifier les répertoires de fichiers plot
   - Configurer l'ID de compte (depuis l'adresse de plot)

4. **Démarrer le minage** :
   ```bash
   pocx_miner --rpc-url http://localhost:8332 --plots /path/to/plots
   ```

5. **Surveiller** :
   - Le mineur appelle `get_mining_info` à chaque bloc
   - Scanne les plots pour la meilleure deadline
   - Appelle `submit_nonce` quand une solution est trouvée
   - Le nœud valide et forge le bloc automatiquement

#### Minage en pool

1. **Générer les fichiers Plot** (identique au minage solo)

2. **Créer l'assignation de forge** :
   - Ouvrir le dialogue d'assignation de forge
   - Sélectionner l'adresse de plot
   - Entrer l'adresse de forge du pool
   - Cliquer sur "Send Assignment"
   - Attendre le délai d'activation (30 blocs mainnet/testnet)

3. **Configurer le mineur** :
   - Pointer vers le point de terminaison du **pool** (pas le nœud local)
   - Le pool gère le `submit_nonce` vers la chaîne

4. **Fonctionnement du pool** :
   - Le portefeuille du pool a les clés privées de l'adresse de forge
   - Le pool valide les soumissions des mineurs
   - Le pool appelle `submit_nonce` vers la blockchain
   - Le pool distribue les récompenses selon la politique du pool

### Récompenses coinbase

**Sans assignation** :
- Le coinbase paie directement l'adresse du propriétaire du plot
- Vérifier le solde dans l'adresse de plot

**Avec assignation** :
- Le coinbase paie l'adresse de forge
- Le pool reçoit les récompenses
- Le mineur reçoit sa part du pool

**Calendrier des récompenses** :
- Initial : 10 BTCX par bloc
- Halving : Tous les 1050000 blocs (~4 ans)
- Calendrier : 10 → 5 → 2.5 → 1.25 → ...

---

## Dépannage

### Problèmes courants

#### "Cannot create transactions with watch-only wallet"

**Cause** : Le portefeuille a importé l'adresse sans clé privée
**Solution** :
- Importer la clé privée via le RPC `importdescriptors` (par ex. un descripteur `wpkh(<WIF>)`)
- Ou utiliser une autre adresse de plot possédée par le portefeuille

#### "Cannot create assignment: plot is in ... state"

**Cause** : Le plot n'est pas à l'état UNASSIGNED ou REVOKED
**Solution** :
1. Révoquer l'assignation existante
2. Attendre le délai de révocation (720 blocs mainnet/testnet, 8 blocs regtest)
3. Créer une nouvelle assignation

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

**Cause** : L'adresse n'est pas P2WPKH bech32
**Solution** :
- Utiliser des adresses commençant par « pocx1q » (mainnet) ou « tpocx1q » (testnet)
- Générer une nouvelle adresse si nécessaire : `getnewaddress "" "bech32"`

#### "min relay fee not met"

**Cause** : Congestion du mempool réseau ou frais trop bas pour le relais
**Solution** :
- Augmenter le paramètre de taux de frais
- Attendre que le mempool se vide

#### "ASSIGNING - Assignment pending activation"

**Cause** : Le délai d'activation n'est pas encore écoulé
**Solution** :
- Vérifier le statut : blocs restants jusqu'à l'activation
- Attendre que la période de délai soit terminée

#### "No coins available at the plot address"

**Cause** : L'adresse de plot n'a pas d'UTXOs confirmés
**Solution** :
1. Envoyer des fonds à l'adresse de plot
2. Attendre 1 confirmation
3. Réessayer la création d'assignation

### Étapes de débogage

1. **Vérifier le statut du portefeuille** :
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Vérifier la propriété de l'adresse** :
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Vérifier : "ismine": true, "solvable": true
   ```

3. **Vérifier le statut d'assignation** :
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Voir les transactions récentes** :
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Vérifier la synchronisation du nœud** :
   ```bash
   bitcoin-cli getblockchaininfo
   # Vérifier : blocks == headers (entièrement synchronisé)
   ```

---

## Bonnes pratiques de sécurité

### Sécurité de l'adresse de plot

**Gestion des clés** :
- Stocker les clés privées de l'adresse de plot de manière sécurisée
- Les transactions d'assignation prouvent la propriété via signature
- Seul le propriétaire du plot peut créer/révoquer les assignations

**Sauvegarde** :
- Sauvegarder le portefeuille régulièrement (`backupwallet`)
- Stocker wallet.dat dans un emplacement sécurisé

### Délégation de l'adresse de forge

**Modèle de sécurité** :
- L'adresse de forge reçoit les récompenses de bloc
- L'adresse de forge peut signer les blocs (minage)
- L'adresse de forge **ne peut pas** modifier ou révoquer l'assignation
- Le propriétaire du plot conserve le contrôle total

**Cas d'utilisation** :
- **Délégation de portefeuille chaud** : Clé de plot en stockage à froid, clé de forge dans un portefeuille chaud pour le minage
- **Minage en pool** : Déléguer au pool, conserver la propriété du plot
- **Infrastructure partagée** : Plusieurs mineurs, une adresse de forge

### Synchronisation de l'heure réseau

**Importance** :
- Le consensus PoCX nécessite une heure précise
- Une dérive d'horloge >10s déclenche un avertissement
- Une dérive d'horloge >15s empêche le minage

**Solution** :
- Garder l'horloge système synchronisée avec NTP
- Surveiller : `bitcoin-cli getnetworkinfo` pour les avertissements de décalage temporel
- Utiliser des serveurs NTP fiables

### Délais d'assignation

**Délai d'activation** (30 blocs mainnet/testnet) :
- Empêche la réassignation rapide pendant les forks de chaîne
- Permet au réseau d'atteindre le consensus
- Ne peut pas être contourné

**Délai de révocation** (720 blocs mainnet/testnet) :
- Fournit de la stabilité pour les pools de minage
- Empêche les attaques de « griefing » par assignation
- L'adresse de forge reste active pendant le délai

### Chiffrement du portefeuille

**Activer le chiffrement** :
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Déverrouiller pour les transactions** :
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Bonnes pratiques** :
- Utiliser une phrase secrète forte (20+ caractères)
- Ne pas stocker la phrase secrète en texte clair
- Verrouiller le portefeuille après avoir créé les assignations

---

## Références de code

**Dialogue d'assignation de forge** : `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
**Affichage des transactions** : `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
**Parsing des transactions** : `src/qt/transactionrecord.cpp`
**Intégration portefeuille** : `src/pocx/assignments/transactions.cpp`
**RPCs d'assignation** : `src/pocx/rpc/assignments_wallet.cpp`
**Interface principale** : `src/qt/bitcoingui.cpp`

---

## Références croisées

Chapitres connexes :
- [Chapitre 3 : Consensus et minage](3-consensus-and-mining.md) - Processus de minage
- [Chapitre 4 : Assignations de forge](4-forging-assignments.md) - Architecture d'assignation
- [Chapitre 6 : Paramètres réseau](6-network-parameters.md) - Valeurs de délai d'assignation
- [Chapitre 7 : Référence RPC](7-rpc-reference.md) - Détails des commandes RPC

---

[← Précédent : Référence RPC](7-rpc-reference.md) | [📘 Table des matières](index.md)
