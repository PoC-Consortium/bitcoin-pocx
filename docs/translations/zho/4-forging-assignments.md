[← 上一章：共识与挖矿](3-consensus-and-mining.md) | [📘 目录](index.md) | [下一章：时间同步 →](5-timing-security.md)

---

# 第4章：PoCX 锻造权委派系统

## 概要

本文档描述**已实现的** PoCX 锻造权委派系统，采用纯 OP_RETURN 架构。该系统使绘图所有者能够通过链上交易将锻造权委派给不同的地址，具有完整的重组安全性和原子数据库操作。

**状态：** ✅ 完全实现并运行

## 核心设计理念

**关键原则：** 委派是权限，不是资产

- 无需跟踪或花费的特殊 UTXO
- 委派状态与 UTXO 集分开存储
- 所有权通过交易签名证明，而非 UTXO 花费
- 完整的历史记录追踪，提供完整审计轨迹
- 通过 LevelDB 批量写入实现原子数据库更新

## 交易结构

### 委派交易格式

```
输入：
  至少一个输入必须花费绘图地址的 P2WPKH 输出，
  并使用纯 SIGHASH_ALL 签名（证明所有权 + 支付费用）。
  钱包将此输入放在首位；其他输入可用于支付费用。

输出：
  [0]: OP_RETURN（POCX 标记 + 绘图地址 + 锻造地址）
       格式：OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       大小：总共 46 字节（1 字节 OP_RETURN + 1 字节长度 + 44 字节数据）
       值：0 BTC（不可花费，不添加到 UTXO 集）

  [1]: 找零返回用户（可选，标准 P2WPKH）
```

**实现：** `src/pocx/assignments/opcodes.cpp`

### 撤销交易格式

```
输入：
  至少一个输入必须花费绘图地址的 P2WPKH 输出，
  并使用纯 SIGHASH_ALL 签名（证明所有权 + 支付费用）。
  钱包将此输入放在首位；其他输入可用于支付费用。

输出：
  [0]: OP_RETURN（XCOP 标记 + 绘图地址）
       格式：OP_RETURN <0x18> "XCOP" <plot_addr_20>
       大小：总共 26 字节（1 字节 OP_RETURN + 1 字节长度 + 24 字节数据）
       值：0 BTC（不可花费，不添加到 UTXO 集）

  [1]: 找零返回用户（可选，标准 P2WPKH）
```

**实现：** `src/pocx/assignments/opcodes.cpp`

### 标记

- **委派标记：** `POCX`（0x50, 0x4F, 0x43, 0x58）= "Proof of Capacity neXt"
- **撤销标记：** `XCOP`（0x58, 0x43, 0x4F, 0x50）= "eXit Capacity OPeration"

**实现：** `src/pocx/assignments/opcodes.cpp`

### 关键交易特性

- 标准 Bitcoin 交易（无协议更改）
- OP_RETURN 输出可证明不可花费（永远不会添加到 UTXO 集）
- 绘图所有权通过任一花费绘图地址的输入上的 SIGHASH_ALL 签名证明
- 低成本（约 200 字节，通常 <0.0001 BTC 费用）
- 钱包自动从绘图地址选择最大 UTXO 以证明所有权

## 数据库架构

### 存储结构

所有委派数据存储在与 UTXO 集相同的 LevelDB 数据库（`chainstate/`）中，但使用不同的键前缀：

```
chainstate/ LevelDB：
├─ UTXO 集（Bitcoin Core 标准）
│  └─ 'C' 前缀：COutPoint → Coin
│
└─ 委派状态（PoCX 添加）
   └─ 'A' 前缀：(plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ 完整历史：每个绘图随时间的所有委派
```

**实现：** `src/txdb.cpp`

### ForgingAssignment 结构

```cpp
struct ForgingAssignment {
    // 身份标识
    std::array<uint8_t, 20> plotAddress;      // 绘图所有者（20 字节 P2WPKH 哈希）
    std::array<uint8_t, 20> forgingAddress;   // 锻造权持有者（20 字节 P2WPKH 哈希）

    // 委派生命周期
    uint256 assignment_txid;                   // 创建委派的交易
    int assignment_height;                     // 创建的区块高度
    int assignment_effective_height;           // 激活时间（高度 + 延迟）

    // 撤销生命周期
    bool revoked;                              // 是否已撤销？
    uint256 revocation_txid;                   // 撤销的交易
    int revocation_height;                     // 撤销的区块高度
    int revocation_effective_height;           // 撤销生效时间（高度 + 延迟）

    // 状态查询方法
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**实现：** `src/coins.h`

### 委派状态

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // 不存在委派
    ASSIGNING = 1,   // 委派已创建，等待激活延迟
    ASSIGNED = 2,    // 委派激活，允许锻造
    REVOKING = 3,    // 已撤销，但在延迟期内仍然激活
    REVOKED = 4      // 完全撤销，不再激活
};
```

