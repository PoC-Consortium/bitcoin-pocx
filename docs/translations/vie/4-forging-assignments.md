[← Trước: Đồng thuận và Đào](3-consensus-and-mining.md) | [Mục lục](index.md) | [Tiếp: Đồng bộ Thời gian →](5-timing-security.md)

---

# Chương 4: Hệ thống Ủy quyền Forging PoCX

## Tóm tắt Điều hành

Tài liệu này mô tả hệ thống ủy quyền forging PoCX **đã triển khai** sử dụng kiến trúc chỉ OP_RETURN. Hệ thống cho phép chủ sở hữu plot ủy quyền quyền forging cho các địa chỉ riêng biệt thông qua các giao dịch on-chain, với an toàn reorg đầy đủ và các hoạt động cơ sở dữ liệu nguyên tử.

**Trạng thái:** ✅ Đã Triển khai và Hoạt động Đầy đủ

## Triết lý Thiết kế Cốt lõi

**Nguyên tắc Chính:** Ủy quyền là quyền, không phải tài sản

- Không có UTXO đặc biệt để theo dõi hoặc chi tiêu
- Trạng thái ủy quyền được lưu riêng từ tập UTXO
- Quyền sở hữu được chứng minh bằng chữ ký giao dịch, không phải chi tiêu UTXO
- Theo dõi lịch sử đầy đủ để kiểm toán hoàn chỉnh
- Cập nhật cơ sở dữ liệu nguyên tử thông qua ghi batch LevelDB

## Cấu trúc Giao dịch

### Định dạng Giao dịch Ủy quyền

```
Inputs:
  Ít nhất một input phải chi tiêu một đầu ra P2WPKH của địa chỉ plot,
  được ký với SIGHASH_ALL thuần (chứng minh quyền sở hữu + trả phí).
  Ví đặt input này ở vị trí đầu tiên; các input khác có thể chi trả phí.

Outputs:
  [0]: OP_RETURN (POCX marker + địa chỉ plot + địa chỉ forge)
       Định dạng: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Kích thước: 46 byte tổng (1 byte OP_RETURN + 1 byte length + 44 byte data)
       Giá trị: 0 BTC (không thể chi tiêu, không được thêm vào tập UTXO)

  [1]: Tiền thừa trả về người dùng (tùy chọn, P2WPKH tiêu chuẩn)
```

**Triển khai:** `src/pocx/assignments/opcodes.cpp`

### Định dạng Giao dịch Thu hồi

```
Inputs:
  Ít nhất một input phải chi tiêu một đầu ra P2WPKH của địa chỉ plot,
  được ký với SIGHASH_ALL thuần (chứng minh quyền sở hữu + trả phí).
  Ví đặt input này ở vị trí đầu tiên; các input khác có thể chi trả phí.

Outputs:
  [0]: OP_RETURN (XCOP marker + địa chỉ plot)
       Định dạng: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Kích thước: 26 byte tổng (1 byte OP_RETURN + 1 byte length + 24 byte data)
       Giá trị: 0 BTC (không thể chi tiêu, không được thêm vào tập UTXO)

  [1]: Tiền thừa trả về người dùng (tùy chọn, P2WPKH tiêu chuẩn)
```

**Triển khai:** `src/pocx/assignments/opcodes.cpp`

### Các Marker

- **Marker Ủy quyền:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Marker Thu hồi:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Triển khai:** `src/pocx/assignments/opcodes.cpp`

### Đặc điểm Giao dịch Chính

- Giao dịch Bitcoin tiêu chuẩn (không thay đổi giao thức)
- Đầu ra OP_RETURN chứng minh không thể chi tiêu (không bao giờ được thêm vào tập UTXO)
- Quyền sở hữu plot được chứng minh bằng chữ ký SIGHASH_ALL trên bất kỳ input nào chi tiêu từ địa chỉ plot
- Chi phí thấp (~200 byte, thường <0.0001 BTC phí)
- Ví tự động chọn UTXO lớn nhất từ địa chỉ plot để chứng minh quyền sở hữu

## Kiến trúc Cơ sở Dữ liệu

### Cấu trúc Lưu trữ

Tất cả dữ liệu ủy quyền được lưu trong cùng cơ sở dữ liệu LevelDB với tập UTXO (`chainstate/`), nhưng với tiền tố khóa riêng:

```
chainstate/ LevelDB:
├─ Tập UTXO (Bitcoin Core tiêu chuẩn)
│  └─ Tiền tố 'C': COutPoint → Coin
│
└─ Trạng thái Ủy quyền (bổ sung PoCX)
   └─ Tiền tố 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Lịch sử đầy đủ: tất cả ủy quyền cho mỗi plot theo thời gian
```

**Triển khai:** `src/txdb.cpp`

### Cấu trúc ForgingAssignment

```cpp
struct ForgingAssignment {
    // Danh tính
    std::array<uint8_t, 20> plotAddress;      // Chủ sở hữu plot (hash P2WPKH 20-byte)
    std::array<uint8_t, 20> forgingAddress;   // Người giữ quyền forging (hash P2WPKH 20-byte)

    // Vòng đời ủy quyền
    uint256 assignment_txid;                   // Giao dịch tạo ủy quyền
    int assignment_height;                     // Chiều cao khối tạo
    int assignment_effective_height;           // Khi nó trở nên hoạt động (height + delay)

    // Vòng đời thu hồi
    bool revoked;                              // Đã bị thu hồi chưa?
    uint256 revocation_txid;                   // Giao dịch thu hồi nó
    int revocation_height;                     // Chiều cao khối thu hồi
    int revocation_effective_height;           // Khi thu hồi có hiệu lực (height + delay)

    // Phương thức truy vấn trạng thái
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Triển khai:** `src/coins.h`

### Các Trạng thái Ủy quyền

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Không có ủy quyền
    ASSIGNING = 1,   // Ủy quyền đã tạo, đang chờ độ trễ kích hoạt
    ASSIGNED = 2,    // Ủy quyền hoạt động, cho phép forging
    REVOKING = 3,    // Đã thu hồi, nhưng vẫn hoạt động trong khoảng trễ
    REVOKED = 4      // Đã thu hồi hoàn toàn, không còn hoạt động
};
```

**Triển khai:** `src/coins.h`

### Khóa Cơ sở Dữ liệu

```cpp
// Khóa lịch sử: lưu bản ghi ủy quyền đầy đủ
// Định dạng khóa: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Địa chỉ plot (20 byte)
    int assignment_height;                // Chiều cao để tối ưu sắp xếp
    uint256 assignment_txid;              // ID giao dịch
};
```

**Triển khai:** `src/txdb.cpp`

### Theo dõi Lịch sử

- Mọi ủy quyền được lưu vĩnh viễn (không bao giờ bị xóa trừ khi reorg)
- Nhiều ủy quyền cho mỗi plot được theo dõi theo thời gian
- Cho phép kiểm toán đầy đủ và truy vấn trạng thái lịch sử
- Các ủy quyền đã thu hồi vẫn còn trong cơ sở dữ liệu với `revoked=true`

## Xử lý Khối

### Tích hợp ConnectBlock

OP_RETURN ủy quyền và thu hồi được xử lý trong khi kết nối khối trong `validation.cpp`:

```cpp
// Vị trí: Sau xác thực script, trước UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Phân tích dữ liệu OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Xác minh quyền sở hữu (tx phải được ký bởi chủ sở hữu plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Kiểm tra trạng thái plot (phải là UNASSIGNED hoặc REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Tối đa một ủy quyền cho mỗi plot trong mỗi khối
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Tạo ủy quyền mới
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Lưu dữ liệu undo
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Phân tích dữ liệu OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Xác minh quyền sở hữu
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Lấy ủy quyền hiện tại - phải ở trạng thái ASSIGNED để thu hồi
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Tối đa một thu hồi cho mỗi plot trong mỗi khối, và không có thu hồi nào
            // cho plot được ủy quyền trong cùng khối
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Lưu trạng thái cũ cho undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Đánh dấu đã thu hồi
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

// UpdateCoins tiếp tục bình thường (tự động bỏ qua đầu ra OP_RETURN)
```

**Triển khai:** `src/validation.cpp:ConnectBlock()`

