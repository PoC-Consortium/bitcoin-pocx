[← 前へ: プロット形式](2-plot-format.md) | [目次](index.md) | [次へ: フォージング割り当て →](4-forging-assignments.md)

---

# 第3章: Bitcoin-PoCXコンセンサスとマイニングプロセス

Bitcoin Coreに統合されたPoCX（次世代容量証明）コンセンサスメカニズムとマイニングプロセスの完全な技術仕様。

---

## 目次

1. [概要](#概要)
2. [コンセンサスアーキテクチャ](#コンセンサスアーキテクチャ)
3. [マイニングプロセス](#マイニングプロセス)
4. [ブロック検証](#ブロック検証)
5. [割り当てシステム](#割り当てシステム)
6. [ネットワーク伝播](#ネットワーク伝播)
7. [技術詳細](#技術詳細)

---

## 概要

Bitcoin-PoCXは、BitcoinのProof of Workの完全な代替として、純粋な容量証明コンセンサスメカニズムを実装しています。これは後方互換性要件のない新しいチェーンです。

**主要特性:**
- **エネルギー効率**: マイニングは計算ハッシングの代わりに事前生成されたプロットファイルを使用
- **タイムベンドされたデッドライン**: 分布変換（指数→Weibull、形状 k=3）が長いブロックを削減し、平均ブロック時間を改善
- **割り当てサポート**: プロット所有者はフォージング権限を他のアドレスに委譲可能
- **ネイティブC++統合**: 暗号アルゴリズムはコンセンサス検証のためにC++で実装

**マイニングフロー:**
```
外部マイナー → get_mining_info → ノンス計算 → submit_nonce →
フォージャーキュー → デッドライン待機 → ブロックフォージング → ネットワーク伝播 →
ブロック検証 → チェーン拡張
```

---

## コンセンサスアーキテクチャ

### ブロック構造

PoCXブロックはBitcoinのブロック構造を追加のコンセンサスフィールドで拡張します:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // プロットシード（32バイト）
    std::array<uint8_t, 20> account_id;       // プロットアドレス（20バイトhash160）
    uint32_t compression;                     // スケーリングレベル（1-255）
    uint64_t nonce;                           // マイニングノンス（64ビット）
    uint64_t quality;                         // 主張される品質（PoCハッシュ出力）
};

class CBlockHeader {
    // 標準Bitcoinフィールド
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCXコンセンサスフィールド（nBitsとnNonceを置換）
    int nHeight;                              // ブロック高さ（コンテキストフリー検証）
    uint256 generationSignature;              // 生成署名（マイニングエントロピー）
    uint64_t nBaseTarget;                     // 難易度パラメータ（逆難易度）
    PoCXProof pocxProof;                      // マイニング証明

    // ブロック署名フィールド
    std::array<uint8_t, 33> vchPubKey;        // 圧縮公開鍵（33バイト）
    std::array<uint8_t, 65> vchSignature;     // コンパクト署名（65バイト）
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // トランザクション
};
```

**注意:** 署名（`vchSignature`）は改ざん防止のためブロックハッシュ計算から除外されます。

**実装:** `src/primitives/block.h`

### 生成署名

生成署名はマイニングエントロピーを作成し、事前計算攻撃を防止します。

**計算:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**ジェネシスブロック:** ハードコードされた初期生成署名を使用

**実装:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()`（`src/pocx/mining/block_context.cpp:GetNewBlockContext()`から呼び出し）

### ベースターゲット（難易度）

ベースターゲットは難易度の逆数です - 高い値はより簡単なマイニングを意味します。

**調整アルゴリズム:**
- ターゲットブロック時間: 120秒（全ネットワーク）
- 調整間隔: 毎ブロック
- 最近のベースターゲットの移動平均を使用
- 極端な難易度変動を防ぐためにクランプ

**実装:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()`（ブロックインデックスエントリの作成時に`src/node/blockstorage.cpp`で計算され、`CBlockIndex::nNextBaseTarget`としてキャッシュ）、ウィンドウサイズは`src/consensus/params.h`

### スケーリングレベル

PoCXはスケーリングレベル（Xn）を通じてプロットファイルのスケーラブルなProof-of-Workをサポートします。

**動的境界:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // 受け入れられる最小レベル
    uint32_t nPoCXTargetCompression;  // 推奨レベル
};
```

**スケーリング増加スケジュール:**
- 指数間隔: 年4、12、28、60、124（半減期1、3、7、15、31）
- 最小スケーリングレベルが1増加
- ターゲットスケーリングレベルが1増加
- プロット作成コストと参照コストの安全マージンを維持
- 最大スケーリングレベル: 7 (target = min + 1, with min capping at 6)

**実装:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## マイニングプロセス

### 1. マイニング情報の取得

**RPCコマンド:** `get_mining_info`

**プロセス:**
1. `GetNewBlockContext(chainman)`を呼び出して現在のブロックチェーン状態をフェッチ
2. 現在の高さに対する動的圧縮境界を計算
3. マイニングパラメータを返す

**レスポンス:**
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

ここではPoCX固有のフィールドのみを示しています。レスポンスには標準の`getmininginfo`フィールドも含まれます: `blocks`、`pooledtx`、`blockmintxfee`、`chain`、`warnings`、およびオプションで`currentblockweight`、`currentblocktx`、`signet_challenge`。

**実装:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**注意:**
- 呼び出しの間、`cs_main`が保持される
- `target_quality`は常にuint64の最大値（未使用）
- `block_hash`はティップのハッシュ。`submit_nonce`でそのまま返す必要があり、陳腐化インジケータとなる

### 2. 外部マイニング

**外部マイナーの責任:**
1. ディスクからプロットファイルを読み取り
2. 生成署名と高さに基づいてスクープを計算
3. 最良のデッドラインを持つノンスを見つける
4. `submit_nonce`経由でノードに送信

**プロットファイル形式:**
- POC2形式（Burstcoin）に基づく
- セキュリティ修正とスケーラビリティ改善で強化

**マイナー実装:** 外部（例: Scavengerベース）

### 3. ノンス送信と検証

**RPCコマンド:** `submit_nonce`

**パラメータ:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- `raw_quality`は参考値: ノードは品質を再計算し、送信された値は使用しない
- `coinbase_outputs`はオプションのプール支払い分割で、`{address, amount_sat}`の配列

**結果:** `{ "raw_quality": ..., "poc_time": ... }`（計算された品質と、タイムベンドされたフォージ時間（秒））

**検証フロー（最適化順序）:**

#### ステップ1: 高速フォーマット検証
```cpp
// アカウントID: 40進文字 = 20バイト
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// シード: 64進文字 = 32バイト
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### ステップ2: コンテキスト取得
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// 戻り値: height, generation_signature, base_target, block_hash
```

**ロック:** `cs_main`は内部で処理、RPCスレッドでロックは保持されない

#### ステップ3: コンテキスト検証
```cpp
// 高さチェック
if (height != context.height) reject;

// ブロックハッシュチェック
if (block_hash != context.block_hash) reject;

// 生成署名チェック
if (submitted_gen_sig != context.generation_signature) reject;
```

#### ステップ4: ウォレット検証
```cpp
// 有効な署名者を決定（割り当てを考慮）
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// ロード済みのすべてのウォレットで有効な署名者の秘密鍵をチェック
// haveAccountKey()はAvailable、LockedまたはAbsentを返す
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**割り当てサポート:** プロット所有者はフォージング権限を別のアドレスに割り当て可能。ウォレットは必ずしもプロット所有者ではなく、有効な署名者の鍵を持っている必要があります。利用可能な鍵を持つウォレットが1つあれば十分です。ロックされたウォレットは、運用者がアンロックできるよう別途報告されます。

#### Step 5: Compression Validation
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Step 6: Proof Validation
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    account_id_hex,
    base_target,
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Output: quality
);
```

**Algorithm:**
1. Decode generation signature from hex
2. Calculate quality at specified compression level
3. 生のデッドラインを計算 = quality / base_target（閾値チェックなし）
4. Return raw quality value

**Implementation:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Step 7: Time Bendingベンディング計算
```cpp
// 生の難易度調整デッドライン（秒）
uint64_t deadline_seconds = quality / base_target;

// タイムベンドされたフォージ時間（秒）
uint64_t forge_time = CalculateTimeBendedDeadline(
    quality, base_target, block_time
);
```

**タイムベンディング公式:**
```
Y = scale * (X^(1/3))
ここで:
  X = quality / base_target
  scale = block_time / (cbrt(block_time) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**目的:** 指数分布からWeibull分布（形状 k=3）への変換。非常に良い解は遅くフォージ（ネットワークがディスクをスキャンする時間を確保）、悪い解は改善。長いブロックを削減、120秒平均を維持。

**実装:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Step 8: Forger Submission送信
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // sole staleness indicator
    coinbase_outputs  // オプションのプール支払い分割（空 = 単一出力）
);
```

**キューベース設計:**
- 送信はキューに追加（キューが満杯の場合は拒否 — `MAX_QUEUE_SIZE` = 1000、エラー `"Submission queue is full, please try again later"`）
- RPCは即座に返る
- ワーカースレッドが非同期で処理

**実装:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. フォージャーキュー処理

**アーキテクチャ:**
- 単一の永続ワーカースレッド
- FIFO送信キュー
- フォージング状態は`m_forging_mutex`で保護（ワーカースレッドが書き込み、検証から呼ばれる防御的フォージのコールバックが読み取り）
- `cs_main`は短時間のみ取得し、待機中は決して保持しない

**ワーカースレッドメインループ:**
```cpp
while (!shutdown) {
    // 1. 防御的フォージ要求（最優先）
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. キューされた送信をチェック
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. デッドラインまたは新しい送信を待機
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // 少なくとも30秒ごとに起床
    }
}
```

**防御的フォージング:** 同じティップに対する競合ブロックが到着すると、検証は登録済みのコールバックを通じて`TryDefensiveForge()`を呼び出します。ローカルの解の品質がより良い（低い）場合、ワーカーはデッドラインを待たずに即座にフォージし、受信ブロックは`"pocx-defensive-forge"`で拒否されます。[第5章: 時刻同期とセキュリティ](5-timing-security.md#防御的フォージングメカニズム)を参照。

**ProcessSubmissionロジック:**
```cpp
1. 新鮮なコンテキストを取得: GetNewBlockContext(*chainman)

2. 陳腐化チェック（サイレント破棄）:
   - 高さ不一致 → 破棄
   - 生成署名不一致 → 破棄
   - ティップブロックハッシュ変更（再編成） → フォージング状態リセット

3. タイムベンドされたデッドラインを計算:
   deadline = CalculateTimeBendedDeadline(quality, base_target, block_time)

4. 品質比較（低い = より良い）:
   - 同じティップに対して quality >= current_best → 破棄

5. フォージング状態を更新:
   - 既存のフォージングをキャンセル（より良いものが見つかった場合）
   - 保存: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - 計算: forge_time = block_time + deadline_seconds
   - 再編成検出用にティップハッシュを保存
```

**実装:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. デッドライン待機とブロックフォージング

**WaitForDeadlineOrNewSubmission:**

**待機条件:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**デッドライン到達時 - 新鮮なコンテキスト検証:**
```cpp
1. 現在のコンテキストを取得: GetNewBlockContext(*chainman)

2. ティップハッシュ検証（高さ、gen_sig、再編成をカバー）:
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. ベースターゲットのエッジケース:
   if (forging_base_target != current_base_target) {
       // 新しいベースターゲットでデッドラインを再計算
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, block_time);
       update_forge_time(new_deadline);
       return; // 再度待機
   }

4. すべて有効 → ForgeBlock()
```

**ForgeBlockプロセス:**

```cpp
1. 有効な署名者を決定（割り当てサポート）:
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Coinbaseスクリプトを作成:
   coinbase_script = P2WPKH(effective_signer);  // 有効な署名者に支払い

3. ブロックテンプレートを作成:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. オプションのプール支払い分割:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // 残額は有効な署名者へ

5. PoCX証明を追加:
   block.pocxProof.account_id = plot_address;    // 元のプロットアドレス
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. マークルルートを再計算:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. 防御的フォージングの場合のみ: nTimeを元のデッドラインまで進める（署名前）

8. ブロックに署名（wallet->signPoCXBlock）:
   // 有効な署名者の鍵を使用（プロット所有者とは異なる可能性）
   block.vchPubKey = effective_signer_pubkey;    // 先に設定、ブロックハッシュに含まれるため
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. チェーンに送信:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. 結果処理:
   if (accepted) {
       log_success();
       reset_forging_state();  // 次のブロックの準備完了
   } else {
       log_failure();
       reset_forging_state();
   }
```

**実装:**
- オーケストレーション: `src/pocx/mining/scheduler.cpp:ForgeBlock()`、`SubmitForgedBlock()`
- ステップ1〜6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- 署名: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`、`src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**主要な設計決定:**
- Coinbaseはデフォルトで有効な署名者に支払い（単一出力、割り当てを尊重）。オプションの`coinbase_outputs`分割を指定すると、列挙された出力に支払い、残額を有効な署名者に送る。Coinbaseの宛先はコンセンサスでは強制されない
- 証明には元のプロットアドレスを含む（検証用）
- 有効な署名者の鍵で署名（所有権証明）
- テンプレート作成は自動的にmempoolトランザクションを含む

---

## ブロック検証

### 受信ブロック検証フロー

ネットワークから受信したブロックまたはローカルで送信されたブロックは、複数の段階で検証を受けます:

### ステージ1: ヘッダー検証（CheckBlockHeader）

**コンテキストフリー検証:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX検証（ENABLE_POCXが定義され、fCheckPOWが設定され、高さ > 0 の場合）:**

1. **署名検証**: `VerifyPoCXBlockCompactSignature()`でブロック署名を検証（エラー: `"bad-pocx-sig"`）
2. **Compression Range Check**: Verify `compression` within bounds from `GetPoCXCompressionBounds()` (error: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Full PoC proof validation via `ValidateProofOfCapacity()` (error: `"bad-pocx-proof"`)
4. **Quality Match**: Submitted quality must match computed quality (error: `"bad-pocx-quality-mismatch"`)

ステップ3と4は、`skip_pocx_proof`が設定されている場合、すなわちヘッダーの証明がすでに検証済みの場合（ヘッダー同期中のバッチ検証、`src/pocx/consensus/batch_validation.cpp`）にスキップされます。regtestでは、その代わりに決定論的な合成証明が受け入れられます（`fPoCXAllowSyntheticRegtestProof`、`src/pocx/regtest/proof.cpp`）。

**Implementation:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### ステージ2: ブロック検証（CheckBlock）

**検証内容:**
- マークルルートの正確性
- トランザクションの妥当性
- Coinbase要件
- ブロックサイズ制限
- 標準Bitcoin コンセンサスルール

**実装:** `src/consensus/validation.cpp:CheckBlock()`

### ステージ3: コンテキストヘッダー検証（ContextualCheckBlockHeader）

**PoCX固有の検証:**

```cpp
#ifdef ENABLE_POCX
    // Step 1: Validate block height
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Step 2: Validate generation signature
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Step 3: Validate base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // ステップ4: タイムスタンプが未来すぎないこと（MAX_FUTURE_BLOCK_TIME = 15秒）
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // ステップ5: タイムスタンプが逆行しないこと
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // ステップ6: デッドラインタイミングを検証（タイムベンドされたデッドライン <= 経過時間）
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // ステップ7: 防御的フォージング（妥当性ルールではなく、ピアは罰せられない）
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validation Steps:**
1. **Height:** Must be previous height + 1
2. **Generation Signature:** Must match calculated value from previous block
3. **Base Target:** Must match pre-computed value from previous block
4. **未来方向の制限:** タイムスタンプはローカルクロックより最大15秒先まで
5. **単調な時刻:** タイムスタンプは前のブロックのものより早くないこと
6. **デッドラインタイミング:** タイムベンドされたデッドラインは経過時間以下である必要あり
7. **防御的フォージング:** ローカルのフォージャーが同じティップに対してより良い解を持っている場合、ブロックは受け入れられない（[第5章](5-timing-security.md#防御的フォージングメカニズム)を参照）

**実装:** `src/validation.cpp:ContextualCheckBlockHeader()`

### ステージ4: ブロック接続（ConnectBlock）

**完全なコンテキスト検証:**

```cpp
#ifdef ENABLE_POCX
    // 割り当てサポート付きの拡張署名検証
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**拡張署名検証:**
1. 基本署名検証を実行
2. 復元された公開鍵からアカウントIDを抽出
3. プロットアドレスの有効な署名者を取得: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. 公開鍵アカウントが有効な署名者と一致することを確認

**割り当てロジック:**
```cpp
// 純粋関数: 呼び出し側が
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight)で割り当てを解決して渡す
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // 割り当てられた署名者を返す
    }

    return plotAddress;  // 割り当てなし - プロット所有者が署名
}
```

**実装:**
- 接続: `src/validation.cpp:ConnectBlock()`
- 拡張検証: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- 割り当てロジック: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### ステージ5: チェーンアクティベーション

**ProcessNewBlockフロー:**
```cpp
bool ProcessNewBlock(const std::shared_ptr<const CBlock>& block,
                    bool force_processing,
                    bool min_pow_checked,
                    bool* new_block)
{
    1. AcceptBlock → 検証してディスクに保存
    2. ActivateBestChain → これが最良のチェーンならチェーンティップを更新
    3. ネットワークに新しいブロックを通知
}
```

**実装:** `src/validation.cpp:ProcessNewBlock()`

### 検証サマリー

**完全な検証パス:**
```
ブロック受信
    ↓
CheckBlockHeader（基本署名）
    ↓
CheckBlock（トランザクション、マークル）
    ↓
ContextualCheckBlockHeader（生成署名、ベースターゲット、PoC証明、デッドライン）
    ↓
ConnectBlock（割り当て付き拡張署名、状態遷移）
    ↓
ActivateBestChain（再編成処理、チェーン拡張）
    ↓
ネットワーク伝播
```

---

## 割り当てシステム

### 概要

割り当ては、プロット所有者がプロット所有権を維持しながらフォージング権限を他のアドレスに委譲することを可能にします。

**ユースケース:**
- プールマイニング（プロットがプールアドレスに割り当て）
- コールドストレージ（マイニングキーをプロット所有権から分離）
- マルチパーティマイニング（共有インフラストラクチャ）

### 割り当てアーキテクチャ

**OP_RETURN専用設計:**
- 割り当てはOP_RETURN出力に保存（UTXOなし）
- 支出要件なし（ダストなし、保持用手数料なし）
- CCoinsViewCache拡張状態で追跡
- 遅延期間後にアクティベート（デフォルト: 30ブロック; regtestでは4）

**割り当て状態:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // 割り当てなし
    ASSIGNING = 1,   // 割り当てアクティベーション保留中（遅延期間）
    ASSIGNED = 2,    // 割り当てアクティブ、フォージング許可
    REVOKING = 3,    // 取り消し保留中（遅延期間、まだアクティブ）
    REVOKED = 4      // 取り消し完了、割り当て無効
};
```

### 割り当ての作成

**トランザクション形式:**
```cpp
Transaction {
    inputs: [any]  // プロットアドレスの所有権を証明
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // 単一の44バイトプッシュ（ASSIGNMENT_MARKER）
    ]
}
```

**検証ルール:**
1. 入力はプロット所有者によって署名される必要あり（所有権を証明）: プロットアドレスからのP2WPKH入力で、通常のSIGHASH_ALLで署名
2. OP_RETURNに有効な割り当てデータを含む
3. プロットはUNASSIGNEDまたはREVOKED状態である必要あり
4. mempoolに重複する保留中の割り当てがないこと、かつ1ブロック内でプロットごとに割り当ては最大1つ
5. 最小トランザクション手数料を支払い

**アクティベーション:**
- 割り当ては確認高さでASSIGNINGになる
- 遅延期間後にASSIGNEDになる（regtestは4ブロック、メインネットは30ブロック）
- 遅延はブロックレース中の急速な再割り当てを防止

**実装:** `src/pocx/assignments/opcodes.h`、ConnectBlockでの検証

### 割り当ての取り消し

**トランザクション形式:**
```cpp
Transaction {
    inputs: [any]  // プロットアドレスの所有権を証明
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // 単一の24バイトプッシュ（REVOCATION_MARKER）
    ]
}
```

**検証ルール:**
1. 割り当てと同じ所有権証明
2. プロットはASSIGNED状態である必要あり（エラー: `"cannot-revoke-inactive"`）。アクティベーション遅延中の割り当ては取り消せない
3. 1ブロック内でプロットごとに取り消しは最大1つ、かつそのプロットの割り当てと同じブロックには含められない

**効果:**
- 即座にREVOKED状態に遷移
- プロット所有者は即座にフォージ可能
- その後新しい割り当てを作成可能

### マイニング中の割り当て検証

**有効な署名者の決定:**
```cpp
// submit_nonce検証内
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// ブロックフォージング内
coinbase_script = P2WPKH(effective_signer);  // デフォルトでは報酬はここに

// ブロック署名内
signature = effective_signer_key.SignCompact(hash);  // 有効な署名者で署名必須
```

**ブロック検証:**
```cpp
// VerifyPoCXBlockCompactSignature（拡張）内
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**主要特性:**
- 証明には常に元のプロットアドレスを含む
- 署名は有効な署名者からである必要あり
- Coinbaseはデフォルトで有効な署名者に支払い（オプションの`coinbase_outputs`分割、残額は有効な署名者へ。コンセンサスでは強制されない）
- 検証はブロック高さでの割り当て状態を使用

---

## ネットワーク伝播

### ブロックアナウンス

**標準Bitcoin P2Pプロトコル:**
1. フォージされたブロックは`ProcessNewBlock()`経由で送信
2. ブロックは検証されチェーンに追加
3. ネットワーク通知: `m_options.signals->BlockConnected()`
4. P2Pレイヤーがピアにブロックをブロードキャスト

**実装:** 標準Bitcoin Core net_processing

### ブロックリレー

**コンパクトブロック（BIP 152）:**
- 効率的なブロック伝播に使用
- 最初はトランザクションIDのみを送信
- ピアが不足トランザクションをリクエスト

**フルブロックリレー:**
- コンパクトブロックが失敗した場合のフォールバック
- 完全なブロックデータを送信

### チェーン再編成

**再編成処理:**
```cpp
// フォージャーワーカースレッド内
if (current_tip_hash != stored_tip_hash) {
    // チェーン再編成を検出
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**ブロックチェーンレベル:**
- 標準Bitcoin Coreの再編成処理
- 最良チェーンはchainworkで決定
- 切断されたブロックはmempoolに戻る

---

## 技術詳細

### デッドロック防止

**ABBAデッドロックパターン（防止済み）:**
```
スレッドA: cs_main → cs_wallet
スレッドB: cs_wallet → cs_main
```

**解決策:**
1. **submit_nonce:** `cs_main`を短時間2回取得し、証明検証中は決して保持しない
   - `GetNewBlockContext()`が内部でロックを処理
   - 割り当て参照のための2回目の短時間取得
   - フォージャー送信前にすべての検証

2. **フォージャー:** キューベースアーキテクチャ
   - 単一ワーカースレッド（スレッドジョインなし）
   - アクセスごとに新鮮なコンテキスト
   - `cs_main`は短時間のティップ参照でのみ取得し、`cs_wallet`を保持している間は決して取得しない

3. **ウォレットチェック:** 高価な操作前に実行
   - 鍵がない場合は早期拒否
   - ブロックチェーン状態アクセスとは分離

### パフォーマンス最適化

**高速失敗検証:**
```cpp
1. フォーマットチェック（即座）
2. コンテキスト検証（軽量）
3. ウォレット検証（ローカル）
4. 証明検証（高価なSIMD）
```

**単一コンテキストフェッチ:**
- 送信ごとに1回の`GetNewBlockContext()`呼び出し
- 複数チェック用に結果をキャッシュ
- さらに1回の短時間のcs_main取得（RPCでは割り当て参照、フォージャーではティップ時刻）

**キュー効率:**
- 軽量な送信構造
- キューにbase_target/deadlineなし（新鮮に再計算）
- 最小限のメモリフットプリント

### 陳腐化処理

**「愚直な」フォージャー設計:**
- 検証インターフェースのイベントサブスクリプションなし（唯一のフックは、ヘッダー検証から呼び出される防御的フォージのコールバック）
- 必要時の遅延検証
- 古い送信のサイレント破棄

**利点:**
- シンプルなアーキテクチャ
- 複雑な同期なし
- エッジケースに対して堅牢

**処理されるエッジケース:**
- ティップハッシュ変更（新しいブロック、新しい高さ、新しい生成署名） → 破棄
- ベースターゲット変更 → デッドライン再計算
- 再編成 → フォージング状態リセット

### 暗号詳細

**生成署名:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**ブロック署名ハッシュ:**
```cpp
// Uses HashWriter (double-SHA256) with Bitcoin serialization (length-prefixed strings)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**コンパクト署名形式:**
- 65バイト: [recovery_id][r][s]
- 公開鍵復元を可能に
- スペース効率のために使用

**アカウントID:**
- 圧縮公開鍵の20バイトHASH160
- Bitcoinアドレス形式と一致（P2PKH、P2WPKH）

### 将来の拡張

**文書化された制限:**
1. パフォーマンスメトリクスなし（送信レート、デッドライン分布）
2. マイナー向けの詳細なエラー分類なし
3. フォージャーステータスのクエリ制限（現在のデッドライン、キュー深度）

**潜在的改善:**
- フォージャーステータス用RPC
- マイニング効率のメトリクス
- デバッグ用の拡張ロギング
- プールプロトコルサポート

---

## コード参照

**コア実装:**
- RPCインターフェース: `src/pocx/rpc/mining.cpp`
- フォージャーキュー: `src/pocx/mining/scheduler.cpp`
- コンセンサス検証: `src/pocx/consensus/proof.cpp`
- 証明検証: `src/pocx/consensus/signature.cpp`
- タイムベンディング: `src/pocx/algorithms/time_bending.cpp`
- ブロック検証: `src/validation.cpp`（CheckBlockHeader、ConnectBlock）
- 割り当てロジック: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- コンテキスト管理: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**データ構造:**
- ブロック形式: `src/primitives/block.h`
- コンセンサスパラメータ: `src/consensus/params.h`
- 割り当て追跡: `src/coins.h`（CCoinsViewCache拡張）

---

## 付録: アルゴリズム仕様

### タイムベンディング公式

**数学的定義:**
```
deadline_seconds = quality / base_target（生）

time_bended_deadline = scale * (deadline_seconds)^(1/3)

ここで:
  scale = block_time / (cbrt(block_time) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**実装:**
- 固定小数点演算（Q42形式）
- 整数のみの立方根計算
- 256ビット演算に最適化

### 品質計算

**プロセス:**
1. 生成署名と高さからスクープを生成
2. 計算されたスクープのプロットデータを読み取り
3. ハッシュ: `Shabal256Lite(scoop_data, generation_signature)`
4. 主張されたスケーリングレベルでスクープを生成（2^level個のベースノンスのXOR）
5. その品質を返す

**スケーリング:**
- レベルX0: POC2ベースライン（理論的）
- レベルX1: XOR-transposeベースライン
- レベルXn: 2^(n-1) × X1ワークが埋め込み
- 高いスケーリング = より多くのプロット生成作業

### ベースターゲット調整

**毎ブロック調整:**
1. 最近のベースターゲットの移動平均を計算
2. ローリングウィンドウの実際のタイムスパンとターゲットタイムスパンを計算
3. ベースターゲットを比例調整
4. 極端な変動を防ぐためにクランプ

**公式:**
```
avg_base_target = moving_average(最近のベースターゲット)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // ジェネシスより易しくはならない
new_base_target = max(new_base_target, 1)
```

ジェネシスの次のブロックは、ジェネシスのベースターゲットをそのまま使用します。

---

*本文書は2025年10月時点の完全なPoCXコンセンサス実装を反映しています。*

---

[← 前へ: プロット形式](2-plot-format.md) | [目次](index.md) | [次へ: フォージング割り当て →](4-forging-assignments.md)