**实现：** `src/coins.h`

### 数据库键

```cpp
// 历史键：存储完整的委派记录
// 键格式：(prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // 绘图地址（20 字节）
    int assignment_height;                // 高度用于排序优化
    uint256 assignment_txid;              // 交易 ID
};
```

**实现：** `src/txdb.cpp`

### 历史追踪

- 每个委派永久存储（除非重组则删除）
- 跟踪每个绘图随时间的多个委派
- 支持完整审计轨迹和历史状态查询
- 已撤销的委派保留在数据库中，`revoked=true`

## 区块处理

### ConnectBlock 集成

委派和撤销 OP_RETURN 在 `validation.cpp` 的区块连接过程中处理：

```cpp
// 位置：脚本验证之后，UpdateCoins 之前
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // 解析 OP_RETURN 数据
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // 验证所有权（交易必须由绘图所有者签名）
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // 检查绘图状态（必须是 UNASSIGNED 或 REVOKED）
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // 每个区块中每个绘图最多一个委派
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // 创建新委派
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // 存储撤销数据
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // 解析 OP_RETURN 数据
            auto plot_addr = ParseRevocationOpReturn(output);

            // 验证所有权
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // 获取当前委派——必须处于 ASSIGNED 状态才能撤销
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // 每个区块中每个绘图最多一个撤销，且不得撤销
            // 在同一区块中被委派的绘图
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // 存储旧状态用于撤销
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // 标记为已撤销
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

// UpdateCoins 正常进行（自动跳过 OP_RETURN 输出）
```

**实现：** `src/validation.cpp:ConnectBlock()`

### 所有权验证

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // 检查至少一个输入由绘图所有者使用纯 SIGHASH_ALL 签名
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
            // P2WPKH 见证为 <signature> <pubkey>；签名的最后一个
            // 字节是哈希类型。签名本身由脚本验证检查。
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

只有纯 `SIGHASH_ALL` 才能授权该标记：`NONE` 和 `SINGLE` 不对 OP_RETURN 输出作出承诺，而 `ALL|ANYONECANPAY` 则作为一条有意更严格的规则被排除。

**实现：** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### 激活延迟

委派和撤销具有可配置的激活延迟以防止重组攻击：

```cpp
// 共识参数（每个网络可配置）
// 主网/测试网取值（2 分钟区块时间）；regtest 使用 4 和 8
consensus.nForgingAssignmentDelay = 30;    // 委派激活延迟（约 1 小时）
consensus.nForgingRevocationDelay = 720;   // 撤销激活延迟（约 1 天）
```

**状态转换：**
- 委派：`UNASSIGNED → ASSIGNING（延迟）→ ASSIGNED`
- 撤销：`ASSIGNED → REVOKING（延迟）→ REVOKED`

**实现：** `src/consensus/params.h`、`src/kernel/chainparams.cpp`

## 内存池验证

委派和撤销交易在内存池接受时进行验证，以在网络传播前拒绝无效交易。

### 交易级别检查（CheckTransaction）

在 `src/consensus/tx_check.cpp` 中执行，无需链状态访问：

1. **最多一个 POCX OP_RETURN：** 交易不能包含多个 POCX/XCOP 标记

**实现：** `src/consensus/tx_check.cpp`

### 内存池接受检查（PreChecks）

在 `src/validation.cpp` 中执行，具有完整的链状态和内存池访问：

#### 委派验证

1. **绘图所有权：** 交易必须由绘图所有者签名（纯 SIGHASH_ALL）
2. **绘图状态：** 绘图必须是 UNASSIGNED (0) 或 REVOKED (4)
3. **内存池冲突：** 内存池中没有此绘图的其他委派（`assignment-conflict`），除非本交易通过 RBF 替换它

#### 撤销验证

1. **绘图所有权：** 交易必须由绘图所有者签名（纯 SIGHASH_ALL）
2. **活跃委派：** 绘图必须仅处于 ASSIGNED (2) 状态
3. **内存池冲突：** 内存池中没有此绘图的其他撤销（`revocation-conflict`），除非本交易通过 RBF 替换它

钱包构建的委派和撤销交易会发出 RBF 信号，因此卡住的交易可以通过提高费用来加速。交易包以同样的方式检查：同一个包中的两笔交易不得针对同一绘图（`package-assignment-conflict`）。