### Xác minh Quyền sở hữu

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Kiểm tra ít nhất một input được ký bởi chủ sở hữu plot với SIGHASH_ALL thuần
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Kiểm tra witness program P2WPKH có khớp địa chỉ plot không
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // Witness P2WPKH là <signature> <pubkey>; byte cuối cùng của chữ ký
            // là hash type. Xác thực script tự kiểm tra chữ ký.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Chỉ `SIGHASH_ALL` thuần mới cho phép marker: `NONE` và `SINGLE` không cam kết với đầu ra OP_RETURN, còn `ALL|ANYONECANPAY` bị loại trừ như một quy tắc cố ý chặt chẽ hơn.

**Triển khai:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Độ trễ Kích hoạt

Ủy quyền và thu hồi có độ trễ kích hoạt có thể cấu hình để ngăn tấn công reorg:

```cpp
// Tham số đồng thuận (có thể cấu hình cho mỗi mạng)
// Giá trị mainnet/testnet (thời gian khối 2 phút); regtest dùng 4 và 8
consensus.nForgingAssignmentDelay = 30;    // Độ trễ kích hoạt ủy quyền (~1 giờ)
consensus.nForgingRevocationDelay = 720;   // Độ trễ kích hoạt thu hồi (~1 ngày)
```

**Chuyển đổi Trạng thái:**
- Ủy quyền: `UNASSIGNED → ASSIGNING (trễ) → ASSIGNED`
- Thu hồi: `ASSIGNED → REVOKING (trễ) → REVOKED`

**Triển khai:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Xác thực Mempool

Các giao dịch ủy quyền và thu hồi được xác thực khi chấp nhận mempool để từ chối các giao dịch không hợp lệ trước khi lan truyền mạng.

### Kiểm tra Cấp độ Giao dịch (CheckTransaction)

Thực hiện trong `src/consensus/tx_check.cpp` không có truy cập trạng thái chuỗi:

1. **Tối đa Một OP_RETURN POCX:** Giao dịch không thể chứa nhiều marker POCX/XCOP

**Triển khai:** `src/consensus/tx_check.cpp`

### Kiểm tra Chấp nhận Mempool (PreChecks)

Thực hiện trong `src/validation.cpp` với truy cập đầy đủ trạng thái chuỗi và mempool:

#### Xác thực Ủy quyền

1. **Quyền sở hữu Plot:** Giao dịch phải được ký bởi chủ sở hữu plot (SIGHASH_ALL thuần)
2. **Trạng thái Plot:** Plot phải là UNASSIGNED (0) hoặc REVOKED (4)
3. **Xung đột Mempool:** Không có ủy quyền khác cho plot này trong mempool (`assignment-conflict`), trừ khi giao dịch này thay thế nó qua RBF

#### Xác thực Thu hồi

1. **Quyền sở hữu Plot:** Giao dịch phải được ký bởi chủ sở hữu plot (SIGHASH_ALL thuần)
2. **Ủy quyền Hoạt động:** Plot chỉ được ở trạng thái ASSIGNED (2)
3. **Xung đột Mempool:** Không có thu hồi khác cho plot này trong mempool (`revocation-conflict`), trừ khi giao dịch này thay thế nó qua RBF

Các giao dịch ủy quyền và thu hồi do ví tạo đều báo hiệu RBF, nên một giao dịch bị kẹt có thể được tăng phí. Các package được kiểm tra theo cùng cách: hai giao dịch trong một package không được nhắm đến cùng một plot (`package-assignment-conflict`).

**Triển khai:** `src/validation.cpp:PreChecks()`

### Loại bỏ khỏi Mempool

Sau khi một khối được kết nối hoặc một reorg hoàn tất, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` loại bỏ các giao dịch ủy quyền và thu hồi mà trạng thái plot không còn cho phép ở chiều cao tiếp theo (ví dụ, một ủy quyền thứ hai cho plot vừa được ủy quyền trong khối).

**Triển khai:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Luồng Xác thực

```
Giao dịch Broadcast
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Tối đa một OP_RETURN POCX
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Xác minh quyền sở hữu plot
  ✓ Kiểm tra trạng thái ủy quyền
  ✓ Kiểm tra xung đột mempool
       ↓
   Hợp lệ → Chấp nhận vào Mempool
   Không hợp lệ → Từ chối (không lan truyền)
       ↓
Đào Khối
       ↓
ConnectBlock() [validation.cpp]
  ✓ Xác thực lại tất cả kiểm tra (phòng thủ chiều sâu)
  ✓ Áp dụng thay đổi trạng thái
  ✓ Ghi thông tin undo
