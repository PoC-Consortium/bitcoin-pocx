[← 이전: 네트워크 매개변수](6-network-parameters.md) | [📘 목차](index.md) | [다음: 지갑 가이드 →](8-wallet-guide.md)

---

# 7장: RPC 인터페이스 참조

채굴 RPC, 할당 관리 및 수정된 블록체인 RPC를 포함한 Bitcoin-PoCX RPC 명령어의 완전한 참조입니다.

---

## 목차

1. [구성](#구성)
2. [PoCX 채굴 RPC](#pocx-채굴-rpc)
3. [할당 RPC](#할당-rpc)
4. [수정된 블록체인 RPC](#수정된-블록체인-rpc)
5. [비활성화 및 제한된 RPC](#비활성화-및-제한된-rpc)
6. [통합 예제](#통합-예제)
7. [오류 처리](#오류-처리)

---

## 구성

### 채굴 RPC

`get_mining_info`는 `ENABLE_POCX=ON`으로 컴파일하면 항상 사용할 수 있으며, `submit_nonce`는 추가로 지갑이 활성화된 빌드(`ENABLE_WALLET`)가 필요합니다. 표준 RPC 인증이 필요합니다. `submit_nonce`는 제출 큐(1000개 항목)에 의해서만 제한됩니다. 큐가 가득 차면 호출이 실패하며 채굴자는 다시 시도해야 합니다.

**구현**: `src/pocx/rpc/mining.cpp`

---

## PoCX 채굴 RPC

### get_mining_info

**카테고리**: mining

**지갑 필요**: 아니오

**목적**: 외부 채굴자가 플롯 파일을 스캔하고 데드라인을 계산하는 데 필요한 현재 채굴 매개변수를 반환합니다.

**매개변수**: 없음

**반환값**:
```jsonc
{
  "blocks": 12344,                           // 숫자, 현재 블록 높이
  "currentblockweight": 4000,                // 숫자, 선택 (마지막으로 조립된 블록)
  "currentblocktx": 0,                       // 숫자, 선택 (마지막으로 조립된 블록)
  "pooledtx": 3,                             // 숫자, 멤풀 트랜잭션
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // 네트워크 이름
  "signet_challenge": "5121...",             // 16진수, signet 전용
  "generation_signature": "abc123...",       // 16진수, 64자
  "base_target": 36650387592,                // 숫자
  "height": 12345,                           // 숫자, 다음 블록 높이
  "block_hash": "def456...",                 // 16진수, 현재 체인 팁
  "target_quality": 18446744073709551615,    // uint64_max (모든 솔루션 허용)
  "minimum_compression_level": 1,            // 숫자
  "target_compression_level": 2,             // 숫자
  "warnings": []                             // 문자열 배열 (네트워크 및 블록체인 경고)
}
```

**필드 설명**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: 일반 노드 필드, Bitcoin Core의 `getmininginfo`와 동일
- `generation_signature`: 이 블록 높이에 대한 결정론적 채굴 엔트로피
- `base_target`: 현재 난이도 (높을수록 쉬움)
- `height`: 채굴자가 목표로 해야 할 블록 높이
- `block_hash`: 현재 체인 팁의 해시 (채굴 중인 블록의 부모). `submit_nonce`에 변경 없이 그대로 다시 전달해야 하며, 불일치하면 무효화된 것으로 거부됨
- `target_quality`: 품질 임계값 (현재 uint64_max, 필터링 없음)
- `minimum_compression_level`: 허용되는 최소 스케일링 레벨
- `target_compression_level`: 권장 스케일링 레벨

**오류 코드**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: 노드가 블록을 가져오거나 재인덱싱하는 중 (일반적인 네트워크 동기화 중에는 발생하지 않음)

**예시**:
```bash
bitcoin-cli get_mining_info
```

**구현**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**카테고리**: mining

**지갑 필요**: 예 (개인키용)

**목적**: PoCX 채굴 솔루션을 제출합니다. 증명을 검증하고, 시간 왜곡 포징을 위해 큐에 넣고, 예정된 시간에 자동으로 블록을 생성합니다.

**매개변수**:
1. `block_hash` (문자열 16진수, 필수) - 현재 체인 팁의 해시 (`get_mining_info`의 `block_hash`)
2. `height` (숫자, 필수) - 채굴 중인 블록의 높이 (`get_mining_info`의 `height`)
3. `generation_signature` (문자열 16진수, 필수) - 생성 서명 (64자)
4. `base_target` (숫자, 필수) - 이 블록의 기본 목표
5. `account_id` (문자열 16진수, 필수) - 계정 ID (정확히 40 16진수 문자 = 20 바이트; 주소는 허용되지 않음)
6. `seed` (문자열 16진수, 필수) - 플롯 시드 (64 16진수 문자 = 32 바이트)
7. `nonce` (숫자, 필수) - 채굴 논스
8. `compression` (숫자, 필수) - 플롯의 스케일링 레벨; `get_mining_info`의 `minimum_compression_level`..`target_compression_level` 범위 안이어야 함 (현재 1-2)
9. `raw_quality` (숫자, 필수) - 채굴자가 계산한 품질 (참고용; 노드가 다시 계산함)
10. `coinbase_outputs` (배열, 선택) - 풀 지급 분할 `[{"address": "...", "amount_sat": n}, ...]`; 나머지(배분되지 않은 보상과 모든 수수료)는 유효 서명자에게 지급됨. 생략 시 = 유효 서명자에게 단일 출력

**반환값** (성공):
```jsonc
{
  "raw_quality": 120,       // 증명 검증에서 나온 원시 품질
  "poc_time": 45            // 시간 왜곡된 포징 시간 (초)
}
```

`accepted` 필드는 없습니다. 거부 시 RPC는 JSON 객체를 반환하지 **않고** `JSONRPCError`를 던집니다(아래 오류 코드 참조).

**검증 단계**:
1. **형식 검증** (빠른 실패):
   - 계정 ID: 정확히 40 16진수 문자
   - 시드: 정확히 64 16진수 문자
2. **컨텍스트 검증**:
   - 블록 해시가 현재 팁과 일치해야 함
   - 높이가 현재 팁 + 1과 일치해야 함
   - 생성 서명이 현재와 일치해야 함
   - 기본 목표가 현재와 일치해야 함
3. **지갑 확인**:
   - 유효 서명자 결정 (활성 할당 확인)
   - 지갑이 유효 서명자의 개인키를 가지고 있는지 확인
4. **증명 검증** (비용이 큰 작업):
   - 압축 범위로 PoCX 증명 검증
   - 원시 품질 계산
5. **스케줄러 제출**:
   - 시간 왜곡 포징을 위해 논스 큐에 추가
   - forge_time에 블록이 자동 생성됨

**오류 코드** (`JSONRPCError`로 던져짐):
- `RPC_INVALID_PARAMETER`: 잘못된 형식 (account_id, seed), 높이 불일치 (`"Invalid height: expected X, got Y"`), [최소, 목표] 범위를 벗어난 압축 레벨, 또는 형식이 잘못된 `coinbase_outputs` 항목
- `RPC_VERIFY_REJECTED`: 블록 해시 불일치, 생성 서명 불일치, 기본 목표 불일치 또는 증명 검증 실패
- `RPC_INVALID_ADDRESS_OR_KEY`: 유효 서명자의 개인키 없음, 또는 `coinbase_outputs`의 잘못된 주소
- `RPC_TYPE_ERROR`: `coinbase_outputs`의 `amount_sat`이 범위를 벗어남
- `RPC_WALLET_UNLOCK_NEEDED`: 유효 서명자의 키를 보유한 지갑이 잠겨 있음 (`walletpassphrase`로 잠금 해제)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: 제출 큐 가득 참
- `RPC_INTERNAL_ERROR`: PoCX 스케줄러 초기화 실패

**증명 검증 오류 코드** (`RPC_VERIFY_REJECTED` 오류의 메시지 `PoCX validation failed: ...`에 들어 있는 `error_code`; `-2`, `-107`, `-108`은 블록 검증에서만 발생하며 `submit_nonce`에서는 발생하지 않음):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**예시**:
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

**참고**:
- 제출은 비동기 - RPC가 즉시 반환, 블록은 나중에 포징
- 시간 왜곡이 좋은 솔루션을 지연시켜 네트워크 전체 플롯 스캔 허용
- 할당 시스템: 플롯이 할당된 경우, 지갑이 포징 주소 키를 가지고 있어야 함
- 압축 범위가 블록 높이에 따라 동적으로 조정됨

**구현**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## 할당 RPC

### get_assignment

**카테고리**: mining

**지갑 필요**: 아니오

**목적**: 플롯 주소에 대한 포징 할당 상태를 조회합니다. 읽기 전용, 지갑 필요 없음.

**매개변수**:
1. `plot_address` (문자열, 필수) - 플롯 주소 (bech32 P2WPKH 형식)
2. `height` (숫자, 선택) - 조회할 블록 높이 (기본: 현재 팁)

**반환값** (할당 없음):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**반환값** (활성 할당):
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

**반환값** (철회 중):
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

**반환값** (멤풀에 대기 중인 작업, 위의 어느 경우에나 추가됨):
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

`pending`은 `height`가 지정되지 않았고 멤풀에 해당 플롯에 대한 미확인 할당 또는 철회가 있을 때만 나타납니다. `type`은 `"assignment"` 또는 `"revocation"`이며, `forging_address`는 할당의 경우에만 존재합니다. 다른 모든 필드는 확인된 상태를 그대로 나타냅니다.

**할당 상태**:
- `UNASSIGNED`: 할당이 존재하지 않음
- `ASSIGNING`: 할당 tx 확인됨, 활성화 지연 진행 중
- `ASSIGNED`: 할당 활성, 포징 권한 위임됨
- `REVOKING`: 철회 tx 확인됨, 지연 경과까지 여전히 활성
- `REVOKED`: 철회 완료, 포징 권한이 플롯 소유자에게 반환됨

**오류 코드**:
- `RPC_INVALID_ADDRESS_OR_KEY`: 잘못된 주소 또는 P2WPKH (bech32) 아님

**예시**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**구현**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**카테고리**: wallet

**지갑 필요**: 예 (로드되고 잠금 해제되어야 함)

**목적**: 다른 주소(예: 채굴 풀)에 포징 권한을 위임하는 포징 할당 트랜잭션을 생성합니다.

**매개변수**:
1. `plot_address` (문자열, 필수) - 플롯 소유자 주소 (개인키 소유 필수, P2WPKH bech32)
2. `forging_address` (문자열, 필수) - 포징 권한을 할당할 주소 (P2WPKH bech32)
3. `fee_rate` (숫자, 선택) - BTCX/kvB 단위 수수료율 (기본: `0` → 지갑의 표준 최소 수수료 추정치; minRelayFee의 10배 기본값은 Qt GUI 대화상자에만 적용되며 이 RPC에는 적용되지 않음)

**반환값**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**요구사항**:
- 지갑이 로드되고 잠금 해제됨
- 지갑에 plot_address의 개인키 있음
- 두 주소 모두 P2WPKH (bech32 형식: 메인넷 pocx1q..., 테스트넷 tpocx1q...)
- 플롯 주소에 확인된 UTXO 있음 (소유권 증명)
- 플롯이 UNASSIGNED 또는 REVOKED 상태여야 함 (ASSIGNING, ASSIGNED 또는 REVOKING 상태의 플롯은 거부됨; 먼저 철회하고 철회 지연이 지나기를 기다려야 함)

**트랜잭션 구조**:
- 입력: 플롯 주소의 UTXO (소유권 증명)
- 출력: OP_RETURN 스크립트 (46 바이트) = `OP_RETURN` 옵코드 + 1바이트 푸시 길이 + 44바이트 데이터 페이로드 (`POCX` 마커 4 + plot_address 20 + forging_address 20)
- 출력: 지갑에 반환되는 잔돈

**활성화**:
- 확인 시 할당이 ASSIGNING 상태가 됨
- `nForgingAssignmentDelay` 블록 후 ASSIGNED 상태가 됨
- 지연은 체인 포크 중 빠른 재할당 방지

**오류 코드**:
- `RPC_WALLET_NOT_FOUND`: 사용 가능한 지갑 없음
- `RPC_WALLET_UNLOCK_NEEDED`: 지갑 암호화되고 잠김
- `RPC_WALLET_ERROR`: 트랜잭션 생성 실패 (P2WPKH가 아닌 주소, 플롯 주소에 코인 없음, 자금 부족, 수수료 추정, 서명)
- `RPC_TRANSACTION_REJECTED`: 로컬 멤풀이 트랜잭션을 거부함 (예: `plot-not-available-for-assignment`, `assignment-conflict`); 지갑이 트랜잭션을 포기하므로 플롯 코인은 다시 지출 가능해짐

`-walletbroadcast=0`인 경우 트랜잭션은 지갑에만 기록되고 제출되지 않으며, 멤풀 검사는 수행되지 않습니다.

**예시**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**구현**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**카테고리**: wallet

**지갑 필요**: 예 (로드되고 잠금 해제되어야 함)

**목적**: 기존 포징 할당을 철회하고 포징 권한을 플롯 소유자에게 반환합니다.

**매개변수**:
1. `plot_address` (문자열, 필수) - 플롯 주소 (개인키 소유 필수, P2WPKH bech32)
2. `fee_rate` (숫자, 선택) - BTCX/kvB 단위 수수료율 (기본: `0` → 지갑의 표준 최소 수수료 추정치; minRelayFee의 10배 기본값은 Qt GUI 대화상자에만 적용되며 이 RPC에는 적용되지 않음)

**반환값**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**요구사항**:
- 지갑이 로드되고 잠금 해제됨
- 지갑에 plot_address의 개인키 있음
- 플롯 주소가 P2WPKH (bech32 형식)
- 플롯 주소에 확인된 UTXO 있음

**트랜잭션 구조**:
- 입력: 플롯 주소의 UTXO (소유권 증명)
- 출력: OP_RETURN 스크립트 (26 바이트) = `OP_RETURN` 옵코드 + 1바이트 푸시 길이 + 24바이트 데이터 페이로드 (`XCOP` 마커 4 + plot_address 20)
- 출력: 지갑에 반환되는 잔돈

**효과**:
- 철회가 확인되면 상태가 REVOKING으로 전환 (그때까지 `get_assignment`는 이를 `pending`으로 보고)
- 지연 기간 동안 포징 주소가 여전히 포징 가능
- `nForgingRevocationDelay` 블록 후 REVOKED 상태가 됨
- 철회 유효 후 플롯 소유자가 포징 가능
- 철회 완료 후 새 할당 생성 가능

**오류 코드**:
- `RPC_WALLET_NOT_FOUND`: 사용 가능한 지갑 없음
- `RPC_WALLET_UNLOCK_NEEDED`: 지갑 암호화되고 잠김
- `RPC_WALLET_ERROR`: 트랜잭션 생성 실패 (P2WPKH가 아닌 주소, 플롯 주소에 코인 없음, 자금 부족, 수수료 추정, 서명)
- `RPC_TRANSACTION_REJECTED`: 로컬 멤풀이 트랜잭션을 거부함 (예: `cannot-revoke-inactive`, `revocation-conflict`); 지갑이 트랜잭션을 포기하므로 플롯 코인은 다시 지출 가능해짐

`-walletbroadcast=0`인 경우 트랜잭션은 지갑에만 기록되고 제출되지 않으며, 멤풀 검사는 수행되지 않습니다.

**예시**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**참고**:
- ASSIGNED 상태의 플롯만 철회할 수 있음; 다른 상태에서는 호출이 `RPC_TRANSACTION_REJECTED`로 실패하고 트랜잭션은 포기됨
- 철회가 제출되면 되돌릴 수 없음

**구현**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## 수정된 블록체인 RPC

### getdifficulty

**PoCX 수정사항**:
- **계산**: `reference_base_target / current_base_target`
- **참조**: 1 TiB 네트워크 용량 (base_target = 36650387592)
- **해석**: TiB 단위 예상 네트워크 스토리지 용량
  - 예: `1.0` = ~1 TiB
  - 예: `1024.0` = ~1 PiB
- **PoW와의 차이**: 해시 파워가 아닌 용량을 나타냄

**예시**:
```bash
bitcoin-cli getdifficulty
# 반환: 2048.5 (네트워크 ~2 PiB)
```

**구현**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX 추가 필드**:
- `time_since_last_block` (숫자) - 이전 블록 이후 초 (mediantime과 함께 추가됨)
- `poc_time` (숫자) - 시간 왜곡된 포징 시간 (초)
- `base_target` (숫자) - PoCX 난이도 기본 목표
- `generation_signature` (문자열 16진수) - 생성 서명
- `pocx_proof` (객체):
  - `account_id` (문자열) - bech32 주소로 표시한 플롯 계정
  - `seed` (문자열 16진수) - 플롯 시드 (32 바이트)
  - `nonce` (숫자) - 채굴 논스
  - `compression` (숫자) - 사용된 스케일링 레벨
  - `quality` (숫자) - 주장된 품질 값
- `pubkey` (문자열 16진수) - 블록 서명자의 공개키 (33 바이트)
- `signer_address` (문자열, 선택) - 블록 서명자의 주소 (pubkey가 유효한 경우에만 존재)
- `signature` (문자열 16진수) - 블록 서명 (65 바이트)

**PoCX 제거 필드**:
- `nonce`, `bits`, `target` - 제거됨 (PoW 전용; `mediantime`은 유지됨)

**예시**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**구현**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX 수정사항**: getblockheader와 동일, 추가로 전체 트랜잭션 데이터 포함

**예시**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # tx 세부사항 포함 상세
```

**구현**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX 추가 필드**:
- `base_target` (숫자) - 현재 기본 목표
- `generation_signature` (문자열 16진수) - 현재 생성 서명

**PoCX 수정 필드**:
- `difficulty` - PoCX 계산 사용 (용량 기반)

**PoCX 제거 필드**:
- `bits`, `target` - 제거됨 (PoW 전용; `mediantime`은 유지됨)

**예시**:
```bash
bitcoin-cli getblockchaininfo
```

**구현**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX 추가 필드** (체인스테이트별):
- `base_target` (숫자) - PoCX 난이도 기본 목표
- `generation_signature` (문자열 16진수) - PoCX 생성 서명

**PoCX 제거 필드**:
- `bits`, `target` - 제거됨 (PoW 전용)

**구현**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX 추가 필드**:
- `pocx_type` (문자열, 선택) - 트랜잭션이 PoCX OP_RETURN 마커를 포함하면 `assignment` 또는 `revocation`; 그렇지 않으면 없음

**구현**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX 추가 필드**:
- `generation_signature` (문자열 16진수) - 풀 채굴용
- `base_target` (숫자) - 풀 채굴용

**PoCX 제거 필드**:
- `target` - 제거됨 (`base_target`으로 대체)
- `noncerange` - 제거됨 (PoW 전용)
- `bits` - 제거됨 (PoW 전용)

**참고**:
- 블록 구성을 위한 전체 트랜잭션 데이터는 여전히 포함
- 협력 채굴을 위해 풀 서버에서 사용

**예시**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**구현**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX 수정사항**:
- 제출된 블록에 서명이 없으면, 노드가 유효 서명자의 지갑 키로 그 자리에서 서명함 (해당 키를 보유한 지갑이 로드되고 잠금 해제되어 있어야 함)
- 이미 서명된 블록은 그대로 처리됨
- 블록에 서명할 수 없으면 `RPC_INVALID_ADDRESS_OR_KEY`가 던져짐

**구현**: `src/rpc/mining.cpp`

---

## 비활성화 및 제한된 RPC

다음 PoW 전용 RPC는 PoCX 모드에서 비활성화되거나 제한됩니다:

### getnetworkhashps
- **이유**: 해시율이 용량 증명에 적용되지 않음
- **대안**: 네트워크 용량 추정은 `getdifficulty` 사용

### getmininginfo
- **이유**: PoW 전용 정보 반환
- **대안**: PoCX 전용 `get_mining_info` 사용

### generate, generatetoaddress, generatetodescriptor, generateblock
- **상태**: 숨겨진 명령으로 사용 가능 (`generatetoaddress`, `generatetodescriptor`, `generateblock`은 테스트용으로 regtest에서 작동; `generate`는 Bitcoin Core에서와 같이 항상 `RPC_METHOD_NOT_FOUND`를 반환하는 스텁)
- **참고**: regtest에서 이 명령들은 내장 regtest 계정이 서명한 결정론적 합성 증명으로 블록을 포징하며, 플롯 파일도 지갑도 관여하지 않음. mocktime이 설정되어 있으면 (`-mocktime` / `setmocktime`) 시계가 포징 시간으로 앞당겨지고, 그렇지 않으면 데드라인이 경과할 때까지 호출이 "block not yet forgeable"로 실패함. [Regtest 재구축](../../rebuilding-regtest.md) 참조
- **프로덕션**: 외부 플로터 + 채굴 소프트웨어 + `submit_nonce` 사용

**구현**: `src/rpc/mining.cpp`

---

## 통합 예제

### 외부 채굴자 통합

**기본 채굴 루프**:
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

# 채굴 루프
while True:
    # 1. 채굴 매개변수 가져오기
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. 플롯 파일 스캔 (외부 구현)
    best_nonce = scan_plots(gen_sig, height)

    # 3. 최적의 솔루션 제출 (거부 시 rpc_call이 RuntimeError를 발생시킴)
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

    # 4. 다음 블록 대기
    time.sleep(10)  # 폴링 간격
```

---

### 풀 통합 패턴

**풀 서버 워크플로우**:
1. 채굴자가 풀 주소에 포징 할당 생성
2. 풀이 포징 주소 키가 있는 지갑 실행
3. 풀이 `get_mining_info` 호출하고 채굴자에게 배포
4. 채굴자가 풀을 통해 솔루션 제출 (체인에 직접 아님)
5. 풀이 검증하고 풀의 키로 `submit_nonce` 호출
6. 풀이 풀 정책에 따라 보상 분배

**할당 관리**:
```bash
# 채굴자가 할당 생성 (채굴자 지갑에서)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# 활성화 대기 (메인넷 30 블록)

# 풀이 할당 상태 확인
bitcoin-cli get_assignment "pocx1qminer_plot..."

# 풀이 이제 이 플롯에 대해 논스 제출 가능
# (풀 지갑이 pocx1qpool... 개인키를 가지고 있어야 함)
```

---

### 블록 탐색기 조회

**PoCX 블록 데이터 조회**:
```bash
# 최신 블록 가져오기
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# PoCX 증명이 포함된 블록 세부사항 가져오기
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# PoCX 전용 필드 추출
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

**할당 트랜잭션 감지**:
```bash
# OP_RETURN 트랜잭션 스캔
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# 할당 마커 확인 (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## 오류 처리

### 일반적인 오류 패턴

**높이 불일치** (`RPC_INVALID_PARAMETER`, 코드 -8 발생):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**해결책**: 채굴 정보 다시 가져오기, 체인이 앞으로 이동함

**생성 서명 불일치** (`RPC_VERIFY_REJECTED`, 코드 -26 발생):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**해결책**: 채굴 정보 다시 가져오기, 새 블록 도착

**개인키 없음**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**해결책**: 플롯 또는 포징 주소의 키 가져오기

**할당 활성화 대기 중**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**해결책**: 활성화 지연 경과 대기

---

## 코드 참조

- **채굴 RPC**: `src/pocx/rpc/mining.cpp`
- **할당 RPC**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **블록체인 RPC**: `src/rpc/blockchain.cpp`
- **증명 검증**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **할당 상태**: `src/pocx/assignments/assignment_state.cpp`
- **트랜잭션 생성**: `src/pocx/assignments/transactions.cpp`

---

## 상호 참조

관련 장:
- [3장: 합의 및 채굴](3-consensus-and-mining.md) - 채굴 과정 세부사항
- [4장: 포징 할당](4-forging-assignments.md) - 할당 시스템 아키텍처
- [6장: 네트워크 매개변수](6-network-parameters.md) - 할당 지연 값
- [8장: 지갑 가이드](8-wallet-guide.md) - 할당 관리용 GUI

---

[← 이전: 네트워크 매개변수](6-network-parameters.md) | [📘 목차](index.md) | [다음: 지갑 가이드 →](8-wallet-guide.md)