**实现：** `src/validation.cpp:PreChecks()`

### 内存池驱逐

在区块连接或重组完成后，`Chainstate::RemoveInvalidAssignmentTxsFromMempool()` 会驱逐那些在下一高度其绘图状态已不再允许的委派和撤销交易（例如，针对刚在该区块中被委派的绘图的第二个委派）。

**实现：** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### 验证流程

```
交易广播
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ 最多一个 POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ 验证绘图所有权
  ✓ 检查委派状态
  ✓ 检查内存池冲突
       ↓
   有效 → 接受到内存池
   无效 → 拒绝（不传播）
       ↓
区块挖矿
       ↓
ConnectBlock() [validation.cpp]
  ✓ 重新验证所有检查（深度防御）
  ✓ 应用状态变更
  ✓ 记录撤销信息
```

### 深度防御

所有内存池验证检查在 `ConnectBlock()` 期间重新执行，以防止：
- 内存池绕过攻击
- 恶意矿工的无效区块
- 重组场景下的边缘情况

区块验证对共识具有权威性。

## 原子数据库更新

### 三层架构

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache（内存缓存）             │  ← 委派变更在内存中追踪
│   - Coins：cacheCoins                    │
│   - Assignments：pendingAssignments      │
│   - 脏跟踪：dirtyPlots                   │
│   - 删除：deletedAssignments             │
│   - 内存跟踪：cachedAssignmentsUsage      │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB（数据库层）                │  ← 单次原子写入
│   - BatchWrite()：UTXO + 委派            │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB（磁盘存储）                     │  ← ACID 保证
│   - 原子事务                             │
└─────────────────────────────────────────┘
```

### 刷新流程

当区块连接期间调用 `view.Flush()` 时：

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // 收集所有脏绘图的委派行
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // 一次调用即把 coins、委派写入和墓碑标记交给基础视图
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite 失败时会抛出异常，因此执行到这里意味着写入已提交
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**实现：** `src/coins.cpp:Flush()`

### 数据库批量写入

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. 标记过渡状态
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. 写入所有 coin 变更（大型刷新会拆分为多个批次）
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. 将委派变更加入最后一个批次
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. 标记一致状态
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. 提交（失败时抛出异常）
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // (plot, height, txid) 行键的集合
{
    // 写入历史行，跳过即将被擦除的行
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // 擦除带墓碑标记的行；每个墓碑标记指明其物理行
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**实现：** `src/txdb.cpp:BatchWrite()`、`src/txdb.cpp:WriteAssignmentsToBatch()`

### 原子性保证

- 委派的写入和擦除进入最后一个 coins 批次，并与 `DB_BEST_BLOCK` 标记一起原子提交
- Coins 和委派绝不会在单独的操作中写入
- 如果刷新被中断，Bitcoin Core 的 `DB_HEAD_BLOCKS` 崩溃恢复会重放受影响的区块，从区块数据重建 coins 和委派（`src/pocx/assignments/replay.cpp` 中的 `ApplyAssignmentEffectsForReplay`）

## 重组处理

### 撤销数据结构

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // 添加了委派（撤销时删除）
        MODIFIED = 1,   // 修改了委派（撤销时恢复）
        REVOKED = 2     // 撤销了委派（撤销时取消撤销）
    };

    UndoType type;
    ForgingAssignment assignment;  // 变更前的完整状态
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO 撤销数据
    std::vector<ForgingUndo> vforgingundo;  // 委派撤销数据
};
```

**实现：** `src/undo.h`

### DisconnectBlock 流程

当重组期间断开区块时：

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... 标准 UTXO 断开 ...

    // 从磁盘读取撤销数据
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // 撤销委派变更（逆序处理）
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // 添加了委派 - 删除它
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // 撤销了委派 - 恢复未撤销状态
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // 修改了委派 - 恢复之前的状态
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**实现：** `src/validation.cpp:DisconnectBlock()`

### 重组期间的缓存管理

