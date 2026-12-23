[← 前へ: RPCリファレンス](7-rpc-reference.md) | [目次](index.md)

---

# 第8章: ウォレットとGUIユーザーガイド

Bitcoin-PoCX Qtウォレットとフォージング割り当て管理の完全ガイド。

---

## 目次

1. [概要](#概要)
2. [通貨単位](#通貨単位)
3. [フォージング割り当てダイアログ](#フォージング割り当てダイアログ)
4. [トランザクション履歴](#トランザクション履歴)
5. [アドレス要件](#アドレス要件)
6. [マイニング統合](#マイニング統合)
7. [トラブルシューティング](#トラブルシューティング)
8. [セキュリティベストプラクティス](#セキュリティベストプラクティス)

---

## 概要

### Bitcoin-PoCXウォレット機能

Bitcoin-PoCX Qtウォレット（`bitcoin-qt`）は以下を提供します:
- 標準Bitcoin Coreウォレット機能（送金、受取、トランザクション管理）
- **フォージング割り当てマネージャー**: プロット割り当ての作成/取り消し用GUI
- **マイニング機能**: マイニングRPCとフォージング割り当ては、`ENABLE_POCX=ON`でコンパイルされていれば常に利用可能
- **トランザクション履歴**: 割り当ておよび取り消しトランザクションの表示

### ウォレットの起動

**ノードのみ**（マイニングなし）:
```bash
./build/bin/bitcoin-qt
```

**RPCあり**（外部マイナー用）:
```bash
./build/bin/bitcoin-qt -server
```

**コマンドライン代替**:
```bash
./build/bin/bitcoind
```

### マイニング要件

**マイニング操作用**:
- P2WPKHアドレスと秘密鍵を持つウォレット
- プロット生成用の外部プロッター（`pocx_plotter`）
- マイニング用の外部マイナー（`pocx_miner`）

**プールマイニング用**:
- プールアドレスへのフォージング割り当てを作成
- マイニングマシンにウォレットは不要。プールのノードがウォレット内にフォージング鍵を保持する

---

## 通貨単位

### 単位表示

Bitcoin-PoCXは通貨単位**BTCX**を使用（BTCではなく）:

| 単位 | サトシ | 1 BTCXの表示 |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI設定**: Settings → Options… → Display → Unit to show amounts in（macOS: Preferences）

---

## フォージング割り当てダイアログ

### ダイアログへのアクセス

- **ツールバータブ**: メインツールバーの"Forging Assignment"（`ENABLE_POCX=ON`でコンパイルされている場合に表示）。先にウォレットがロードされている必要がある: 初回起動時は"Create a new wallet"をクリックし、次にReceiveでアドレスタイプ"Bech32 (SegWit)"のプロットアドレスを作成する。
- **ウィンドウサイズ**: 600×450ピクセル

### ダイアログモード

#### モード1: 割り当ての作成

**目的**: プロット所有権を維持しながらフォージング権限をプールまたは別のアドレスに委譲。

**ユースケース**:
- プールマイニング（プールアドレスに割り当て）
- コールドストレージ（マイニング鍵をプロット所有権から分離）
- 共有インフラストラクチャ（ホットウォレットに委譲）

**要件**:
- プロットアドレス（P2WPKH bech32、秘密鍵を所有必須）
- フォージングアドレス（P2WPKH bech32、プロットアドレスと異なる必要）
- ウォレットがアンロック済み（暗号化されている場合）。ダイアログはパスフレーズの入力を求めない: 先にWindow → Consoleで`walletpassphrase "your_passphrase" 300`を実行してアンロックする
- プロットアドレスに確認済みUTXOがある

**手順**:
1. 「Create Assignment」（割り当ての作成）モードを選択
2. ドロップダウンからプロットアドレスを選択するか手動入力
3. フォージングアドレス（プールまたは委譲先）を入力
4. 「Send Assignment」（割り当てを送信）をクリック（モードが選択されるまでのラベルは「Send Transaction」。入力が有効な場合に有効になる）
5. トランザクションは即座にブロードキャスト
6. `nForgingAssignmentDelay`ブロック後に割り当てがアクティブに:
   - メインネット/テストネット: 30ブロック（約1時間）
   - Regtest: 4ブロック（120秒間隔で約8分）

**トランザクション手数料**: GUIでは10× `minRelayFee`に固定。`create_assignment` / `revoke_assignment` RPCはオプションの`fee_rate`を受け付ける

**トランザクション構造**:
- 入力: プロットアドレスからのUTXO（所有権を証明）
- OP_RETURN出力（46バイトスクリプト、44バイトデータペイロード）: `POCX`マーカー + plot_address + forging_address
- お釣り出力: ウォレットに戻る

#### モード2: 割り当ての取り消し

**目的**: フォージング割り当てをキャンセルし、権限をプロット所有者に戻す。

**要件**:
- プロットアドレス（秘密鍵を所有必須）
- プロットがASSIGNED状態であること（ASSIGNINGのプロットはアクティブになるまで取り消せない。それ以外の場合: "Cannot revoke assignment: plot is in ... state"）
- ウォレットがアンロック済み（暗号化されている場合）。アンロック方法はモード1の説明を参照
- プロットアドレスに確認済みUTXOがある

**手順**:
1. 「Revoke Assignment」（割り当ての取り消し）モードを選択
2. プロットアドレスを選択
3. 「Send Revocation」（取り消しを送信）をクリック
4. トランザクションは即座にブロードキャスト
5. `nForgingRevocationDelay`ブロック後に取り消しが有効に:
   - メインネット/テストネット: 720ブロック（約24時間）
   - Regtest: 8ブロック（120秒間隔で約16分）

**効果**:
- フォージングアドレスは遅延期間中もフォージ可能
- プロット所有者は取り消し完了後に権限を回復
- その後新しい割り当てを作成可能

**トランザクション構造**:
- 入力: プロットアドレスからのUTXO（所有権を証明）
- OP_RETURN出力（26バイトスクリプト、24バイトデータペイロード）: `XCOP`マーカー + plot_address
- お釣り出力: ウォレットに戻る

#### モード3: 割り当てステータスの確認

**目的**: 任意のプロットアドレスの現在の割り当て状態をクエリ。

**要件**: ロード済みのウォレット（読み取り専用、秘密鍵やアンロックは不要）。ウォレットがない場合は`bitcoin-cli get_assignment`を使用。

**手順**:
1. 「Check Assignment Status」（割り当てステータスの確認）モードを選択
2. プロットアドレスを入力
3. 「Check Status」（ステータスを確認）をクリック
4. ステータスボックスに詳細付きの現在の状態を表示

**状態インジケーター**（色分け）:

**グレー - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**オレンジ - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**グリーン - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**レッドオレンジ - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**レッド - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## トランザクション履歴

### 割り当てトランザクション表示

- **タイプ**: "Assignment"
- **アイコン**: マイニングアイコン（マイニングブロックと同じ）
- **アドレス列**: プロットアドレス（フォージング権限が割り当てられているアドレス）
- **金額列**: トランザクション手数料（マイナス、送信トランザクション）
- **ステータス列**: 確認数（0-6+）

**詳細**（クリック時）:
- トランザクションID
- 割り当てのプロットアドレス
- 割り当てのフォージングアドレス（OP_RETURNから解析）
- 割り当てのアクティベーション高さ（確認されるまでは「Pending confirmation」）
- トランザクション手数料
- タイムスタンプ

### 取り消しトランザクション表示

- **タイプ**: "Revocation"
- **アイコン**: マイニングアイコン
- **アドレス列**: プロットアドレス
- **金額列**: トランザクション手数料（マイナス）
- **ステータス列**: 確認数

**詳細**（クリック時）:
- トランザクションID
- 取り消しのプロットアドレス
- 取り消し有効高さ
- トランザクション手数料
- タイムスタンプ

### トランザクションフィルタリング

**利用可能なフィルター**:
- "All"（すべて。デフォルト、割り当て/取り消しを含む）
- 日付範囲
- 最小金額
- アドレス検索
- トランザクションID検索
- ラベル検索（アドレスにラベル付けされている場合）

**注意**: 割り当て/取り消しトランザクションは現在「All」フィルターに表示されます。専用タイプフィルターは未実装。

### トランザクションソート

**ソート順序**（UIのソートキー順）:
- 送信（SendToAddress、SendToOther）
- 受信（RecvWithAddress、RecvFromOther）
- 割り当て（PoCXAssignment）
- 取り消し（PoCXRevocation）
- その他 / 生成

---

## アドレス要件

### P2WPKH（SegWit v0）のみ

**フォージング操作に必要**:
- Bech32エンコードアドレス（"pocx1q"メインネット、"tpocx1q"テストネット、"rpocx1q"regtestで開始）
- P2WPKH（Pay-to-Witness-Public-Key-Hash）形式
- 20バイト鍵ハッシュ

**非対応**:
- P2PKH（レガシー、メインネットでは"b"で開始）
- P2SH（ラップドSegWit、メインネットでは"d"で開始）
- P2TR（Taproot、"pocx1p"で開始）

**根拠**: PoCXブロック署名は証明検証に特定のwitness v0形式を必要とします。

### アドレスドロップダウンフィルタリング

**プロットアドレスコンボボックス**:
- ウォレットの受取アドレスで自動入力
- 非P2WPKHアドレスをフィルタリング
- 表示形式: ラベル付きは「Label (address)」（ラベル（アドレス））、なければアドレスのみ
- 最初の項目: 手動入力用の「-- Enter custom address --」（カスタムアドレスを入力）

**手動入力**:
- 入力時にフォーマットを検証
- 有効なbech32 P2WPKH必須
- 無効なフォーマットの場合ボタン無効

### 検証エラーメッセージ

**ダイアログエラー**:
- "Plot address must be segwit v0 (bech32)"（プロットアドレスはsegwit v0（bech32）である必要があります）
- 無効なフォージングアドレスは、メッセージなしでSendボタンを無効化する
- "Invalid address format"（無効なアドレス形式）
- "No coins available at the plot address. Cannot prove ownership."（プロットアドレスに利用可能なコインがありません。所有権を証明できません。）
- "Cannot create transactions with watch-only wallet"（ウォッチオンリーウォレットではトランザクションを作成できません）
- "Wallet not available"（ウォレットが利用できません）
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction"（ウォレットがロックされている。RPCでは代わりに"Error: Please enter the wallet passphrase with walletpassphrase first."が報告される）

---

## マイニング統合

### セットアップ要件

**ノード設定**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf（Linux。macOS: ~/Library/Application Support/Bitcoin-PocX、Windows: %LOCALAPPDATA%\Bitcoin-PocX）
server=1
```

**ウォレット要件**:
- プロット所有権用のP2WPKHアドレス
- プロットアドレスの秘密鍵（または、割り当てがアクティブな間はフォージングアドレスの秘密鍵）
- トランザクション作成用の確認済みUTXO

**外部ツール**:
- `pocx_plotter`: プロットファイル生成
- `pocx_miner`: プロットスキャンとノンス送信

### ワークフロー

#### ソロマイニング

1. **プロットファイルの生成**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1ワープ = 1 GiB。オプションの`-x <scaling_level>`でプロットのスケーリングレベルを設定する（デフォルト: 1）。

2. RPCを有効にして**ノードを起動**:
   ```bash
   bitcoin-qt -server
   ```

3. `miner_config.yaml`で**マイナーを設定**:
   - `chains:`の下に、ノードRPCエンドポイント（`rpc_host: '127.0.0.1'`、`rpc_port: 8332`）、cookie認証（`rpc_auth`に`type: cookie`と、ノードのデータディレクトリ内の`.cookie`ファイルを指す`cookie_path`）、および`submission_mode: wallet`を設定
   - `plot_dirs:`の下にプロットファイルディレクトリを列挙

4. **マイニング開始**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **監視**:
   - マイナーは毎ブロック`get_mining_info`を呼び出す
   - プロットをスキャンして最良のデッドラインを探す
   - 解が見つかったら`submit_nonce`を呼び出す
   - ノードが自動的にブロックを検証してフォージ

#### プールマイニング

1. **プロットファイルの生成**（ソロマイニングと同じ）

2. **フォージング割り当ての作成**:
   - フォージング割り当てダイアログを開く
   - プロットアドレスを選択
   - プールのフォージングアドレスを入力
   - 「Send Assignment」をクリック
   - アクティベーション遅延を待機（メインネット/テストネットは30ブロック）

3. **マイナーの設定**:
   - **プール**エンドポイントを指定（ローカルノードではなく）
   - プールが`submit_nonce`をチェーンに処理

4. **プール操作**:
   - プールウォレットがフォージングアドレスの秘密鍵を持つ
   - プールがマイナーからの送信を検証
   - プールがブロックチェーンに`submit_nonce`を呼び出す
   - プールがポリシーに従って報酬を分配

### Coinbase報酬

**割り当てなし**:
- Coinbaseはプロット所有者アドレスに直接支払い
- プロットアドレスで残高を確認

**割り当てあり**:
- Coinbaseはフォージングアドレスに支払い
- プールが報酬を受け取る
- マイナーはプールからシェアを受け取る

これはノードのデフォルト動作です。プールは`submit_nonce`の`coinbase_outputs`パラメータを通じて参加者に直接支払うことができ、coinbaseの宛先はコンセンサスでは強制されません。

**報酬スケジュール**:
- 初期: ブロックあたり10 BTCX
- 半減期: 1050000ブロックごと（約4年）
- スケジュール: 10 → 5 → 2.5 → 1.25 → ...

---

## トラブルシューティング

### よくある問題

#### "Cannot create transactions with watch-only wallet"

- **原因**: ロードされているウォレットが秘密鍵を無効にして作成されている
- **解決策**: 秘密鍵が有効なウォレットを開くか作成し（File → Create Wallet…で"Disable Private Keys"のチェックを外したままにする）、そこに`importdescriptors` RPCでプロットの鍵をインポートして（例: `wpkh(<WIF>)`ディスクリプタ）、そのウォレットを選択する

#### "Cannot create assignment: plot is in ... state"

- **原因**: プロットがUNASSIGNEDまたはREVOKED状態でない
- **解決策**:

1. 既存の割り当てを取り消し
2. 取り消し遅延を待機（メインネット/テストネットは720ブロック、regtestは8ブロック）
3. 新しい割り当てを作成

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **原因**: アドレスがP2WPKH bech32でない
- **解決策**:
  - "pocx1q"（メインネット）または"tpocx1q"（テストネット）で始まるアドレスを使用
  - 必要なら新しいアドレスを生成: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **原因**: ネットワークmempoolの混雑または手数料がリレーに低すぎる
- **解決策**:
  - `create_assignment` / `revoke_assignment` RPCをより高い`fee_rate`で使用する（ダイアログの手数料は固定）
  - mempoolクリアを待機

#### "ASSIGNING - Assignment pending activation"

- **原因**: アクティベーション遅延がまだ経過していない
- **解決策**:
  - ステータスを確認: アクティベーションまでの残りブロック数
  - 遅延期間の完了を待機

#### "No coins available at the plot address"

- **原因**: プロットアドレスに確認済みUTXOがない
- **解決策**:

1. プロットアドレスに資金を送金
2. 1確認を待機
3. 割り当て作成を再試行

### デバッグ手順

1. **ウォレットステータスを確認**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **アドレス所有権を確認**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # 確認: "ismine": true, "solvable": true
   ```

3. **割り当てステータスを確認**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **最近のトランザクションを表示**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **ノード同期を確認**:
   ```bash
   bitcoin-cli getblockchaininfo
   # 確認: blocks == headers（完全同期）
   ```

---

## セキュリティベストプラクティス

### プロットアドレスセキュリティ

**鍵管理**:
- プロットアドレスの秘密鍵を安全に保管
- 割り当てトランザクションは署名で所有権を証明
- プロット所有者のみが割り当ての作成/取り消しが可能

**バックアップ**:
- ウォレットを定期的にバックアップ（`backupwallet`）
- wallet.datを安全な場所に保管

### フォージングアドレス委譲

**セキュリティモデル**:
- フォージングアドレスはブロック報酬を受け取る
- フォージングアドレスはブロックに署名可能（マイニング）
- フォージングアドレスは割り当てを変更または取り消し**不可**
- プロット所有者は完全な制御を維持

**ユースケース**:
- **ホットウォレット委譲**: プロット鍵はコールドストレージ、フォージング鍵はマイニング用ホットウォレット
- **プールマイニング**: プールに委譲、プロット所有権は維持
- **共有インフラストラクチャ**: 複数のマイナー、1つのフォージングアドレス

### ネットワーク時刻同期

**重要性**:
- PoCXコンセンサスは正確な時刻を必要
- クロックドリフト >10秒で警告発生
- クロックドリフト >15秒でマイニング不可

**解決策**:
- システム時刻をNTPで同期維持
- 監視: `bitcoin-cli getnetworkinfo`で時刻オフセット警告を確認
- 信頼性の高いNTPサーバーを使用

### 割り当て遅延

**アクティベーション遅延**（メインネット/テストネットは30ブロック）:
- チェーンフォーク中の急速な再割り当てを防止
- ネットワークがコンセンサスに達することを許可
- バイパス不可

**取り消し遅延**（メインネット/テストネットは720ブロック）:
- マイニングプールに安定性を提供
- 割り当て「グリーフィング」攻撃を防止
- フォージングアドレスは遅延中もアクティブ

### ウォレット暗号化

**暗号化を有効化**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**トランザクション用にアンロック**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**ベストプラクティス**:
- 強力なパスフレーズを使用（20文字以上）
- パスフレーズを平文で保存しない
- 割り当て作成後にウォレットをロックする。ただし、このノードでソロマイニングを行う場合は除く: ブロック署名にはウォレットがアンロックされている必要がある。ソロマイニングを行うノードはアンロックしたままにしなければならない（マイニングセッションをカバーするタイムアウトで`walletpassphrase "your_passphrase" <seconds>`を実行）。そうしないと、`submit_nonce`は"Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"で失敗する

---

## コード参照

- **フォージング割り当てダイアログ**: `src/qt/forgingassignmentdialog.cpp`、`src/qt/forgingassignmentdialog.h`
- **トランザクション表示**: `src/qt/transactionrecord.cpp`、`src/qt/transactiontablemodel.cpp`
- **トランザクション解析**: `src/qt/transactionrecord.cpp`
- **ウォレット統合**: `src/pocx/assignments/transactions.cpp`
- **割り当てRPC**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUIメイン**: `src/qt/bitcoingui.cpp`

---

## 相互参照

関連章:
- [第3章: コンセンサスとマイニング](3-consensus-and-mining.md) - マイニングプロセス
- [第4章: フォージング割り当て](4-forging-assignments.md) - 割り当てアーキテクチャ
- [第6章: ネットワークパラメータ](6-network-parameters.md) - 割り当て遅延値
- [第7章: RPCリファレンス](7-rpc-reference.md) - RPCコマンド詳細

---

[← 前へ: RPCリファレンス](7-rpc-reference.md) | [目次](index.md)