```

### Phòng thủ Chiều sâu

Tất cả kiểm tra xác thực mempool được thực thi lại trong `ConnectBlock()` để bảo vệ chống:
- Tấn công bypass mempool
- Khối không hợp lệ từ thợ đào độc hại
- Trường hợp biên trong kịch bản reorg

Xác thực khối vẫn có thẩm quyền cho đồng thuận.

## Cập nhật Cơ sở Dữ liệu Nguyên tử

### Kiến trúc Ba Lớp

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Cache Bộ nhớ)        │  ← Thay đổi ủy quyền được theo dõi trong bộ nhớ
│   - Coins: cacheCoins                   │
│   - Ủy quyền: pendingAssignments        │
│   - Theo dõi dirty: dirtyPlots          │
│   - Xóa: deletedAssignments             │
│   - Theo dõi bộ nhớ: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Lớp Cơ sở Dữ liệu)      │  ← Một ghi nguyên tử
│   - BatchWrite(): UTXO + Ủy quyền       │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Lưu trữ Đĩa)                 │  ← Đảm bảo ACID
│   - Giao dịch nguyên tử                 │
└─────────────────────────────────────────┘
```

### Quy trình Flush

Khi `view.Flush()` được gọi trong khi kết nối khối:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Thu thập các hàng ủy quyền của tất cả plot dirty
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Một lệnh gọi chuyển coin, các ghi ủy quyền và tombstone cho base view
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite ném ngoại lệ khi thất bại, nên đến được đây nghĩa là ghi đã commit
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Triển khai:** `src/coins.cpp:Flush()`