```cpp
class CCoinsViewCache {
private:
    // 委派缓存
    mutable PendingAssignmentsMap pendingAssignments;      // 绘图 → 待处理的委派行
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // 追踪修改的绘图
    mutable DeletedAssignmentsSet deletedAssignments;      // 墓碑标记：刷新时要擦除的行 (plot, height, txid)
    mutable size_t cachedAssignmentsUsage{0};              // 内存追踪

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // 取消同一物理行的墓碑标记（交易在相同高度被重新打包）
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. 如果该行存在于 pendingAssignments 中，则将其移除
        // 2. 按物理键为带有此 txid 的每个已刷新行加上墓碑标记
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. 如果两处都未找到该委派，则记录一条警告
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // 就地替换此 txid 已有的待处理行（保证每个绘图和 txid
        // 只有一行）；仅在不存在时才追加
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**实现：** `src/coins.cpp`

## RPC 接口

### 节点命令（无需钱包）

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

返回绘图地址已确认的委派状态，可以是当前链顶端的状态，也可以是可选参数 `height` 处的状态：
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

- 已撤销的委派还会报告 `revocation_txid`、`revocation_height` 和 `revocation_effective_height`
- 没有委派的绘图返回 `has_assignment: false`、`state: "UNASSIGNED"` 和空的 `forging_address`
- 省略 `height` 且内存池中存在该绘图未确认的委派或撤销时，会添加一个 `pending` 对象：`{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}`（`forging_address` 仅用于委派）。所有其他字段仍为已确认的视图。

**实现：** `src/pocx/rpc/assignments.cpp`

### 钱包命令（需要钱包）

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

创建委派交易：
- 自动从绘图地址选择最大 UTXO 以证明所有权
- 构建带 OP_RETURN + 找零输出的交易（如果找零为粉尘则省略）
- 使用绘图所有者的密钥签名
- 广播到网络

返回 `txid`、`hex`、`plot_address` 和 `forging_address`。可选的 `fee_rate` 以 BTCX/kvB 为单位。

**实现：** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

创建撤销交易：
- 自动从绘图地址选择最大 UTXO 以证明所有权
- 构建带 OP_RETURN + 找零输出的交易（如果找零为粉尘则省略）
- 使用绘图所有者的密钥签名
- 广播到网络

返回 `txid`、`hex` 和 `plot_address`。

**实现：** `src/pocx/rpc/assignments_wallet.cpp`

#### 被拒绝的交易

如果本地内存池不接受该交易（例如 `plot-not-available-for-assignment`、`cannot-revoke-inactive` 或内存池冲突），两个命令都会以 `RPC_TRANSACTION_REJECTED` 失败，钱包会放弃该交易，因此其输入可以再次花费，且之后不会重新提交。使用 `-walletbroadcast=0` 时，交易只记录在钱包中，不进行任何检查。

### 钱包交易创建

钱包交易创建流程：

```cpp
1. 解析并验证地址（必须是 P2WPKH bech32）
2. 构建 OP_RETURN 输出
3. 确定费率；仅使用已确认的币
4. 从绘图地址的最大 UTXO 开始（证明所有权）
5. 继续添加绘图地址的输入，然后是钱包的其他输入，直到费用得到覆盖
6. 添加找零输出；如果找零为粉尘则不设找零
7. 使用 SIGHASH_ALL 签名一次
8. 由 RPC 提交并广播交易
```

**关键洞察：** 钱包必须从绘图地址花费以证明所有权，因此它自动强制从该地址进行币选择。

**实现：** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`、`CreateForgingRevocationTransaction()`

## 文件结构

### 核心实现文件

```
src/
├── coins.h                        # ForgingAssignment 结构，CCoinsViewCache 方法
├── coins.cpp                      # 缓存管理，批量写入
│
├── txdb.h                         # CCoinsViewDB 委派方法
├── txdb.cpp                       # 数据库读写
│
├── undo.h                         # 重组用的 ForgingUndo 结构
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock 集成
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN 格式，解析，验证
    │   ├── opcodes.cpp            # 标记定义，OP_RETURN 操作，所有权检查
    │   ├── assignment_state.h     # GetEffectiveSigner，GetAssignmentState 辅助函数
    │   ├── assignment_state.cpp   # 委派状态查询函数
    │   ├── replay.h               # 委派效果的重组/重放
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay（重组路径）
    │   ├── transactions.h         # 钱包交易创建 API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction，CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # 节点 RPC 命令（无钱包）
    │   ├── assignments.cpp        # get_assignment，list_assignments RPC
    │   ├── assignments_wallet.h   # 钱包 RPC 命令
    │   └── assignments_wallet.cpp # create_assignment，revoke_assignment RPC
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds，创世基础目标值，压缩计划
```

> **注意：** 委派延迟常量 `nForgingAssignmentDelay` / `nForgingRevocationDelay` 位于 Bitcoin Core 的 `Consensus::Params`（`src/consensus/params.h`），并在 `src/kernel/chainparams.cpp` 中按网络设置——而非在 `pocx/consensus/params.h` 中。

## 性能特征

### 数据库操作

- **获取当前委派：** O(n) - 扫描绘图地址的所有委派以找到最近的
- **获取委派历史：** O(n) - 迭代绘图的所有委派
- **创建委派：** O(1) - 单次插入
- **撤销委派：** O(1) - 单次更新
- **重组（每个委派）：** O(1) - 直接应用撤销数据

