[← Trước: Định dạng Plot](2-plot-format.md) | [Mục lục](index.md) | [Tiếp: Ủy quyền Forging →](4-forging-assignments.md)

---

# Chương 3: Quy trình Đồng thuận và Đào Bitcoin-PoCX

Đặc tả kỹ thuật đầy đủ về cơ chế đồng thuận và quy trình đào PoCX (Proof of Capacity thế hệ mới) được tích hợp vào Bitcoin Core.

---

## Mục lục

1. [Tổng quan](#tổng-quan)
2. [Kiến trúc Đồng thuận](#kiến-trúc-đồng-thuận)
3. [Quy trình Đào](#quy-trình-đào)
4. [Xác thực Khối](#xác-thực-khối)
5. [Hệ thống Ủy quyền](#hệ-thống-ủy-quyền)
6. [Lan truyền Mạng](#lan-truyền-mạng)
7. [Chi tiết Kỹ thuật](#chi-tiết-kỹ-thuật)
8. [Phụ lục: Đặc tả Thuật toán](#phụ-lục-đặc-tả-thuật-toán)

---

## Tổng quan

Bitcoin-PoCX triển khai một cơ chế đồng thuận Proof of Capacity thuần túy như sự thay thế hoàn toàn cho Proof of Work của Bitcoin. Đây là một chuỗi mới không có yêu cầu tương thích ngược.

**Các Thuộc tính Chính:**
- **Tiết kiệm Năng lượng:** Đào sử dụng các tệp plot được tạo trước thay vì hash tính toán
- **Deadline Time-Bended:** Biến đổi phân phối (mũ→Weibull, hình dạng k=3) giảm variance thời gian khối trong khi vẫn giữ trung bình 120 giây
- **Hỗ trợ Ủy quyền:** Chủ sở hữu plot có thể ủy quyền quyền forging cho các địa chỉ khác
- **Tích hợp C++ Native:** Các thuật toán mật mã được triển khai trong C++ để xác thực đồng thuận

**Luồng Đào:**
```
Thợ đào Bên ngoài → get_mining_info → Tính toán Nonce → submit_nonce →
Hàng đợi Forger → Chờ Deadline → Forging Khối → Lan truyền Mạng →
Xác thực Khối → Mở rộng Chuỗi
```

---

## Kiến trúc Đồng thuận

### Cấu trúc Khối

Các khối PoCX mở rộng cấu trúc khối của Bitcoin với các trường đồng thuận bổ sung:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed plot (32 byte)
    std::array<uint8_t, 20> account_id;       // Địa chỉ plot (20-byte hash160)
    uint32_t compression;                     // Cấp độ mở rộng; phải nằm trong [min, target] của chiều cao khối (hiện tại 1-2, tối đa 7)
    uint64_t nonce;                           // Mining nonce (64-bit)
    uint64_t quality;                         // Chất lượng được khai báo (đầu ra hash PoC)
};

class CBlockHeader {
    // Các trường Bitcoin tiêu chuẩn
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Các trường đồng thuận PoCX (thay thế nBits và nNonce)
    int nHeight;                              // Chiều cao khối (xác thực không cần ngữ cảnh)
    uint256 generationSignature;              // Chữ ký sinh (entropy đào)
    uint64_t nBaseTarget;                     // Tham số độ khó (độ khó nghịch đảo)
    PoCXProof pocxProof;                      // Bằng chứng đào

    // Các trường chữ ký khối
    std::array<uint8_t, 33> vchPubKey;        // Khóa công khai nén (33 byte)
    std::array<uint8_t, 65> vchSignature;     // Chữ ký compact (65 byte)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Các giao dịch
};
```

**Lưu ý:** Chữ ký (`vchSignature`) được loại trừ khỏi tính toán hash khối để ngăn khả năng thay đổi.

**Triển khai:** `src/primitives/block.h`

### Chữ ký Sinh

Chữ ký sinh tạo entropy đào và ngăn các tấn công tính toán trước.

**Tính toán:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Khối Genesis:** Sử dụng chữ ký sinh khởi tạo được hardcode

**Triển khai:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (được gọi từ `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (Độ khó)

Base target là nghịch đảo của độ khó - giá trị cao hơn nghĩa là đào dễ hơn.

**Thuật toán Điều chỉnh:**
- Thời gian khối mục tiêu: 120 giây (tất cả các mạng)
- Khoảng điều chỉnh: Mỗi khối
- Sử dụng trung bình trượt của các base target gần đây
- Được giới hạn để ngăn dao động độ khó cực đoan

**Triển khai:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (được tính trong `src/node/blockstorage.cpp` khi một mục chỉ mục khối được tạo và được lưu đệm dưới dạng `CBlockIndex::nNextBaseTarget`); kích thước cửa sổ trong `src/consensus/params.h`

### Các Cấp độ Mở rộng

PoCX hỗ trợ proof-of-work có thể mở rộng trong các tệp plot thông qua các cấp độ mở rộng (Xn).

Trong mã nguồn, các trường RPC và tên lỗi, cấp độ mở rộng được gọi là *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Hai từ này có cùng một nghĩa.

**Giới hạn Động:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Cấp độ tối thiểu được chấp nhận
    uint32_t nPoCXTargetCompression;  // Cấp độ khuyến nghị
};
```

**Lịch trình Tăng Mở rộng:**
- Tại các halving 1, 3, 7, 15 và 31 (khoảng các năm 4, 12, 28, 60 và 124), cấp độ tối thiểu và cấp độ target mỗi cấp tăng thêm 1
- Duy trì biên độ an toàn giữa chi phí tạo plot và chi phí tra cứu
- Cấp độ mở rộng tối đa: 7 (target = min + 1, với min dừng ở mức trần 6)

**Triển khai:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Quy trình Đào

### 1. Lấy Thông tin Đào

**Lệnh RPC:** `get_mining_info`

**Quy trình:**
1. Gọi `GetNewBlockContext(chainman)` để lấy trạng thái blockchain hiện tại
2. Tính toán giới hạn nén động cho chiều cao hiện tại
3. Trả về các tham số đào

**Phản hồi:**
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

Chỉ các trường đặc thù PoCX được hiển thị. Phản hồi cũng chứa các trường `getmininginfo` tiêu chuẩn: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, và tùy chọn `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Triển khai:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Lưu ý:**
- `cs_main` được giữ trong suốt thời gian của lệnh gọi
- `target_quality` luôn là giá trị uint64 tối đa (không được sử dụng)
- `block_hash` là hash của đỉnh chuỗi; nó phải được gửi lại trong `submit_nonce` và là chỉ báo lỗi thời

### 2. Đào Bên ngoài

**Trách nhiệm thợ đào bên ngoài:**
1. Đọc các tệp plot từ đĩa
2. Tính scoop dựa trên chữ ký sinh và chiều cao
3. Tìm nonce với deadline tốt nhất
4. Gửi đến node qua `submit_nonce`

**Định dạng Tệp Plot:**
- Dựa trên định dạng POC2 (Burstcoin)
- Được cải tiến với các bản sửa bảo mật và cải thiện khả năng mở rộng

**Triển khai Thợ đào:** Bên ngoài (ví dụ, dựa trên Scavenger)

### 3. Gửi và Xác thực Nonce

**Lệnh RPC:** `submit_nonce`

**Tham số:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (tùy chọn)
```

- `raw_quality` chỉ mang tính tham khảo: node tính lại chất lượng và không sử dụng giá trị được gửi
- `coinbase_outputs` là phần chia thanh toán pool tùy chọn, một mảng `{address, amount_sat}`

**Kết quả:** `{ "raw_quality": ..., "poc_time": ... }` (chất lượng đã tính và thời gian forge Time Bended tính bằng giây)

**Luồng Xác thực (Thứ tự Tối ưu):**

#### Bước 1: Xác thực Định dạng Nhanh
```cpp
// Account ID: 40 ký tự hex = 20 byte
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 ký tự hex = 32 byte
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Bước 2: Lấy Ngữ cảnh
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Trả về: height, generation_signature, base_target, block_hash
```

**Khóa:** `cs_main` được lấy trong thời gian ngắn khi lấy ngữ cảnh và xác minh ví

#### Bước 3: Xác thực Ngữ cảnh
```cpp
// Kiểm tra chiều cao
if (height != context.height) reject;

// Kiểm tra hash khối
if (block_hash != context.block_hash) reject;

// Kiểm tra chữ ký sinh
if (submitted_gen_sig != context.generation_signature) reject;

// Kiểm tra base target
if (base_target != context.base_target) reject;
```

#### Bước 4: Xác minh Ví
```cpp
// Xác định người ký hiệu lực (xem xét ủy quyền)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Kiểm tra mọi ví đã tải để tìm khóa riêng của người ký hiệu lực
// haveAccountKey() trả về Available, Locked hoặc Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Hỗ trợ Ủy quyền:** Chủ sở hữu plot có thể ủy quyền quyền forging cho địa chỉ khác. Ví phải có khóa cho người ký hiệu lực, không nhất thiết là chủ sở hữu plot. Chỉ cần một ví có khóa khả dụng là đủ; ví bị khóa được báo cáo riêng để người vận hành có thể mở khóa.

#### Bước 5: Xác thực Nén
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Bước 6: Xác thực Bằng chứng
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 byte
    block_height,
    nonce,
    seed,                // 32 byte
    compression,
    &result             // Đầu ra: quality
);
```

**Thuật toán:**
1. Giải mã chữ ký sinh từ hex
2. Tính chất lượng ở cấp độ nén được chỉ định
3. Tính deadline thô = quality / base_target (không kiểm tra ngưỡng)
4. Trả về giá trị chất lượng thô

**Triển khai:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Bước 7: Tính toán Time Bending
```cpp
// Deadline đã điều chỉnh độ khó thô (giây)
uint64_t raw_deadline = quality / base_target;

// Deadline time-bended (giây), trả về cho thợ đào dưới dạng poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Công thức Time Bending:**
```
Y = scale * (X^(1/3))
trong đó:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Mục đích:** Biến đổi phân phối mũ thành Weibull (hình dạng k=3). Các lời giải rất tốt được forge muộn hơn (mạng có thời gian quét các đĩa của mình) và các lời giải kém được forge sớm hơn. Điều này rút ngắn các khối dài trong khi vẫn giữ trung bình 120 giây.

**Triển khai:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Bước 8: Gửi cho Forger
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // chỉ báo lỗi thời duy nhất
    coinbase_outputs  // phần chia thanh toán pool tùy chọn (rỗng = một đầu ra duy nhất)
);
```

**Thiết kế Dựa trên Hàng đợi:**
- Submission được thêm vào hàng đợi (bị từ chối nếu hàng đợi đầy — `MAX_QUEUE_SIZE` = 1000, lỗi `"Submission queue is full, please try again later"`)
- RPC trả về ngay lập tức
- Thread worker xử lý bất đồng bộ

**Triển khai:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Xử lý Hàng đợi Forger

**Kiến trúc:**
- Thread worker đơn liên tục
- Hàng đợi gửi FIFO
- Trạng thái forging được bảo vệ bởi `m_forging_mutex` (được ghi bởi thread worker, được đọc bởi callback forge phòng thủ từ quá trình xác thực)
- `cs_main` chỉ được lấy trong thời gian ngắn, không bao giờ được giữ trong khi chờ

**Vòng lặp Chính Thread Worker:**
```cpp
while (!shutdown) {
    // 1. Yêu cầu forge phòng thủ (ưu tiên cao nhất)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Kiểm tra submission đã xếp hàng
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Chờ deadline hoặc submission mới
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // thức dậy ít nhất mỗi 30 giây
    }
}
```

**Forging Phòng thủ:** Khi một khối cạnh tranh cho cùng đỉnh chuỗi đến, quá trình xác thực gọi `TryDefensiveForge()` thông qua một callback đã đăng ký. Nếu lời giải cục bộ có chất lượng tốt hơn (thấp hơn), worker forge ngay lập tức thay vì chờ deadline của nó, và khối đến bị từ chối với `"pocx-defensive-forge"`. Xem [Chương 5: Đồng bộ Thời gian và Bảo mật](5-timing-security.md#cơ-chế-forging-phòng-thủ).

**Logic ProcessSubmission:**
```
1. Lấy ngữ cảnh mới: GetNewBlockContext(*chainman)

2. Kiểm tra lỗi thời (loại bỏ âm thầm):
   - block_hash không khớp → loại bỏ (bao gồm chiều cao, gen_sig và reorg)

3. Tính deadline Time Bended:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. So sánh chất lượng (thấp hơn = tốt hơn):
   - Nếu quality >= current_best cho cùng đỉnh chuỗi → loại bỏ

5. Cập nhật trạng thái forging:
   - Hủy forging hiện tại (nếu tìm thấy tốt hơn)
   - Lưu: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Tính: forge_time = tip_block_time + deadline
   - Lưu hash đỉnh chuỗi để phát hiện reorg
```

**Triển khai:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Chờ Deadline và Forging Khối

**WaitForDeadlineOrNewSubmission:**

**Điều kiện Chờ:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Khi Deadline Đạt được - Xác thực Ngữ cảnh Mới:**
```
1. Lấy ngữ cảnh hiện tại: GetNewBlockContext(*chainman)

2. Xác thực hash đỉnh chuỗi (bao gồm chiều cao, gen_sig và reorg):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Trường hợp biên base target:
   if (forging_base_target != current_base_target) {
       // Tính lại deadline với base target mới
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Chờ lại
   }

4. Tất cả hợp lệ → ForgeBlock()
```

**Quy trình ForgeBlock:**

```
1. Xác định người ký hiệu lực (hỗ trợ ủy quyền):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Tạo coinbase script:
   coinbase_script = P2WPKH(effective_signer);  // Trả cho người ký hiệu lực

3. Tạo block template:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Phần chia thanh toán pool tùy chọn:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // phần còn lại cho người ký hiệu lực

5. Thêm bằng chứng PoCX:
   block.pocxProof.account_id = plot_address;    // Địa chỉ plot gốc
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Tính lại merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Chỉ với forging phòng thủ: đẩy nTime tới deadline ban đầu (trước khi ký)

8. Ký khối (wallet->signPoCXBlock):
   // Sử dụng khóa người ký hiệu lực (có thể khác chủ sở hữu plot)
   block.vchPubKey = effective_signer_pubkey;    // đặt trước, vì hash khối bao gồm nó
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Gửi vào chuỗi:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Xử lý kết quả:
   if (accepted) {
       log_success();
       reset_forging_state();  // Sẵn sàng cho khối tiếp theo
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Triển khai:**
- Điều phối: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Bước 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Ký: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Quyết định Thiết kế Quan trọng:**
- Coinbase mặc định trả cho người ký hiệu lực (một đầu ra, tôn trọng ủy quyền); phần chia `coinbase_outputs` tùy chọn trả cho các đầu ra được liệt kê và gửi phần còn lại cho người ký hiệu lực. Đích đến của coinbase không được đồng thuận thực thi
- Bằng chứng chứa địa chỉ plot gốc (để xác thực)
- Chữ ký từ khóa người ký hiệu lực (bằng chứng sở hữu)
- Tạo template tự động bao gồm các giao dịch mempool

---

## Xác thực Khối

### Luồng Xác thực Khối Đến

Khi một khối được nhận từ mạng hoặc gửi cục bộ, nó trải qua xác thực trong nhiều giai đoạn:

### Giai đoạn 1: Xác thực Header (CheckBlockHeader)

**Xác thực Không cần Ngữ cảnh:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Xác thực PoCX (khi ENABLE_POCX được định nghĩa, fCheckPOW được đặt và chiều cao > 0):**

1. **Xác thực Chữ ký**: Xác minh chữ ký khối qua `VerifyPoCXBlockCompactSignature()` (lỗi: `"bad-pocx-sig"`)
2. **Kiểm tra Phạm vi Nén**: Xác minh `compression` nằm trong giới hạn từ `GetPoCXCompressionBounds()` (lỗi: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Xác thực bằng chứng PoC đầy đủ qua `ValidateProofOfCapacity()` (lỗi: `"bad-pocx-proof"`)
4. **Khớp Chất lượng**: Chất lượng được gửi phải khớp với chất lượng đã tính (lỗi: `"bad-pocx-quality-mismatch"`)

Các bước 3 và 4 được bỏ qua khi `skip_pocx_proof` được đặt, tức là bằng chứng của header đã được xác thực (xác thực batch trong quá trình đồng bộ header, `src/pocx/consensus/batch_validation.cpp`). Trên regtest, một bằng chứng tổng hợp tất định được chấp nhận thay cho chúng (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Triển khai:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Giai đoạn 2: Xác thực Khối (CheckBlock)

**Xác thực:**
- Tính đúng merkle root
- Tính hợp lệ giao dịch
- Yêu cầu coinbase
- Giới hạn kích thước khối
- Quy tắc đồng thuận Bitcoin tiêu chuẩn

**Triển khai:** `src/validation.cpp:CheckBlock()`

### Giai đoạn 3: Xác thực Header theo Ngữ cảnh (ContextualCheckBlockHeader)

**Xác thực Đặc thù PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Bước 1: Xác thực chiều cao khối
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Bước 2: Xác thực chữ ký sinh
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Bước 3: Xác thực base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Bước 4: Timestamp không quá xa trong tương lai (MAX_FUTURE_BLOCK_TIME = 15 giây)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Bước 5: Timestamp không lùi về trước
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Bước 6: Xác minh thời gian deadline (deadline time-bended <= thời gian đã trôi qua)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Bước 7: Forging phòng thủ (không phải quy tắc hợp lệ, peer không bị phạt)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Các bước Xác thực:**
1. **Chiều cao:** Phải bằng chiều cao trước đó + 1
2. **Chữ ký Sinh:** Phải khớp với giá trị được tính từ khối trước
3. **Base Target:** Phải khớp với giá trị được tính trước từ khối trước
4. **Giới hạn Tương lai:** Timestamp đi trước đồng hồ cục bộ tối đa 15 giây
5. **Thời gian Đơn điệu:** Timestamp không sớm hơn timestamp của khối trước
6. **Thời gian Deadline:** Deadline time-bended phải ≤ thời gian đã trôi qua
7. **Forging Phòng thủ:** Khối bị từ chối nếu forger cục bộ đang giữ lời giải tốt hơn cho cùng đỉnh chuỗi (xem [Chương 5](5-timing-security.md#cơ-chế-forging-phòng-thủ))

**Triển khai:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Giai đoạn 4: Kết nối Khối (ConnectBlock)

**Xác thực theo Ngữ cảnh Đầy đủ:**

```cpp
#ifdef ENABLE_POCX
    // Xác thực chữ ký mở rộng với hỗ trợ ủy quyền
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Xác thực Chữ ký Mở rộng:**
1. Thực hiện xác thực chữ ký cơ bản
2. Trích xuất account ID từ pubkey khôi phục
3. Lấy người ký hiệu lực cho địa chỉ plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Xác minh pubkey account khớp người ký hiệu lực

**Logic Ủy quyền:**
```cpp
// Hàm thuần túy: bên gọi phân giải ủy quyền qua
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) và truyền nó vào
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Trả về người ký được ủy quyền
    }

    return plotAddress;  // Không có ủy quyền - chủ sở hữu plot ký
}
```

**Triển khai:**
- Kết nối: `src/validation.cpp:ConnectBlock()`
- Xác thực mở rộng: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Logic ủy quyền: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Giai đoạn 5: Kích hoạt Chuỗi

**Luồng ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Xác thực và lưu vào đĩa
    2. ActivateBestChain → Cập nhật đỉnh chuỗi nếu đây là chuỗi tốt nhất
    3. Thông báo mạng về khối mới
```

**Triển khai:** `src/validation.cpp:ProcessNewBlock()`

### Tóm tắt Xác thực

**Đường dẫn Xác thực Hoàn chỉnh:**
```
Nhận Khối
    ↓
CheckBlockHeader (chữ ký, nén, bằng chứng PoC, khớp chất lượng)
    ↓
CheckBlock (giao dịch, merkle)
    ↓
ContextualCheckBlockHeader (chiều cao, gen sig, base target, deadline)
    ↓
ConnectBlock (chữ ký mở rộng với ủy quyền, chuyển đổi trạng thái)
    ↓
ActivateBestChain (xử lý reorg, mở rộng chuỗi)
    ↓
Lan truyền Mạng
```

---

## Hệ thống Ủy quyền

### Tổng quan

Ủy quyền cho phép chủ sở hữu plot ủy quyền quyền forging cho các địa chỉ khác trong khi vẫn duy trì quyền sở hữu plot.

**Các Trường hợp Sử dụng:**
- Đào pool (plot ủy quyền cho địa chỉ pool)
- Cold storage (khóa đào tách biệt với quyền sở hữu plot)
- Đào đa bên (cơ sở hạ tầng chia sẻ)

### Kiến trúc Ủy quyền

**Thiết kế Chỉ OP_RETURN:**
- Ủy quyền được lưu trong đầu ra OP_RETURN (không có UTXO)
- Không yêu cầu chi tiêu (không dust, không phí giữ)
- Theo dõi trong trạng thái mở rộng CCoinsViewCache
- Được kích hoạt sau khoảng trễ (mặc định: 30 khối; 4 trên regtest)

**Các Trạng thái Ủy quyền:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Không có ủy quyền
    ASSIGNING = 1,   // Ủy quyền đang chờ kích hoạt (khoảng trễ)
    ASSIGNED = 2,    // Ủy quyền hoạt động, cho phép forging
    REVOKING = 3,    // Thu hồi đang chờ (khoảng trễ, vẫn hoạt động)
    REVOKED = 4      // Thu hồi hoàn tất, ủy quyền không còn hoạt động
};
```

### Tạo Ủy quyền

**Định dạng Giao dịch:**
```cpp
Transaction {
    inputs: [...]  // ít nhất một input P2WPKH từ địa chỉ plot (chứng minh quyền sở hữu)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // một push 44 byte (ASSIGNMENT_MARKER)
    ]
}
```

**Quy tắc Xác thực:**
1. Input phải được ký bởi chủ sở hữu plot (chứng minh quyền sở hữu): một input P2WPKH từ địa chỉ plot, được ký với SIGHASH_ALL thuần
2. OP_RETURN chứa dữ liệu ủy quyền hợp lệ
3. Plot phải là UNASSIGNED hoặc REVOKED
4. Không có ủy quyền đang chờ trùng lặp trong mempool, và tối đa một ủy quyền cho mỗi plot trong một khối
5. Phí giao dịch tối thiểu đã được thanh toán

**Kích hoạt:**
- Ủy quyền trở thành ASSIGNING tại chiều cao xác nhận
- Trở thành ASSIGNED sau khoảng trễ (4 khối regtest, 30 khối mainnet)
- Độ trễ ngăn tái ủy quyền nhanh trong các cuộc đua khối

**Triển khai:** `src/pocx/assignments/opcodes.h`, xác thực trong ConnectBlock

### Thu hồi Ủy quyền

**Định dạng Giao dịch:**
```cpp
Transaction {
    inputs: [...]  // ít nhất một input P2WPKH từ địa chỉ plot (chứng minh quyền sở hữu)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // một push 24 byte (REVOCATION_MARKER)
    ]
}
```

**Quy tắc Xác thực:**
1. Cùng bằng chứng quyền sở hữu như đối với ủy quyền
2. Plot phải là ASSIGNED (lỗi: `"cannot-revoke-inactive"`); một ủy quyền vẫn đang trong khoảng trễ kích hoạt thì không thể thu hồi
3. Tối đa một thu hồi cho mỗi plot trong một khối, và không nằm trong cùng khối với một ủy quyền cho plot đó

**Hiệu quả:**
- Trạng thái chuyển sang REVOKING
- Sau `nForgingRevocationDelay` khối (720 mainnet, 8 regtest), chuyển sang REVOKED
- Chủ sở hữu plot có thể forge trở lại sau khi thu hồi có hiệu lực
- Sau đó có thể tạo ủy quyền mới

### Xác thực Ủy quyền Trong Đào

**Xác định Người ký Hiệu lực:**
```cpp
// Trong xác thực submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Trong forging khối
coinbase_script = P2WPKH(effective_signer);  // Mặc định phần thưởng đến đây

// Trong chữ ký khối
signature = effective_signer_key.SignCompact(hash);  // Phải ký với người ký hiệu lực
```

**Xác thực Khối:**
```cpp
// Trong VerifyPoCXBlockCompactSignature (mở rộng)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Các Thuộc tính Chính:**
- Bằng chứng luôn chứa địa chỉ plot gốc
- Chữ ký phải từ người ký hiệu lực
- Coinbase mặc định trả cho người ký hiệu lực (phần chia `coinbase_outputs` tùy chọn, phần còn lại cho người ký hiệu lực; không được đồng thuận thực thi)
- Xác thực sử dụng trạng thái ủy quyền tại chiều cao khối

---

## Lan truyền Mạng

### Thông báo Khối

**Giao thức P2P Bitcoin Tiêu chuẩn:**
1. Khối đã forge được gửi qua `ProcessNewBlock()`
2. Khối được xác thực và thêm vào chuỗi
3. Thông báo mạng: `m_options.signals->BlockConnected()`
4. Lớp P2P phát sóng khối đến các peer

**Triển khai:** net_processing tiêu chuẩn của Bitcoin Core

### Relay Khối

**Compact Blocks (BIP 152):**
- Được sử dụng để lan truyền khối hiệu quả
- Chỉ gửi ID giao dịch ban đầu
- Peer yêu cầu các giao dịch bị thiếu

**Relay Khối Đầy đủ:**
- Dự phòng khi compact block thất bại
- Truyền dữ liệu khối hoàn chỉnh

### Tái tổ chức Chuỗi

**Xử lý Reorg:**
```cpp
// Trong thread worker forger
if (current_tip_hash != stored_tip_hash) {
    // Phát hiện tái tổ chức chuỗi
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Cấp độ Blockchain:**
- Xử lý reorg tiêu chuẩn Bitcoin Core
- Chuỗi tốt nhất được xác định bởi chainwork
- Các khối bị ngắt kết nối được trả về mempool

---

## Chi tiết Kỹ thuật

### Ngăn ngừa Deadlock

**Mẫu Deadlock ABBA (Đã Ngăn ngừa):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Giải pháp:**
1. **submit_nonce:** `cs_main` được lấy hai lần trong thời gian ngắn, không bao giờ được giữ trong khi xác thực bằng chứng
   - `GetNewBlockContext()` xử lý khóa nội bộ
   - Lần lấy ngắn thứ hai để tra cứu ủy quyền
   - Tất cả xác thực trước khi gửi forger

2. **Forger:** Kiến trúc dựa trên hàng đợi
   - Thread worker đơn (được join khi tắt)
   - Ngữ cảnh mới cho mỗi truy cập
   - `cs_main` chỉ được lấy cho các lần tra cứu đỉnh chuỗi ngắn, không bao giờ trong khi đang giữ `cs_wallet`

3. **Kiểm tra Ví:** Thực hiện trước các hoạt động tốn kém
   - Từ chối sớm nếu không có khóa khả dụng
   - Tách biệt với truy cập trạng thái blockchain

### Tối ưu hóa Hiệu năng

**Xác thực Thất bại Nhanh:**
```
1. Kiểm tra định dạng (ngay lập tức)
2. Xác thực ngữ cảnh (nhẹ)
3. Xác minh ví (cục bộ)
4. Xác thực bằng chứng (SIMD tốn kém)
```

**Một lần Lấy Ngữ cảnh:**
- Một lệnh `GetNewBlockContext()` cho mỗi submission
- Cache kết quả cho nhiều kiểm tra
- Thêm một lần lấy cs_main ngắn nữa (tra cứu ủy quyền trong RPC, thời gian đỉnh chuỗi trong forger)

**Hiệu quả Hàng đợi:**
- Cấu trúc submission nhẹ
- Không có base_target/deadline trong hàng đợi (tính lại mới)
- Footprint bộ nhớ tối thiểu

### Xử lý Lỗi thời

**Thiết kế Forger "Đơn giản":**
- Không đăng ký sự kiện validation-interface (hook duy nhất là callback forge phòng thủ được gọi từ quá trình xác thực header)
- Xác thực lazy khi cần
- Loại bỏ âm thầm các submission lỗi thời

**Lợi ích:**
- Kiến trúc đơn giản
- Không đồng bộ hóa phức tạp
- Mạnh mẽ với các trường hợp biên

**Các Trường hợp Biên được Xử lý:**
- Thay đổi hash đỉnh chuỗi (khối mới, chiều cao mới, chữ ký sinh mới) → loại bỏ
- Thay đổi base target → tính lại deadline
- Reorg → đặt lại trạng thái forging

### Chi tiết Mật mã

**Chữ ký Sinh:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash Chữ ký Khối:**
```cpp
// Dùng HashWriter (double-SHA256) với tuần tự hóa Bitcoin (chuỗi có tiền tố độ dài)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Định dạng Chữ ký Compact:**
- 65 byte: [recovery_id][r][s]
- Cho phép khôi phục khóa công khai
- Sử dụng để tiết kiệm không gian

**Account ID:**
- HASH160 20-byte của khóa công khai nén
- Cùng hash khóa 20 byte như witness program của P2WPKH; PoCX chỉ chấp nhận địa chỉ P2WPKH (bech32)

### Hạn chế Đã biết

1. Không có metrics hiệu năng (tỷ lệ submission, phân phối deadline)
2. Không có phân loại lỗi chi tiết cho thợ đào
3. Truy vấn trạng thái forger hạn chế (deadline hiện tại, độ sâu hàng đợi)

---

## Tham chiếu Mã

**Triển khai Lõi:**
- Giao diện RPC: `src/pocx/rpc/mining.cpp`
- Hàng đợi Forger: `src/pocx/mining/scheduler.cpp`
- Xác thực Bằng chứng: `src/pocx/consensus/proof.cpp`
- Xác thực Chữ ký: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Xác thực Khối: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Logic Ủy quyền: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Quản lý Ngữ cảnh: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Cấu trúc Dữ liệu:**
- Định dạng Khối: `src/primitives/block.h`
- Tham số Đồng thuận: `src/consensus/params.h`
- Theo dõi Ủy quyền: `src/coins.h` (mở rộng CCoinsViewCache)

---

## Phụ lục: Đặc tả Thuật toán

### Công thức Time Bending

**Định nghĩa Toán học:**
```
raw_deadline = quality / base_target  (thô)

time_bended_deadline = scale * (raw_deadline)^(1/3)

trong đó:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Triển khai:**
- Số học dấu phẩy cố định (định dạng Q42)
- Tính căn bậc ba chỉ số nguyên
- Tối ưu cho số học 256-bit

### Tính toán Chất lượng

**Quy trình:**
1. Suy ra chỉ số scoop (0–4095) từ chữ ký sinh và chiều cao
2. Lấy scoop đó của nonce ở cấp độ mở rộng được khai báo: thợ đào đọc nó từ plot, validator tái tạo nó (XOR của 2^level nonce cơ sở)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Kết quả chính là chất lượng (càng thấp càng tốt)

**Mở rộng:**
- Cấp độ X0: POC2 baseline (lý thuyết)
- Cấp độ X1: XOR-transpose baseline
- Cấp độ Xn: 2^(n-1) × X1 work được nhúng
- Mở rộng cao hơn = nhiều công việc tạo plot hơn

### Điều chỉnh Base Target

**Điều chỉnh mỗi khối:**
1. Tính trung bình trượt của các base target gần đây
2. Tính timespan thực tế so với timespan mục tiêu cho cửa sổ cuộn
3. Điều chỉnh base target tỷ lệ
4. Giới hạn để ngăn dao động cực đoan

**Công thức:**
```
avg_base_target = moving_average(recent base targets)

// Hiệu chỉnh lai: thời gian đồng hồ thực được điều chỉnh theo các deadline đã bend
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target của mỗi khối trong cửa sổ (deadline thô, chưa bend của khối đó)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // không bao giờ dễ hơn genesis
new_base_target = max(new_base_target, 1)
```

Khối ngay sau genesis sử dụng base target của genesis mà không thay đổi.

---

*Tài liệu này phản ánh triển khai đồng thuận PoCX tính đến v31.3.1-pocx (tháng 12 năm 2026).*

---

[← Trước: Định dạng Plot](2-plot-format.md) | [Mục lục](index.md) | [Tiếp: Ủy quyền Forging →](4-forging-assignments.md)
