[← 前へ: ネットワークパラメータ](6-network-parameters.md) | [目次](index.md) | [次へ: ウォレットガイド →](8-wallet-guide.md)

---

# 第7章: RPCインターフェースリファレンス

マイニングRPC、割り当て管理、および変更されたブロックチェーンRPCを含む、Bitcoin-PoCX RPCコマンドの完全なリファレンス。

---

## 目次

1. [設定](#設定)
2. [PoCXマイニングRPC](#pocxマイニングrpc)
3. [割り当てRPC](#割り当てrpc)
4. [変更されたブロックチェーンRPC](#変更されたブロックチェーンrpc)
5. [無効化および制限されたRPC](#無効化および制限されたrpc)
6. [統合例](#統合例)
7. [エラー処理](#エラー処理)

---

## 設定

### マイニングRPC

`get_mining_info`は`ENABLE_POCX=ON`でコンパイルされていれば常に利用可能です。`submit_nonce`はさらにウォレット有効ビルド（`ENABLE_WALLET`）を必要とします。標準のRPC認証が必要です。`submit_nonce`を制限するのは送信キュー（1000エントリ）のみです。キューが満杯の場合、呼び出しは失敗するため、マイナーは再試行する必要があります。

**実装**: `src/pocx/rpc/mining.cpp`

---

## PoCXマイニングRPC

### get_mining_info

**カテゴリ**: mining

**ウォレット必須**: いいえ

**目的**: 外部マイナーがプロットファイルをスキャンしてデッドラインを計算するために必要な現在のマイニングパラメータを返す。

**パラメータ**: なし

**戻り値**:
```jsonc
{
  "blocks": 12344,                           // 数値、現在のブロック高さ
  "currentblockweight": 4000,                // 数値、オプション（最後に組み立てられたブロック）
  "currentblocktx": 0,                       // 数値、オプション（最後に組み立てられたブロック）
  "pooledtx": 3,                             // 数値、mempoolトランザクション数
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // ネットワーク名
  "signet_challenge": "5121...",             // 16進数、signetのみ
  "generation_signature": "abc123...",       // 16進数、64文字
  "base_target": 36650387592,                // 数値
  "height": 12345,                           // 数値、次のブロック高さ
  "block_hash": "def456...",                 // 16進数、現在のチェーンティップ
  "target_quality": 18446744073709551615,    // uint64_max（すべての解を受け入れ）
  "minimum_compression_level": 1,            // 数値
  "target_compression_level": 2,             // 数値
  "warnings": []                             // 文字列の配列（ネットワークおよびブロックチェーンの警告）
}
```

**フィールド説明**:
- `blocks`、`currentblockweight`、`currentblocktx`、`pooledtx`、`blockmintxfee`、`chain`、`signet_challenge`、`warnings`: Bitcoin Coreの`getmininginfo`と同じ一般的なノードフィールド
- `generation_signature`: このブロック高さの決定論的マイニングエントロピー
- `base_target`: 現在の難易度（高い = 簡単）
- `height`: マイナーがターゲットとするブロック高さ
- `block_hash`: 現在のチェーンティップ（マイニング対象ブロックの親）のハッシュ。変更せずに`submit_nonce`に渡す必要があり、不一致の場合は陳腐化したものとして拒否される
- `target_quality`: 品質しきい値（現在uint64_max、フィルタリングなし）
- `minimum_compression_level`: 受け入れられる最小スケーリングレベル
- `target_compression_level`: 推奨スケーリングレベル

**エラーコード**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: ノードがブロックをインポート中または再インデックス中（通常のネットワーク同期中には発生しない）

**例**:
```bash
bitcoin-cli get_mining_info
```

**実装**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**カテゴリ**: mining

**ウォレット必須**: はい（秘密鍵用）

**目的**: PoCXマイニング解を送信。証明を検証し、タイムベンドされたフォージング用にキューに入れ、予定時刻に自動的にブロックを作成。

**パラメータ**:
1. `block_hash`（文字列16進数、必須）- 現在のチェーンティップのハッシュ（`get_mining_info`の`block_hash`）
2. `height`（数値、必須）- マイニング対象ブロックの高さ（`get_mining_info`の`height`）
3. `generation_signature`（文字列16進数、必須）- 生成署名（64文字）
4. `base_target`（数値、必須）- このブロックのベースターゲット
5. `account_id`（文字列16進数、必須）- アカウントID（正確に16進40文字 = 20バイト。アドレスは受け付けられない）
6. `seed`（文字列16進数、必須）- プロットシード（16進64文字 = 32バイト）
7. `nonce`（数値、必須）- マイニングノンス
8. `compression`（数値、必須）- プロットのスケーリングレベル。`get_mining_info`の`minimum_compression_level`..`target_compression_level`の範囲内であること（現在は1-2）
9. `raw_quality`（数値、必須）- マイナーが計算した品質（参考値。ノードが再計算する）
10. `coinbase_outputs`（配列、オプション）- プール支払い分割 `[{"address": "...", "amount_sat": n}, ...]`。残額（未割り当ての報酬とすべての手数料）は実効署名者へ。省略時 = 実効署名者への単一出力

**戻り値**（成功時）:
```jsonc
{
  "raw_quality": 120,       // 証明検証からの生の品質
  "poc_time": 45            // タイムベンドされたフォージ時間（秒）
}
```

`accepted`フィールドはありません。拒否時、RPCはJSONオブジェクトを返さ**ず**、`JSONRPCError`をスローします（下記のエラーコードを参照）。

**検証ステップ**:
1. **フォーマット検証**（高速失敗）:
   - アカウントID: 正確に16進40文字
   - シード: 正確に16進64文字
2. **コンテキスト検証**:
   - ブロックハッシュは現在のティップと一致必須
   - 高さは現在のティップ + 1と一致必須
   - 生成署名は現在のものと一致必須
   - ベースターゲットは現在のものと一致必須
3. **ウォレット検証**:
   - 実効署名者を決定（アクティブな割り当てをチェック）
   - ウォレットが実効署名者の秘密鍵を持っていることを確認
4. **証明検証**（高コスト）:
   - 圧縮境界でPoCX証明を検証
   - 生の品質を計算
5. **スケジューラ送信**:
   - タイムベンドされたフォージング用にノンスをキューに入れる
   - ブロックはforge_timeに自動的に作成される

**エラーコード**（`JSONRPCError`としてスロー）:
- `RPC_INVALID_PARAMETER`: 無効なフォーマット（account_id、seed）、高さ不一致（`"Invalid height: expected X, got Y"`）、[最小, ターゲット]の範囲外の圧縮レベル、または不正な形式の`coinbase_outputs`エントリ
- `RPC_VERIFY_REJECTED`: ブロックハッシュ不一致、生成署名不一致、ベースターゲット不一致、または証明検証失敗
- `RPC_INVALID_ADDRESS_OR_KEY`: 実効署名者の秘密鍵なし、または`coinbase_outputs`内の無効なアドレス
- `RPC_TYPE_ERROR`: `coinbase_outputs`内の`amount_sat`が範囲外
- `RPC_WALLET_UNLOCK_NEEDED`: 実効署名者の鍵を保持するウォレットがロックされている（`walletpassphrase`でロック解除）
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: 送信キューが満杯
- `RPC_INTERNAL_ERROR`: PoCXスケジューラ初期化失敗

**証明検証エラーコード**（`RPC_VERIFY_REJECTED`エラーのメッセージ`PoCX validation failed: ...`内の`error_code`。`-2`、`-107`、`-108`はブロック検証でのみ発生し、`submit_nonce`からは返されない）:
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**例**:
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

**注意**:
- 送信は非同期 - RPCは即座に返り、ブロックは後でフォージされる
- タイムベンディングは良い解を遅らせてネットワーク全体のプロットスキャンを可能に
- 割り当てシステム: プロットが割り当てられている場合、ウォレットはフォージングアドレスの鍵を持っている必要
- 圧縮境界はブロック高さに基づいて動的に調整

**実装**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## 割り当てRPC

### get_assignment

**カテゴリ**: mining

**ウォレット必須**: いいえ

**目的**: プロットアドレスのフォージング割り当てステータスをクエリ。読み取り専用、ウォレット不要。

**パラメータ**:
1. `plot_address`（文字列、必須）- プロットアドレス（bech32 P2WPKH形式）
2. `height`（数値、オプション）- クエリするブロック高さ（デフォルト: 現在のティップ）

**戻り値**（割り当てなし）:
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**戻り値**（アクティブな割り当て）:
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

**戻り値**（取り消し中）:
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

**戻り値**（mempool内の保留中の操作、上記のいずれにも追加される）:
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

`pending`は、`height`が指定されず、かつmempoolにそのプロットの未確認の割り当てまたは取り消しがある場合にのみ現れます。`type`は`"assignment"`または`"revocation"`で、`forging_address`は割り当ての場合にのみ存在します。他のすべてのフィールドは確認済みのビューのままです。

**割り当て状態**:
- `UNASSIGNED`: 割り当てなし
- `ASSIGNING`: 割り当てtx確認済み、アクティベーション遅延進行中
- `ASSIGNED`: 割り当てアクティブ、フォージング権限委譲済み
- `REVOKING`: 取り消しtx確認済み、遅延経過まで有効
- `REVOKED`: 取り消し完了、フォージング権限がプロット所有者に戻る

**エラーコード**:
- `RPC_INVALID_ADDRESS_OR_KEY`: 無効なアドレスまたはP2WPKH（bech32）でない

**例**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**実装**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**カテゴリ**: wallet

**ウォレット必須**: はい（ロードおよびアンロック必須）

**目的**: フォージング権限を別のアドレス（例: マイニングプール）に委譲するフォージング割り当てトランザクションを作成。

**パラメータ**:
1. `plot_address`（文字列、必須）- プロット所有者アドレス（秘密鍵を所有必須、P2WPKH bech32）
2. `forging_address`（文字列、必須）- フォージング権限を割り当てるアドレス（P2WPKH bech32）
3. `fee_rate`（数値、オプション）- BTCX/kvBでの手数料率（デフォルト: `0` → ウォレットの標準最小手数料見積もり; 10× minRelayFeeのデフォルトはQt GUIダイアログにのみ適用され、このRPCには適用されない）

**戻り値**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**要件**:
- ウォレットがロードされアンロックされていること
- plot_addressの秘密鍵がウォレットにあること
- 両方のアドレスがP2WPKH（bech32形式: pocx1q... メインネット、tpocx1q... テストネット）であること
- プロットアドレスに確認済みUTXOがあること（所有権の証明）
- プロットがUNASSIGNEDまたはREVOKEDであること（ASSIGNING、ASSIGNED、REVOKINGのプロットは拒否される。先に取り消して取り消し遅延を待つこと）

**トランザクション構造**:
- 入力: プロットアドレスからのUTXO（所有権を証明）
- 出力: OP_RETURNスクリプト（46バイト）= `OP_RETURN`オペコード + 1バイトのプッシュ長 + 44バイトのデータペイロード（`POCX`マーカー 4 + plot_address 20 + forging_address 20）
- 出力: お釣りはウォレットに戻る

**アクティベーション**:
- 割り当ては確認時にASSIGNINGになる
- `nForgingAssignmentDelay`ブロック後にASSIGNEDになる
- 遅延はチェーンフォーク中の急速な再割り当てを防止

**エラーコード**:
- `RPC_WALLET_NOT_FOUND`: ウォレット利用不可
- `RPC_WALLET_UNLOCK_NEEDED`: ウォレットが暗号化されロック中
- `RPC_WALLET_ERROR`: トランザクション作成失敗（P2WPKHでないアドレス、プロットアドレスにコインなし、資金不足、手数料見積もり、署名）
- `RPC_TRANSACTION_REJECTED`: ローカルのmempoolがトランザクションを拒否（例: `plot-not-available-for-assignment`、`assignment-conflict`）。ウォレットはそれを放棄するため、プロットのコインは再び支出可能になる

`-walletbroadcast=0`の場合、トランザクションはウォレットに記録されるだけで送信されず、mempoolチェックも行われません。

**例**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**実装**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**カテゴリ**: wallet

**ウォレット必須**: はい（ロードおよびアンロック必須）

**目的**: 既存のフォージング割り当てを取り消し、フォージング権限をプロット所有者に戻す。

**パラメータ**:
1. `plot_address`（文字列、必須）- プロットアドレス（秘密鍵を所有必須、P2WPKH bech32）
2. `fee_rate`（数値、オプション）- BTCX/kvBでの手数料率（デフォルト: `0` → ウォレットの標準最小手数料見積もり; 10× minRelayFeeのデフォルトはQt GUIダイアログにのみ適用され、このRPCには適用されない）

**戻り値**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**要件**:
- ウォレットがロードされアンロックされていること
- plot_addressの秘密鍵がウォレットにあること
- プロットアドレスがP2WPKH（bech32形式）であること
- プロットアドレスに確認済みUTXOがあること

**トランザクション構造**:
- 入力: プロットアドレスからのUTXO（所有権を証明）
- 出力: OP_RETURNスクリプト（26バイト）= `OP_RETURN`オペコード + 1バイトのプッシュ長 + 24バイトのデータペイロード（`XCOP`マーカー 4 + plot_address 20）
- 出力: お釣りはウォレットに戻る

**効果**:
- 取り消しが確認されると状態はREVOKINGに遷移（それまで`get_assignment`は`pending`として報告）
- フォージングアドレスは遅延期間中もフォージ可能
- `nForgingRevocationDelay`ブロック後にREVOKEDになる
- プロット所有者は取り消し有効後にフォージ可能
- 取り消し完了後に新しい割り当てを作成可能

**エラーコード**:
- `RPC_WALLET_NOT_FOUND`: ウォレット利用不可
- `RPC_WALLET_UNLOCK_NEEDED`: ウォレットが暗号化されロック中
- `RPC_WALLET_ERROR`: トランザクション作成失敗（P2WPKHでないアドレス、プロットアドレスにコインなし、資金不足、手数料見積もり、署名）
- `RPC_TRANSACTION_REJECTED`: ローカルのmempoolがトランザクションを拒否（例: `cannot-revoke-inactive`、`revocation-conflict`）。ウォレットはそれを放棄するため、プロットのコインは再び支出可能になる

`-walletbroadcast=0`の場合、トランザクションはウォレットに記録されるだけで送信されず、mempoolチェックも行われません。

**例**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**注意**:
- 取り消せるのはASSIGNED状態のプロットのみ。他の状態では呼び出しは`RPC_TRANSACTION_REJECTED`で失敗し、トランザクションは放棄される
- 一度送信した取り消しはキャンセル不可

**実装**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## 変更されたブロックチェーンRPC

### getdifficulty

**PoCX変更点**:
- **計算**: `reference_base_target / current_base_target`
- **参照**: 1 TiBネットワーク容量（base_target = 36650387592）
- **解釈**: 推定ネットワークストレージ容量（TiB単位）
  - 例: `1.0` = 約1 TiB
  - 例: `1024.0` = 約1 PiB
- **PoWとの違い**: ハッシュパワーではなく容量を表す

**例**:
```bash
bitcoin-cli getdifficulty
# 戻り値: 2048.5（ネットワーク約2 PiB）
```

**実装**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX追加フィールド**:
- `time_since_last_block`（数値）- 前のブロックからの秒数（mediantimeと並んで追加）
- `poc_time`（数値）- タイムベンドされたフォージ時間（秒）
- `base_target`（数値）- PoCX難易度ベースターゲット
- `generation_signature`（文字列16進数）- 生成署名
- `pocx_proof`（オブジェクト）:
  - `account_id`（文字列）- bech32アドレスとしてのプロットアカウント
  - `seed`（文字列16進数）- プロットシード（32バイト）
  - `nonce`（数値）- マイニングノンス
  - `compression`（数値）- 使用されたスケーリングレベル
  - `quality`（数値）- 主張された品質値
- `pubkey`（文字列16進数）- ブロック署名者の公開鍵（33バイト）
- `signer_address`（文字列、オプション）- ブロック署名者のアドレス（pubkeyが有効な場合のみ存在）
- `signature`（文字列16進数）- ブロック署名（65バイト）

**PoCX削除フィールド**:
- `nonce`、`bits`、`target` - 削除（PoW固有。`mediantime`は保持される）

**例**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**実装**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX変更点**: getblockheaderと同じ、さらに完全なトランザクションデータ

**例**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # tx詳細付きverbose
```

**実装**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX追加フィールド**:
- `base_target`（数値）- 現在のベースターゲット
- `generation_signature`（文字列16進数）- 現在の生成署名

**PoCX変更フィールド**:
- `difficulty` - PoCX計算を使用（容量ベース）

**PoCX削除フィールド**:
- `bits`、`target` - 削除（PoW固有。`mediantime`は保持される）

**例**:
```bash
bitcoin-cli getblockchaininfo
```

**実装**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX追加フィールド**（chainstateごと）:
- `base_target`（数値）- PoCX難易度ベースターゲット
- `generation_signature`（文字列16進数）- PoCX生成署名

**PoCX削除フィールド**:
- `bits`、`target` - 削除（PoW固有）

**実装**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX追加フィールド**:
- `pocx_type`（文字列、オプション）- トランザクションがPoCX OP_RETURNマーカーを持つ場合は`assignment`または`revocation`。それ以外の場合は存在しない

**実装**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX追加フィールド**:
- `generation_signature`（文字列16進数）- プールマイニング用
- `base_target`（数値）- プールマイニング用

**PoCX削除フィールド**:
- `target` - 削除（`base_target`に置き換え）
- `noncerange` - 削除（PoW固有）
- `bits` - 削除（PoW固有）

**注意**:
- ブロック構築用の完全なトランザクションデータを含む
- プールサーバーの連携マイニングに使用

**例**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**実装**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX変更点**:
- 送信されたブロックに署名がない場合、ノードは実効署名者のウォレット鍵でその場で署名する（その鍵を保持するウォレットがロードされ、アンロックされている必要がある）
- すでに署名されているブロックはそのまま処理される
- ブロックに署名できない場合は`RPC_INVALID_ADDRESS_OR_KEY`がスローされる

**実装**: `src/rpc/mining.cpp`

---

## 無効化および制限されたRPC

以下のPoW固有RPCはPoCXモードで無効化または制限されています:

### getnetworkhashps
- **理由**: ハッシュレートは容量証明に適用されない
- **代替**: ネットワーク容量推定には`getdifficulty`を使用

### getmininginfo
- **理由**: PoW固有情報を返す
- **代替**: `get_mining_info`（PoCX固有）を使用

### generate, generatetoaddress, generatetodescriptor, generateblock
- **ステータス**: 隠しコマンドとして利用可能（`generatetoaddress`、`generatetodescriptor`、`generateblock`はテスト用にregtestで機能。`generate`はBitcoin Coreと同様、常に`RPC_METHOD_NOT_FOUND`を返すスタブ）
- **注意**: regtestでは、これらのコマンドは組み込みのregtestアカウントで署名された決定論的な合成証明でブロックをフォージする。プロットファイルもウォレットも関与しない。mocktimeが設定されている場合（`-mocktime` / `setmocktime`）、クロックはフォージ時刻まで進められる。それ以外の場合、デッドラインが経過するまで呼び出しは"block not yet forgeable"で失敗する。[Rebuilding Regtest](../../rebuilding-regtest.md)を参照
- **本番環境**: 外部プロッター + マイナー + `submit_nonce`を使用

**実装**: `src/rpc/mining.cpp`

---

## 統合例

### 外部マイナー統合

**基本マイニングループ**:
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

# マイニングループ
while True:
    # 1. マイニングパラメータを取得
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. プロットファイルをスキャン（外部実装）
    best_nonce = scan_plots(gen_sig, height)

    # 3. 最良の解を送信（拒否時はrpc_callがRuntimeErrorを送出）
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

    # 4. 次のブロックを待機
    time.sleep(10)  # ポーリング間隔
```

---

### プール統合パターン

**プールサーバーワークフロー**:
1. マイナーがプールアドレスへのフォージング割り当てを作成
2. プールはフォージングアドレスの鍵を持つウォレットを実行
3. プールが`get_mining_info`を呼び出しマイナーに配布
4. マイナーはプール経由で解を送信（チェーンに直接ではなく）
5. プールが検証して自分の鍵で`submit_nonce`を呼び出す
6. プールがポリシーに従って報酬を分配

**割り当て管理**:
```bash
# マイナーが割り当てを作成（マイナーのウォレットから）
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# アクティベーションを待機（メインネット30ブロック）

# プールが割り当てステータスを確認
bitcoin-cli get_assignment "pocx1qminer_plot..."

# プールがこのプロットのノンスを送信可能に
# （プールウォレットはpocx1qpool...の秘密鍵を持っている必要）
```

---

### ブロックエクスプローラクエリ

**PoCXブロックデータのクエリ**:
```bash
# 最新ブロックを取得
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# PoCX証明付きブロック詳細を取得
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# PoCX固有フィールドを抽出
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

**割り当てトランザクションの検出**:
```bash
# トランザクションからOP_RETURNをスキャン
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# 割り当てマーカーをチェック（POCX = 0x504f4358）
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## エラー処理

### 一般的なエラーパターン

**高さ不一致**（`RPC_INVALID_PARAMETER`、コード -8 をスロー）:
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**解決策**: マイニング情報を再取得、チェーンが進行した

**生成署名不一致**（`RPC_VERIFY_REJECTED`、コード -26 をスロー）:
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**解決策**: マイニング情報を再取得、新しいブロックが到着した

**秘密鍵なし**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**解決策**: プロットまたはフォージングアドレスの鍵をインポート

**割り当てアクティベーション保留中**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**解決策**: アクティベーション遅延が経過するまで待機

---

## コード参照

- **マイニングRPC**: `src/pocx/rpc/mining.cpp`
- **割り当てRPC**: `src/pocx/rpc/assignments.cpp`、`src/pocx/rpc/assignments_wallet.cpp`
- **ブロックチェーンRPC**: `src/rpc/blockchain.cpp`
- **証明検証**: `src/pocx/consensus/proof.cpp`、`src/pocx/consensus/signature.cpp`
- **割り当て状態**: `src/pocx/assignments/assignment_state.cpp`
- **トランザクション作成**: `src/pocx/assignments/transactions.cpp`

---

## 相互参照

関連章:
- [第3章: コンセンサスとマイニング](3-consensus-and-mining.md) - マイニングプロセスの詳細
- [第4章: フォージング割り当て](4-forging-assignments.md) - 割り当てシステムアーキテクチャ
- [第6章: ネットワークパラメータ](6-network-parameters.md) - 割り当て遅延値
- [第8章: ウォレットガイド](8-wallet-guide.md) - 割り当て管理のGUI

---

[← 前へ: ネットワークパラメータ](6-network-parameters.md) | [目次](index.md) | [次へ: ウォレットガイド →](8-wallet-guide.md)