其中 n = 绘图的委派数量（通常很小，< 10）

### 内存使用

- **每个委派：** 约 160 字节（ForgingAssignment 结构）
- **缓存开销：** 脏跟踪的哈希映射开销
- **典型区块：** <10 个委派 = <2 KB 内存

### 磁盘使用

- **每个委派：** 磁盘上约 200 字节（包含 LevelDB 开销）
- **10000 个委派：** 约 2 MB 磁盘空间
- **与 UTXO 集相比可忽略：** 典型链状态的 <0.001%

## 当前限制和未来工作

### 委派历史清理

**当前：** 所有委派无限期存储

**影响：** 每个委派约 200 字节永久存储

**未来：** 可选清理超过 N 个区块的完全撤销委派

**注意：** 不太可能需要——即使 100 万个委派 = 200 MB

## 测试状态

### 已实现的测试

✅ OP_RETURN 解析和验证
✅ 所有权验证
✅ ConnectBlock 委派创建
✅ ConnectBlock 撤销
✅ DisconnectBlock 重组处理
✅ 数据库读写操作
✅ 状态转换（UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED）
✅ RPC 命令（get_assignment，create_assignment，revoke_assignment）
✅ 钱包交易创建

### 测试覆盖领域

- 单元测试：`src/pocx/test/pocx_*_tests.cpp`
- 集成测试：`test/pocx/functional/feature_pocx_*.py`

## 共识规则

### 委派创建规则

1. **所有权：** 交易必须由绘图所有者签名（来自绘图地址的 P2WPKH 输入，纯 SIGHASH_ALL）
2. **状态：** 绘图必须处于 UNASSIGNED 或 REVOKED 状态
3. **格式：** 有效的 OP_RETURN，带 POCX 标记 + 2 个 20 字节地址
4. **唯一性：** 每个绘图一次只能有一个活跃委派，且每个区块中每个绘图最多一个委派

### 撤销规则

1. **所有权：** 交易必须由绘图所有者签名（来自绘图地址的 P2WPKH 输入，纯 SIGHASH_ALL）
2. **状态：** 绘图必须处于 ASSIGNED 状态（不是 ASSIGNING、REVOKING 或 REVOKED）
3. **格式：** 有效的 OP_RETURN，带 XCOP 标记 + 20 字节地址
4. **唯一性：** 每个区块中每个绘图最多一个撤销，且不得撤销在同一区块中被委派的绘图

### 激活规则

- **委派激活：** `assignment_height + nForgingAssignmentDelay`
- **撤销激活：** `revocation_height + nForgingRevocationDelay`
- **延迟：** 每个网络可配置（主网/测试网：委派 30 个区块 ≈ 1 小时，撤销 720 个区块 ≈ 1 天；regtest：4 和 8）

### 区块验证

- 无效委派/撤销 → 区块被拒绝（共识失败）
- OP_RETURN 输出自动从 UTXO 集排除（标准 Bitcoin 行为）
- 委派处理在 ConnectBlock 中的 UTXO 更新之前发生

## 结论

已实现的 PoCX 锻造权委派系统提供：

✅ **简洁性：** 标准 Bitcoin 交易，无特殊 UTXO
✅ **成本效益：** 无粉尘要求，仅交易费
✅ **重组安全：** 全面的撤销数据恢复正确状态
✅ **原子更新：** 通过 LevelDB 批次保证数据库一致性
✅ **完整历史：** 所有委派的完整审计轨迹
✅ **清晰架构：** 最小的 Bitcoin Core 修改，隔离的 PoCX 代码
✅ **生产就绪：** 完全实现、测试并运行

### 实现质量

- **代码组织：** 优秀 - Bitcoin Core 和 PoCX 之间清晰分离
- **错误处理：** 全面的共识验证
- **文档：** 代码注释和结构良好记录
- **测试：** 核心功能已测试，集成已验证

### 关键设计决策验证

1. ✅ 仅 OP_RETURN 方法（vs 基于 UTXO）
2. ✅ 单独数据库存储（vs Coin extraData）
3. ✅ 完整历史追踪（vs 仅当前）
4. ✅ 通过签名证明所有权（vs UTXO 花费）
5. ✅ 激活延迟（防止重组攻击）

该系统通过清晰、可维护的实现成功实现了所有架构目标。

---

[← 上一章：共识与挖矿](3-consensus-and-mining.md) | [📘 目录](index.md) | [下一章：时间同步 →](5-timing-security.md)
