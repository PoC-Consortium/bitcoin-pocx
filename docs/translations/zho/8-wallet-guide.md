[← 上一章：RPC 参考](7-rpc-reference.md) | [📘 目录](index.md)

---

# 第8章：钱包与图形界面用户指南

Bitcoin-PoCX Qt 钱包和锻造权委派管理的完整指南。

---

## 目录

1. [概述](#概述)
2. [货币单位](#货币单位)
3. [锻造权委派对话框](#锻造权委派对话框)
4. [交易历史](#交易历史)
5. [地址要求](#地址要求)
6. [挖矿集成](#挖矿集成)
7. [故障排除](#故障排除)
8. [安全最佳实践](#安全最佳实践)

---

## 概述

### Bitcoin-PoCX 钱包功能

Bitcoin-PoCX Qt 钱包（`bitcoin-qt`）提供：
- 标准 Bitcoin Core 钱包功能（发送、接收、交易管理）
- **锻造权委派管理器**：用于创建/撤销绘图委派的图形界面
- **挖矿功能**：以 `ENABLE_POCX=ON` 编译时，挖矿 RPC 和锻造权委派始终可用
- **交易历史**：委派和撤销交易显示

### 启动钱包

**仅节点**（不挖矿）：
```bash
./build/bin/bitcoin-qt
```

**启用 RPC**（供外部矿工使用）：
```bash
./build/bin/bitcoin-qt -server
```

**命令行替代方案**：
```bash
./build/bin/bitcoind
```

### 挖矿要求

**挖矿操作需要**：
- 带 P2WPKH 地址和私钥的钱包
- 外部绘图工具（`pocx_plotter`）用于绘图生成
- 外部矿工（`pocx_miner`）用于挖矿

**矿池挖矿需要**：
- 创建到矿池地址的锻造权委派
- 挖矿机器上不需要钱包；矿池的节点在其钱包中持有锻造密钥

---

## 货币单位

### 单位显示

Bitcoin-PoCX 使用货币单位 **BTCX**（不是 BTC）：

| 单位 | 聪 | 1 BTCX 显示为 |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**图形界面设置**：Settings → Options… → Display → Unit to show amounts in（设置 → 选项… → 显示 → 金额显示单位；macOS：Preferences）

---

## 锻造权委派对话框

### 访问对话框

- **工具栏选项卡**：主工具栏中的 "Forging Assignment"（锻造权委派）（以 `ENABLE_POCX=ON` 编译时可见）。必须先加载钱包：首次启动时点击 "Create a new wallet"（创建新钱包），然后在 Receive（接收）下创建一个绘图地址，地址类型选择 "Bech32 (SegWit)"。
- **窗口大小**：600×450 像素

### 对话框模式

#### 模式 1：创建委派

**目的**：将锻造权委派给矿池或另一个地址，同时保留绘图所有权。

**用例**：
- 矿池挖矿（委派给矿池地址）
- 冷存储（挖矿密钥与绘图所有权分离）
- 共享基础设施（委派给热钱包）

**要求**：
- 绘图地址（P2WPKH bech32，必须拥有私钥）
- 锻造地址（P2WPKH bech32，与绘图地址不同）
- 钱包已解锁（如果加密）。对话框不会提示输入密码短语：请先在 Window → Console（窗口 → 控制台）中使用 `walletpassphrase "your_passphrase" 300` 解锁
- 绘图地址有已确认的 UTXO

**步骤**：
1. 选择 "Create Assignment"（创建委派）模式
2. 从下拉框选择绘图地址或手动输入
3. 输入锻造地址（矿池或委派对象）
4. 点击 "Send Assignment"（发送委派）（在选择模式之前，按钮标签为 "Send Transaction"，即发送交易；输入有效时启用）
5. 交易立即广播
6. 委派在 `nForgingAssignmentDelay` 个区块后激活：
   - 主网/测试网：30 个区块（约 1 小时）
   - Regtest：4 个区块（在 120 秒间隔下约 8 分钟）

**交易费用**：在图形界面中固定为 10 倍 `minRelayFee`；`create_assignment` / `revoke_assignment` RPC 接受可选的 `fee_rate`

**交易结构**：
- 输入：来自绘图地址的 UTXO（证明所有权）
- OP_RETURN 输出（46 字节脚本，44 字节数据负载）：`POCX` 标记 + plot_address + forging_address
- 找零输出：返回钱包

#### 模式 2：撤销委派

**目的**：取消锻造权委派，将权利返回给绘图所有者。

**要求**：
- 绘图地址（必须拥有私钥）
- 绘图处于 ASSIGNED 状态（处于 ASSIGNING 状态的绘图在激活之前无法撤销；否则会提示："Cannot revoke assignment: plot is in ... state"，即无法撤销委派：绘图处于 ... 状态）
- 钱包已解锁（如果加密）；按模式 1 中所述解锁
- 绘图地址有已确认的 UTXO

**步骤**：
1. 选择 "Revoke Assignment"（撤销委派）模式
2. 选择绘图地址
3. 点击 "Send Revocation"（发送撤销）
4. 交易立即广播
5. 撤销在 `nForgingRevocationDelay` 个区块后生效：
   - 主网/测试网：720 个区块（约 24 小时）
   - Regtest：8 个区块（在 120 秒间隔下约 16 分钟）

**效果**：
- 锻造地址在延迟期内仍可锻造
- 撤销完成后绘图所有者恢复权利
- 之后可以创建新委派

**交易结构**：
- 输入：来自绘图地址的 UTXO（证明所有权）
- OP_RETURN 输出（26 字节脚本，24 字节数据负载）：`XCOP` 标记 + plot_address
- 找零输出：返回钱包

#### 模式 3：检查委派状态

**目的**：查询任何绘图地址的当前委派状态。

**要求**：已加载的钱包（只读，无需私钥或解锁）。没有钱包时请使用 `bitcoin-cli get_assignment`。

**步骤**：
1. 选择 "Check Assignment Status"（检查委派状态）模式
2. 输入绘图地址
3. 点击 "Check Status"（检查状态）
4. 状态框显示当前状态和详情

**状态指示器**（颜色编码）：

**灰色 - UNASSIGNED（未委派）**
```
UNASSIGNED - No assignment exists
```

**橙色 - ASSIGNING（委派中）**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**绿色 - ASSIGNED（已委派）**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**红橙色 - REVOKING（撤销中）**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**红色 - REVOKED（已撤销）**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## 交易历史

### 委派交易显示

- **类型**："Assignment"（委派）
- **图标**：挖矿图标（与挖出的区块相同）
- **地址列**：绘图地址（正在委派锻造权的地址）
- **金额列**：交易费用（负数，支出交易）
- **状态列**：确认数（0-6+）

**详情**（点击时）：
- 交易 ID
- 委派绘图地址
- 委派锻造地址（从 OP_RETURN 解析）
- 委派激活高度（确认前显示 "Pending confirmation"，即待确认）
- 交易费用
- 时间戳

### 撤销交易显示

- **类型**："Revocation"（撤销）
- **图标**：挖矿图标
- **地址列**：绘图地址
- **金额列**：交易费用（负数）
- **状态列**：确认数

**详情**（点击时）：
- 交易 ID
- 撤销绘图地址
- 撤销生效高度
- 交易费用
- 时间戳

### 交易筛选

**可用筛选器**：
- "All"（全部；默认，包括委派/撤销）
- 日期范围
- 最低金额
- 按地址搜索
- 按交易 ID 搜索
- 按标签搜索（如果地址已标记）

**注意**：委派/撤销交易目前显示在 "All" 筛选器下。专用类型筛选器尚未实现。

### 交易排序

**排序顺序**（按界面排序键）：
- 发送（SendToAddress、SendToOther）
- 接收（RecvWithAddress、RecvFromOther）
- 委派（PoCXAssignment）
- 撤销（PoCXRevocation）
- 其他 / 生成

---

## 地址要求

### 仅 P2WPKH（SegWit v0）

**锻造操作需要**：
- Bech32 编码地址（主网以 "pocx1q" 开头，测试网 "tpocx1q"，regtest "rpocx1q"）
- P2WPKH（Pay-to-Witness-Public-Key-Hash）格式
- 20 字节密钥哈希

**不支持**：
- P2PKH（传统，主网上以 "b" 开头）
- P2SH（包装 SegWit，主网上以 "d" 开头）
- P2TR（Taproot，以 "pocx1p" 开头）

**原理**：PoCX 区块签名需要特定的 witness v0 格式用于证明验证。

### 地址下拉框筛选

**绘图地址组合框**：
- 自动填充钱包的接收地址
- 筛选掉非 P2WPKH 地址
- 显示格式：如果有标签则为 "Label (address)"（标签 (地址)），否则只显示地址
- 第一项："-- Enter custom address --"（输入自定义地址），用于手动输入

**手动输入**：
- 输入时验证格式
- 必须是有效的 bech32 P2WPKH
- 如果格式无效则禁用按钮

### 验证错误消息

**对话框错误**：
- "Plot address must be segwit v0 (bech32)"（绘图地址必须是 segwit v0（bech32））
- 锻造地址无效时不显示提示，只是禁用发送按钮
- "Invalid address format"（地址格式无效）
- "No coins available at the plot address. Cannot prove ownership."（绘图地址没有可用的币，无法证明所有权。）
- "Cannot create transactions with watch-only wallet"（无法使用仅观察钱包创建交易）
- "Wallet not available"（钱包不可用）
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction"（锻造权委派交易签名失败 / 锻造权撤销交易签名失败；钱包已锁定；RPC 则改为报告 "Error: Please enter the wallet passphrase with walletpassphrase first."）

---

## 挖矿集成

### 设置要求

**节点配置**：
```ini
# ~/.bitcoin-pocx/bitcoin.conf（Linux；macOS：~/Library/Application Support/Bitcoin-PocX，Windows：%LOCALAPPDATA%\Bitcoin-PocX）
server=1
```

**钱包要求**：
- 用于绘图所有权的 P2WPKH 地址
- 绘图地址的私钥（或在委派生效期间，锻造地址的私钥）
- 用于创建交易的已确认 UTXO

**外部工具**：
- `pocx_plotter`：生成绘图文件
- `pocx_miner`：扫描绘图并提交 nonce

### 工作流程

#### 单独挖矿

1. **生成绘图文件**：
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB。可选的 `-x <scaling_level>` 用于设置绘图的扩展级别（默认：1）。

2. **启动节点**（启用 RPC）：
   ```bash
   bitcoin-qt -server
   ```

3. **配置矿工**（在 `miner_config.yaml` 中）：
   - 在 `chains:` 下设置节点 RPC 端点（`rpc_host: '127.0.0.1'`、`rpc_port: 8332`）、cookie 身份验证（`rpc_auth`，其中 `type: cookie`，`cookie_path` 指向节点数据目录中的 `.cookie` 文件）以及 `submission_mode: wallet`
   - 在 `plot_dirs:` 下列出绘图文件目录

4. **开始挖矿**：
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **监控**：
   - 矿工每个区块调用 `get_mining_info`
   - 扫描绘图寻找最佳截止时间
   - 找到解决方案时调用 `submit_nonce`
   - 节点验证并自动锻造区块

#### 矿池挖矿

1. **生成绘图文件**（与单独挖矿相同）

2. **创建锻造权委派**：
   - 打开锻造权委派对话框
   - 选择绘图地址
   - 输入矿池的锻造地址
   - 点击 "Send Assignment"（发送委派）
   - 等待激活延迟（主网/测试网 30 个区块）

3. **配置矿工**：
   - 指向**矿池**端点（不是本地节点）
   - 矿池处理到链的 `submit_nonce`

4. **矿池操作**：
   - 矿池钱包有锻造地址私钥
   - 矿池验证矿工的提交
   - 矿池调用 `submit_nonce` 到区块链
   - 矿池根据矿池策略分配奖励

### Coinbase 奖励

**无委派**：
- Coinbase 直接支付给绘图所有者地址
- 在绘图地址查看余额

**有委派**：
- Coinbase 支付给锻造地址
- 矿池收到奖励
- 矿工从矿池获得份额

这是节点的默认行为。矿池可以通过 `submit_nonce` 的 `coinbase_outputs` 参数直接向参与者支付，且 coinbase 的去向不受共识强制。

**奖励计划**：
- 初始：每区块 10 BTCX
- 减半：每 1050000 个区块（约 4 年）
- 计划：10 → 5 → 2.5 → 1.25 → ...

---

## 故障排除

### 常见问题

#### "Cannot create transactions with watch-only wallet"

- **原因**：已加载的钱包在创建时禁用了私钥
- **解决方案**：打开或创建一个启用了私钥的钱包（File → Create Wallet…，即文件 → 创建钱包…，不要勾选 "Disable Private Keys"），使用 `importdescriptors` RPC 将绘图密钥导入其中（例如 `wpkh(<WIF>)` 描述符），然后选择该钱包

#### "Cannot create assignment: plot is in ... state"

- **原因**：绘图不处于 UNASSIGNED 或 REVOKED 状态
- **解决方案**：

1. 撤销现有委派
2. 等待撤销延迟（主网/测试网 720 个区块，regtest 8 个区块）
3. 创建新委派

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **原因**：地址不是 P2WPKH bech32
- **解决方案**：
  - 使用以 "pocx1q"（主网）或 "tpocx1q"（测试网）开头的地址
  - 如需要生成新地址：`getnewaddress "" "bech32"`

#### "min relay fee not met"

- **原因**：网络内存池拥堵或费用太低无法中继
- **解决方案**：
  - 使用 `create_assignment` / `revoke_assignment` RPC 并指定更高的 `fee_rate`（对话框的费用是固定的）
  - 等待内存池清空

#### "ASSIGNING - Assignment pending activation"

- **原因**：激活延迟尚未结束
- **解决方案**：
  - 检查状态：距离激活还剩多少区块
  - 等待延迟期完成

#### "No coins available at the plot address"

- **原因**：绘图地址没有已确认的 UTXO
- **解决方案**：

1. 向绘图地址发送资金
2. 等待 1 个确认
3. 重试创建委派

### 调试步骤

1. **检查钱包状态**：
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **验证地址所有权**：
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # 检查："ismine": true, "solvable": true
   ```

3. **检查委派状态**：
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **查看最近交易**：
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **检查节点同步**：
   ```bash
   bitcoin-cli getblockchaininfo
   # 验证：blocks == headers（完全同步）
   ```

---

## 安全最佳实践

### 绘图地址安全

**密钥管理**：
- 安全存储绘图地址私钥
- 委派交易通过签名证明所有权
- 只有绘图所有者可以创建/撤销委派

**备份**：
- 定期备份钱包（`backupwallet`）
- 将 wallet.dat 存储在安全位置

### 锻造地址委派

**安全模型**：
- 锻造地址接收区块奖励
- 锻造地址可以签名区块（挖矿）
- 锻造地址**不能**修改或撤销委派
- 绘图所有者保留完全控制权

**用例**：
- **热钱包委派**：绘图密钥在冷存储，锻造密钥在热钱包用于挖矿
- **矿池挖矿**：委派给矿池，保留绘图所有权
- **共享基础设施**：多个矿工，一个锻造地址

### 网络时间同步

**重要性**：
- PoCX 共识需要准确的时间
- 时钟漂移 >10 秒触发警告
- 时钟漂移 >15 秒阻止挖矿

**解决方案**：
- 保持系统时钟与 NTP 同步
- 监控：`bitcoin-cli getnetworkinfo` 查看时间偏移警告
- 使用可靠的 NTP 服务器

### 委派延迟

**激活延迟**（主网/测试网 30 个区块）：
- 防止链分叉期间的快速重新委派
- 允许网络达成共识
- 无法绕过

**撤销延迟**（主网/测试网 720 个区块）：
- 为矿池提供稳定性
- 防止委派"恶意"攻击
- 锻造地址在延迟期内保持激活

### 钱包加密

**启用加密**：
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**解锁用于交易**：
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**最佳实践**：
- 使用强密码短语（20+ 字符）
- 不要以明文存储密码短语
- 创建委派后锁定钱包，除非此节点进行单独挖矿：区块签名需要钱包处于解锁状态。单独挖矿的节点必须保持解锁（`walletpassphrase "your_passphrase" <seconds>`，超时时间需覆盖整个挖矿时段）；否则 `submit_nonce` 会以 "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"（持有有效签名者密钥的钱包已锁定——请先使用 walletpassphrase 解锁）失败

---

## 代码参考

- **锻造权委派对话框**：`src/qt/forgingassignmentdialog.cpp`、`src/qt/forgingassignmentdialog.h`
- **交易显示**：`src/qt/transactionrecord.cpp`、`src/qt/transactiontablemodel.cpp`
- **交易解析**：`src/qt/transactionrecord.cpp`
- **钱包集成**：`src/pocx/assignments/transactions.cpp`
- **委派 RPC**：`src/pocx/rpc/assignments_wallet.cpp`
- **图形界面主程序**：`src/qt/bitcoingui.cpp`

---

## 交叉参考

相关章节：
- [第3章：共识与挖矿](3-consensus-and-mining.md) - 挖矿流程
- [第4章：锻造权委派](4-forging-assignments.md) - 委派架构
- [第6章：网络参数](6-network-parameters.md) - 委派延迟值
- [第7章：RPC 参考](7-rpc-reference.md) - RPC 命令详情

---

[← 上一章：RPC 参考](7-rpc-reference.md) | [📘 目录](index.md)