### Ghi Batch Cơ sở Dữ liệu

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Đánh dấu trạng thái chuyển tiếp
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Ghi tất cả thay đổi coin (các lần flush lớn được chia thành nhiều batch)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Thêm thay đổi ủy quyền vào batch cuối cùng
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Đánh dấu trạng thái nhất quán
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (ném ngoại lệ khi thất bại)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // tập các khóa hàng (plot, height, txid)
{
    // Ghi các hàng lịch sử, bỏ qua những hàng sắp bị xóa
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Xóa các hàng bị tombstone; mỗi tombstone chỉ định hàng vật lý của nó
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Triển khai:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Đảm bảo Nguyên tử

- Các ghi và xóa ủy quyền được đưa vào batch coin cuối cùng và commit nguyên tử cùng với marker `DB_BEST_BLOCK`
- Coin và ủy quyền không bao giờ được ghi trong các hoạt động riêng biệt
- Nếu một lần flush bị gián đoạn, cơ chế khôi phục crash `DB_HEAD_BLOCKS` của Bitcoin Core sẽ replay các khối bị ảnh hưởng, xây dựng lại cả coin và ủy quyền từ dữ liệu khối (`ApplyAssignmentEffectsForReplay` trong `src/pocx/assignments/replay.cpp`)

## Xử lý Reorg

### Cấu trúc Dữ liệu Undo

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Ủy quyền đã được thêm (xóa khi undo)
        MODIFIED = 1,   // Ủy quyền đã được sửa đổi (khôi phục khi undo)
        REVOKED = 2     // Ủy quyền đã bị thu hồi (un-revoke khi undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Trạng thái đầy đủ trước khi thay đổi
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Dữ liệu undo UTXO
    std::vector<ForgingUndo> vforgingundo;  // Dữ liệu undo ủy quyền
};
```

**Triển khai:** `src/undo.h`

### Quy trình DisconnectBlock

Khi một khối bị ngắt kết nối trong quá trình reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... ngắt kết nối UTXO tiêu chuẩn ...

    // Đọc dữ liệu undo từ đĩa
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Hoàn tác thay đổi ủy quyền (xử lý theo thứ tự ngược)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Ủy quyền đã được thêm - xóa nó
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Ủy quyền đã bị thu hồi - khôi phục trạng thái chưa thu hồi
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Ủy quyền đã được sửa đổi - khôi phục trạng thái trước đó
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Triển khai:** `src/validation.cpp:DisconnectBlock()`

### Quản lý Cache Trong Reorg

```cpp
class CCoinsViewCache {
private:
    // Cache ủy quyền
    mutable PendingAssignmentsMap pendingAssignments;      // plot → các hàng ủy quyền đang chờ
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Theo dõi plot đã sửa đổi
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstone: các hàng (plot, height, txid) cần xóa khi flush
    mutable size_t cachedAssignmentsUsage{0};              // Theo dõi bộ nhớ

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Hủy tombstone cho cùng hàng vật lý (tx được đào lại ở cùng chiều cao)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Bỏ hàng khỏi pendingAssignments nếu có
        // 2. Đặt tombstone cho mọi hàng đã flush có txid này theo khóa vật lý của nó
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Ghi log cảnh báo nếu không tìm thấy ủy quyền ở cả hai nơi
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Thay thế tại chỗ một hàng đang chờ hiện có cho txid này (giữ một
        // hàng cho mỗi plot và txid); chỉ thêm vào cuối nếu chưa có
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Triển khai:** `src/coins.cpp`

## Giao diện RPC

### Lệnh Node (Không Yêu cầu Ví)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Trả về trạng thái ủy quyền đã xác nhận cho địa chỉ plot, tại đỉnh chuỗi hiện tại hoặc tại `height` tùy chọn:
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

- Một ủy quyền đã thu hồi còn báo cáo thêm `revocation_txid`, `revocation_height` và `revocation_effective_height`
- Một plot không có ủy quyền trả về `has_assignment: false`, `state: "UNASSIGNED"` và `forging_address` rỗng
- Khi bỏ qua `height` và mempool đang giữ một ủy quyền hoặc thu hồi chưa xác nhận cho plot, một đối tượng `pending` được thêm vào: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` chỉ có với ủy quyền). Tất cả các trường khác vẫn là góc nhìn đã xác nhận.

**Triển khai:** `src/pocx/rpc/assignments.cpp`

### Lệnh Ví (Yêu cầu Ví)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Tạo giao dịch ủy quyền:
- Tự động chọn UTXO lớn nhất từ địa chỉ plot để chứng minh quyền sở hữu
- Xây dựng giao dịch với OP_RETURN + đầu ra tiền thừa (tiền thừa được bỏ qua nếu nó là dust)
- Ký với khóa chủ sở hữu plot
- Phát sóng đến mạng

Trả về `txid`, `hex`, `plot_address` và `forging_address`. `fee_rate` tùy chọn tính bằng BTCX/kvB.

**Triển khai:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Tạo giao dịch thu hồi:
- Tự động chọn UTXO lớn nhất từ địa chỉ plot để chứng minh quyền sở hữu
- Xây dựng giao dịch với OP_RETURN + đầu ra tiền thừa (tiền thừa được bỏ qua nếu nó là dust)
- Ký với khóa chủ sở hữu plot
- Phát sóng đến mạng

Trả về `txid`, `hex` và `plot_address`.

**Triển khai:** `src/pocx/rpc/assignments_wallet.cpp`

#### Giao dịch Bị từ chối

Nếu mempool cục bộ không chấp nhận giao dịch (ví dụ `plot-not-available-for-assignment`, `cannot-revoke-inactive` hoặc một xung đột mempool), cả hai lệnh thất bại với `RPC_TRANSACTION_REJECTED` và ví từ bỏ giao dịch, nên các input của nó có thể chi tiêu trở lại và giao dịch không được gửi lại sau đó. Với `-walletbroadcast=0`, giao dịch chỉ được ghi lại trong ví và không có kiểm tra nào được thực hiện.

### Tạo Giao dịch Ví

Quy trình tạo giao dịch ví:

```cpp
1. Phân tích và xác thực địa chỉ (phải là P2WPKH bech32)
2. Xây dựng đầu ra OP_RETURN
3. Xác định mức phí; chỉ các coin đã xác nhận được sử dụng
4. Bắt đầu với UTXO lớn nhất từ địa chỉ plot (chứng minh quyền sở hữu)
5. Thêm các input plot khác, rồi các input ví khác, cho đến khi đủ chi trả phí
6. Thêm đầu ra tiền thừa, hoặc không có tiền thừa nếu tiền thừa là dust
7. Ký một lần với SIGHASH_ALL
8. RPC commit và phát sóng giao dịch
```

**Insight chính:** Ví phải chi tiêu từ địa chỉ plot để chứng minh quyền sở hữu, vì vậy nó tự động buộc chọn coin từ địa chỉ đó.

**Triển khai:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Cấu trúc Tệp

### Các Tệp Triển khai Lõi

```
src/
├── coins.h                        # Struct ForgingAssignment, phương thức CCoinsViewCache
├── coins.cpp                      # Quản lý cache, ghi batch
│
├── txdb.h                         # Phương thức ủy quyền CCoinsViewDB
├── txdb.cpp                       # Đọc/ghi cơ sở dữ liệu
│
├── undo.h                         # Cấu trúc ForgingUndo cho reorg
│
├── validation.cpp                 # Tích hợp ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Định dạng OP_RETURN, phân tích, xác minh
    │   ├── opcodes.cpp            # Định nghĩa marker, ops OP_RETURN, kiểm tra quyền sở hữu
    │   ├── assignment_state.h     # Helper GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Hàm truy vấn trạng thái ủy quyền
    │   ├── replay.h               # Tổ chức lại/replay hiệu ứng ủy quyền
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (đường dẫn reorg)
    │   ├── transactions.h         # API tạo giao dịch ví
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Lệnh RPC node (không cần ví)
    │   ├── assignments.cpp        # RPC get_assignment
    │   ├── assignments_wallet.h   # Lệnh RPC ví
    │   └── assignments_wallet.cpp # RPC create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, mục tiêu cơ sở genesis, lịch trình nén
```

> **Lưu ý:** Các hằng số độ trễ ủy quyền `nForgingAssignmentDelay` / `nForgingRevocationDelay` nằm trong `Consensus::Params` của Bitcoin Core (`src/consensus/params.h`) và được đặt theo từng mạng trong `src/kernel/chainparams.cpp` — không phải trong `pocx/consensus/params.h`.

## Đặc điểm Hiệu năng

### Hoạt động Cơ sở Dữ liệu

- **Lấy ủy quyền hiện tại:** O(n) - quét tất cả ủy quyền cho địa chỉ plot để tìm gần nhất
- **Lấy lịch sử ủy quyền:** O(n) - duyệt tất cả ủy quyền cho plot
- **Tạo ủy quyền:** O(1) - một insert đơn
- **Thu hồi ủy quyền:** O(1) - một update đơn
- **Reorg (mỗi ủy quyền):** O(1) - áp dụng dữ liệu undo trực tiếp

Trong đó n = số ủy quyền cho một plot (thường nhỏ, < 10)

### Sử dụng Bộ nhớ

- **Mỗi ủy quyền:** ~160 byte (struct ForgingAssignment)
- **Overhead cache:** Overhead hash map cho theo dõi dirty
- **Khối điển hình:** <10 ủy quyền = <2 KB bộ nhớ

### Sử dụng Đĩa

- **Mỗi ủy quyền:** ~200 byte trên đĩa (với overhead LevelDB)
- **10000 ủy quyền:** ~2 MB không gian đĩa
- **Không đáng kể so với tập UTXO:** <0.001% chainstate điển hình

## Hạn chế Hiện tại và Công việc Tương lai

### Cắt tỉa Lịch sử Ủy quyền

**Hiện tại:** Tất cả ủy quyền được lưu vô thời hạn

**Tác động:** ~200 byte mỗi ủy quyền mãi mãi

**Tương lai:** Cắt tỉa tùy chọn các ủy quyền đã thu hồi hoàn toàn cũ hơn N khối

**Lưu ý:** Không chắc cần thiết - ngay cả 1 triệu ủy quyền = 200 MB

## Trạng thái Testing

### Các Test Đã Triển khai

- ✅ Phân tích và xác thực OP_RETURN
- ✅ Xác minh quyền sở hữu
- ✅ Tạo ủy quyền ConnectBlock
- ✅ Thu hồi ConnectBlock
- ✅ Xử lý reorg DisconnectBlock
- ✅ Hoạt động đọc/ghi cơ sở dữ liệu
- ✅ Chuyển đổi trạng thái (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
- ✅ Lệnh RPC (get_assignment, create_assignment, revoke_assignment)
- ✅ Tạo giao dịch ví

### Các Vùng Coverage Test

- Unit test: `src/pocx/test/pocx_*_tests.cpp`
- Integration test: `test/pocx/functional/feature_pocx_*.py`

## Quy tắc Đồng thuận

### Quy tắc Tạo Ủy quyền

1. **Quyền sở hữu:** Giao dịch phải được ký bởi chủ sở hữu plot (input P2WPKH từ địa chỉ plot, SIGHASH_ALL thuần)
2. **Trạng thái:** Plot phải ở trạng thái UNASSIGNED hoặc REVOKED
3. **Định dạng:** OP_RETURN hợp lệ với marker POCX + 2x địa chỉ 20-byte
4. **Tính duy nhất:** Một ủy quyền hoạt động cho mỗi plot tại một thời điểm, và tối đa một ủy quyền cho mỗi plot trong mỗi khối

### Quy tắc Thu hồi

1. **Quyền sở hữu:** Giao dịch phải được ký bởi chủ sở hữu plot (input P2WPKH từ địa chỉ plot, SIGHASH_ALL thuần)
2. **Trạng thái:** Plot phải ở trạng thái ASSIGNED (không phải ASSIGNING, REVOKING hay REVOKED)
3. **Định dạng:** OP_RETURN hợp lệ với marker XCOP + địa chỉ 20-byte
4. **Tính duy nhất:** Tối đa một thu hồi cho mỗi plot trong mỗi khối, và không có thu hồi nào cho plot được ủy quyền trong cùng khối

### Quy tắc Kích hoạt

- **Kích hoạt ủy quyền:** `assignment_height + nForgingAssignmentDelay`
- **Kích hoạt thu hồi:** `revocation_height + nForgingRevocationDelay`
- **Độ trễ:** Có thể cấu hình cho mỗi mạng (mainnet/testnet: 30 khối ≈ 1 giờ cho ủy quyền, 720 khối ≈ 1 ngày cho thu hồi; regtest: 4 và 8)

### Xác thực Khối

- Ủy quyền/thu hồi không hợp lệ → khối bị từ chối (lỗi đồng thuận)
- Đầu ra OP_RETURN tự động bị loại khỏi tập UTXO (hành vi Bitcoin tiêu chuẩn)
- Xử lý ủy quyền xảy ra trước cập nhật UTXO trong ConnectBlock

## Kết luận

Hệ thống ủy quyền forging PoCX như đã triển khai cung cấp:

- ✅ **Đơn giản:** Giao dịch Bitcoin tiêu chuẩn, không có UTXO đặc biệt
- ✅ **Hiệu quả Chi phí:** Không yêu cầu dust, chỉ phí giao dịch
- ✅ **An toàn Reorg:** Dữ liệu undo toàn diện khôi phục trạng thái đúng
- ✅ **Cập nhật Nguyên tử:** Nhất quán cơ sở dữ liệu thông qua batch LevelDB
- ✅ **Lịch sử Đầy đủ:** Dấu vết kiểm toán hoàn chỉnh của tất cả ủy quyền theo thời gian
- ✅ **Kiến trúc Sạch:** Sửa đổi Bitcoin Core tối thiểu, mã PoCX cô lập
- ✅ **Sẵn sàng Production:** Đã triển khai đầy đủ, tested và hoạt động

### Chất lượng Triển khai

- **Tổ chức mã:** Xuất sắc - tách biệt rõ ràng giữa Bitcoin Core và PoCX
- **Xử lý lỗi:** Xác thực đồng thuận toàn diện
- **Tài liệu:** Comment mã và cấu trúc được tài liệu tốt
- **Testing:** Chức năng lõi đã test, tích hợp đã xác minh

### Quyết định Thiết kế Chính Đã Xác nhận

1. ✅ Cách tiếp cận chỉ OP_RETURN (so với dựa trên UTXO)
2. ✅ Lưu trữ cơ sở dữ liệu riêng (so với Coin extraData)
3. ✅ Theo dõi lịch sử đầy đủ (so với chỉ hiện tại)
4. ✅ Quyền sở hữu bằng chữ ký (so với chi tiêu UTXO)
5. ✅ Độ trễ kích hoạt (ngăn tấn công reorg)

Hệ thống thành công đạt được tất cả mục tiêu kiến trúc với triển khai sạch, dễ bảo trì.

---

[← Trước: Đồng thuận và Đào](3-consensus-and-mining.md) | [Mục lục](index.md) | [Tiếp: Đồng bộ Thời gian →](5-timing-security.md)
