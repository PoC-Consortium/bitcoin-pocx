[← 이전: RPC 참조](7-rpc-reference.md) | [📘 목차](index.md)

---

# 8장: 지갑 및 GUI 사용자 가이드

Bitcoin-PoCX Qt 지갑과 포징 할당 관리를 위한 완전한 가이드입니다.

---

## 목차

1. [개요](#개요)
2. [통화 단위](#통화-단위)
3. [포징 할당 대화상자](#포징-할당-대화상자)
4. [트랜잭션 내역](#트랜잭션-내역)
5. [주소 요구사항](#주소-요구사항)
6. [채굴 통합](#채굴-통합)
7. [문제 해결](#문제-해결)
8. [보안 모범 사례](#보안-모범-사례)

---

## 개요

### Bitcoin-PoCX 지갑 기능

Bitcoin-PoCX Qt 지갑(`bitcoin-qt`)은 다음을 제공합니다:
- 표준 Bitcoin Core 지갑 기능 (송금, 수신, 트랜잭션 관리)
- **포징 할당 관리자**: 플롯 할당 생성/철회를 위한 GUI
- **채굴 기능**: `ENABLE_POCX=ON`으로 컴파일하면 채굴 RPC와 포징 할당을 항상 사용할 수 있음
- **트랜잭션 내역**: 할당 및 철회 트랜잭션 표시

### 지갑 시작하기

**노드만** (채굴 없음):
```bash
./build/bin/bitcoin-qt
```

**RPC 포함** (외부 채굴자용):
```bash
./build/bin/bitcoin-qt -server
```

**명령줄 대안**:
```bash
./build/bin/bitcoind
```

### 채굴 요구사항

**채굴 작업용**:
- P2WPKH 주소와 개인키가 있는 지갑
- 플롯 생성을 위한 외부 플로터 (`pocx_plotter`)
- 채굴을 위한 외부 채굴자 (`pocx_miner`)

**풀 채굴용**:
- 풀 주소에 포징 할당 생성
- 채굴 머신에는 지갑이 필요 없음; 풀의 노드가 자신의 지갑에 포징 키를 보유

---

## 통화 단위

### 단위 표시

Bitcoin-PoCX는 통화 단위 **BTCX**를 사용합니다 (BTC 아님):

| 단위 | 사토시 | 1 BTCX의 표시 |
|------|--------|------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI 설정**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## 포징 할당 대화상자

### 대화상자 접근

- **도구 모음 탭**: 메인 도구 모음의 "Forging Assignment" (`ENABLE_POCX=ON`으로 컴파일한 경우 표시). 먼저 지갑이 로드되어 있어야 합니다: 처음 시작할 때 "Create a new wallet"을 클릭한 다음, Receive에서 주소 유형 "Bech32 (SegWit)"로 플롯 주소를 생성하세요.
- **창 크기**: 600×450 픽셀

### 대화상자 모드

#### 모드 1: 할당 생성

**목적**: 플롯 소유권을 유지하면서 풀이나 다른 주소에 포징 권한을 위임합니다.

**사용 사례**:
- 풀 채굴 (풀 주소에 할당)
- 콜드 스토리지 (채굴 키가 플롯 소유권과 분리)
- 공유 인프라 (핫 지갑에 위임)

**요구사항**:
- 플롯 주소 (P2WPKH bech32, 개인키 소유 필수)
- 포징 주소 (P2WPKH bech32, 플롯 주소와 다름)
- 지갑 잠금 해제 (암호화된 경우). 대화상자는 암호를 묻지 않으므로, 먼저 Window → Console에서 `walletpassphrase "your_passphrase" 300`으로 잠금을 해제해야 함
- 플롯 주소에 확인된 UTXO 있음

**단계**:
1. "Create Assignment"(할당 생성) 모드 선택
2. 드롭다운에서 플롯 주소 선택 또는 수동 입력
3. 포징 주소 입력 (풀 또는 위임자)
4. "Send Assignment"(할당 전송) 클릭 (모드를 선택하기 전까지는 "Send Transaction"으로 표시됨; 입력이 유효하면 활성화)
5. 트랜잭션 즉시 브로드캐스트
6. `nForgingAssignmentDelay` 블록 후 할당 활성화:
   - 메인넷/테스트넷: 30 블록 (~1시간)
   - Regtest: 4 블록 (120초 간격에서 ~8분)

**트랜잭션 수수료**: GUI에서는 `minRelayFee`의 10배로 고정; `create_assignment` / `revoke_assignment` RPC는 선택적 `fee_rate`를 받음

**트랜잭션 구조**:
- 입력: 플롯 주소의 UTXO (소유권 증명)
- OP_RETURN 출력 (46바이트 스크립트, 44바이트 데이터 페이로드): `POCX` 마커 + plot_address + forging_address
- 잔돈 출력: 지갑에 반환

#### 모드 2: 할당 철회

**목적**: 포징 할당을 철회하고 플롯 소유자에게 권한을 반환합니다.

**요구사항**:
- 플롯 주소 (개인키 소유 필수)
- 플롯이 ASSIGNED 상태임 (ASSIGNING 상태의 플롯은 활성화될 때까지 철회할 수 없음; 그렇지 않으면: "Cannot revoke assignment: plot is in ... state")
- 지갑 잠금 해제 (암호화된 경우); 모드 1에서 설명한 대로 잠금 해제
- 플롯 주소에 확인된 UTXO 있음

**단계**:
1. "Revoke Assignment"(할당 철회) 모드 선택
2. 플롯 주소 선택
3. "Send Revocation"(철회 전송) 클릭
4. 트랜잭션 즉시 브로드캐스트
5. `nForgingRevocationDelay` 블록 후 철회 유효:
   - 메인넷/테스트넷: 720 블록 (~24시간)
   - Regtest: 8 블록 (120초 간격에서 ~16분)

**효과**:
- 지연 기간 동안 포징 주소가 여전히 포징 가능
- 철회 완료 후 플롯 소유자가 권한 회복
- 이후 새 할당 생성 가능

**트랜잭션 구조**:
- 입력: 플롯 주소의 UTXO (소유권 증명)
- OP_RETURN 출력 (26바이트 스크립트, 24바이트 데이터 페이로드): `XCOP` 마커 + plot_address
- 잔돈 출력: 지갑에 반환

#### 모드 3: 할당 상태 확인

**목적**: 플롯 주소에 대한 현재 할당 상태를 조회합니다.

**요구사항**: 로드된 지갑 (읽기 전용, 개인키나 잠금 해제 필요 없음). 지갑이 없으면 `bitcoin-cli get_assignment`를 사용하세요.

**단계**:
1. "Check Assignment Status"(할당 상태 확인) 모드 선택
2. 플롯 주소 입력
3. "Check Status"(상태 확인) 클릭
4. 상태 박스에 세부사항과 함께 현재 상태 표시

**상태 표시** (색상 코드):

**회색 - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**주황색 - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**녹색 - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**적주황색 - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**빨간색 - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## 트랜잭션 내역

### 할당 트랜잭션 표시

- **유형**: "Assignment"
- **아이콘**: 채굴 아이콘 (채굴된 블록과 동일)
- **주소 열**: 플롯 주소 (포징 권한이 할당되는 주소)
- **금액 열**: 트랜잭션 수수료 (음수, 발신 트랜잭션)
- **상태 열**: 확인 수 (0-6+)

**세부사항** (클릭 시):
- 트랜잭션 ID
- 할당 플롯 주소
- 할당 포징 주소 (OP_RETURN에서 파싱)
- 할당 활성화 높이 (확인될 때까지 "Pending confirmation")
- 트랜잭션 수수료
- 타임스탬프

### 철회 트랜잭션 표시

- **유형**: "Revocation"
- **아이콘**: 채굴 아이콘
- **주소 열**: 플롯 주소
- **금액 열**: 트랜잭션 수수료 (음수)
- **상태 열**: 확인 수

**세부사항** (클릭 시):
- 트랜잭션 ID
- 철회 플롯 주소
- 철회 유효 높이
- 트랜잭션 수수료
- 타임스탬프

### 트랜잭션 필터링

**사용 가능한 필터**:
- "All"(전체) (기본, 할당/철회 포함)
- 날짜 범위
- 최소 금액
- 주소로 검색
- 트랜잭션 ID로 검색
- 라벨로 검색 (주소에 라벨이 있는 경우)

**참고**: 할당/철회 트랜잭션은 현재 "All" 필터에 표시됩니다. 전용 유형 필터는 아직 구현되지 않았습니다.

### 트랜잭션 정렬

**정렬 순서** (UI 정렬 키 기준):
- 보냄 (SendToAddress, SendToOther)
- 받음 (RecvWithAddress, RecvFromOther)
- 할당 (PoCXAssignment)
- 철회 (PoCXRevocation)
- 기타 / 생성됨

---

## 주소 요구사항

### P2WPKH (SegWit v0) 전용

**포징 작업에 필요**:
- Bech32 인코딩 주소 (메인넷 "pocx1q", 테스트넷 "tpocx1q", regtest "rpocx1q"로 시작)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) 형식
- 20바이트 키 해시

**지원되지 않음**:
- P2PKH (레거시, 메인넷에서 "b"로 시작)
- P2SH (래핑된 SegWit, 메인넷에서 "d"로 시작)
- P2TR (Taproot, "pocx1p"로 시작)

**근거**: PoCX 블록 서명은 증명 검증을 위해 특정 witness v0 형식을 요구합니다.

### 주소 드롭다운 필터링

**플롯 주소 콤보박스**:
- 지갑의 수신 주소로 자동 채워짐
- P2WPKH가 아닌 주소 필터링
- 형식 표시: 라벨이 있으면 "Label (address)", 없으면 주소만
- 첫 번째 항목: 수동 입력을 위한 "-- Enter custom address --"

**수동 입력**:
- 입력 시 형식 검증
- 유효한 bech32 P2WPKH여야 함
- 잘못된 형식이면 버튼 비활성화

### 검증 오류 메시지

**대화상자 오류**:
- "Plot address must be segwit v0 (bech32)"
- 포징 주소가 유효하지 않으면 별도 메시지 없이 Send 버튼이 비활성화됨
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (지갑이 잠겨 있음; RPC는 그 대신 "Error: Please enter the wallet passphrase with walletpassphrase first."를 보고함)

---

## 채굴 통합

### 설정 요구사항

**노드 구성**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**지갑 요구사항**:
- 플롯 소유권용 P2WPKH 주소
- 플롯 주소의 개인키 (또는 할당이 활성인 동안에는 포징 주소의 개인키)
- 트랜잭션 생성을 위한 확인된 UTXO

**외부 도구**:
- `pocx_plotter`: 플롯 파일 생성
- `pocx_miner`: 플롯 스캔 및 논스 제출

### 워크플로우

#### 솔로 채굴

1. **플롯 파일 생성**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 워프 = 1 GiB. 선택적 `-x <scaling_level>`은 플롯의 스케일링 레벨을 설정합니다 (기본값: 1).

2. **RPC를 활성화하여 노드 시작**:
   ```bash
   bitcoin-qt -server
   ```

3. `miner_config.yaml`에서 **채굴 소프트웨어 구성**:
   - `chains:` 아래에 노드 RPC 엔드포인트(`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), 쿠키 인증(`rpc_auth`에 `type: cookie`와, 노드 데이터 디렉토리의 `.cookie` 파일을 가리키는 `cookie_path`) 및 `submission_mode: wallet` 설정
   - `plot_dirs:` 아래에 플롯 파일 디렉토리 나열

4. **채굴 시작**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **모니터링**:
   - 채굴자가 매 블록마다 `get_mining_info` 호출
   - 최적의 데드라인을 위해 플롯 스캔
   - 솔루션 발견 시 `submit_nonce` 호출
   - 노드가 자동으로 블록 검증 및 포징

#### 풀 채굴

1. **플롯 파일 생성** (솔로 채굴과 동일)

2. **포징 할당 생성**:
   - 포징 할당 대화상자 열기
   - 플롯 주소 선택
   - 풀의 포징 주소 입력
   - "Send Assignment" 클릭
   - 활성화 지연 대기 (메인넷/테스트넷 30 블록)

3. **채굴 소프트웨어 구성**:
   - **풀** 엔드포인트 지정 (로컬 노드 아님)
   - 풀이 체인에 `submit_nonce` 처리

4. **풀 운영**:
   - 풀 지갑이 포징 주소 개인키 보유
   - 풀이 채굴자 제출 검증
   - 풀이 블록체인에 `submit_nonce` 호출
   - 풀이 풀 정책에 따라 보상 분배

### 코인베이스 보상

**할당 없음**:
- 코인베이스가 플롯 소유자 주소에 직접 지급
- 플롯 주소에서 잔액 확인

**할당 있음**:
- 코인베이스가 포징 주소에 지급
- 풀이 보상 수신
- 채굴자가 풀에서 지분 수령

이것이 노드의 기본 동작입니다. 풀은 `submit_nonce`의 `coinbase_outputs` 매개변수를 통해 참여자에게 직접 지급할 수 있으며, 코인베이스 지급 대상은 합의로 강제되지 않습니다.

**보상 일정**:
- 초기: 블록당 10 BTCX
- 반감: 1050000 블록마다 (~4년)
- 일정: 10 → 5 → 2.5 → 1.25 → ...

---

## 문제 해결

### 일반적인 문제

#### "Cannot create transactions with watch-only wallet"

- **원인**: 로드된 지갑이 개인키가 비활성화된 상태로 생성됨
- **해결책**: 개인키가 활성화된 지갑을 열거나 생성하고 (File → Create Wallet…, "Disable Private Keys"는 선택하지 않은 채로 둠), `importdescriptors` RPC로 그 지갑에 플롯 키를 가져온 다음 (예: `wpkh(<WIF>)` 디스크립터), 그 지갑을 선택

#### "Cannot create assignment: plot is in ... state"

- **원인**: 플롯이 UNASSIGNED 또는 REVOKED 상태가 아님
- **해결책**:

1. 기존 할당 철회
2. 철회 지연 대기 (메인넷/테스트넷 720 블록, regtest 8 블록)
3. 새 할당 생성

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **원인**: 주소가 P2WPKH bech32가 아님
- **해결책**:
  - "pocx1q" (메인넷) 또는 "tpocx1q" (테스트넷)로 시작하는 주소 사용
  - 필요시 새 주소 생성: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **원인**: 네트워크 멤풀 혼잡 또는 릴레이에 수수료가 너무 낮음
- **해결책**:
  - 더 높은 `fee_rate`로 `create_assignment` / `revoke_assignment` RPC 사용 (대화상자의 수수료는 고정)
  - 멤풀 정리 대기

#### "ASSIGNING - Assignment pending activation"

- **원인**: 활성화 지연이 아직 경과하지 않음
- **해결책**:
  - 상태 확인: 활성화까지 남은 블록
  - 지연 기간 완료 대기

#### "No coins available at the plot address"

- **원인**: 플롯 주소에 확인된 UTXO 없음
- **해결책**:

1. 플롯 주소에 자금 전송
2. 1 확인 대기
3. 할당 생성 재시도

### 디버그 단계

1. **지갑 상태 확인**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **주소 소유권 확인**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # 확인: "ismine": true, "solvable": true
   ```

3. **할당 상태 확인**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **최근 트랜잭션 보기**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **노드 동기화 확인**:
   ```bash
   bitcoin-cli getblockchaininfo
   # 확인: blocks == headers (완전 동기화됨)
   ```

---

## 보안 모범 사례

### 플롯 주소 보안

**키 관리**:
- 플롯 주소 개인키를 안전하게 저장
- 할당 트랜잭션이 서명을 통해 소유권 증명
- 플롯 소유자만 할당 생성/철회 가능

**백업**:
- 지갑 정기 백업 (`backupwallet`)
- wallet.dat를 안전한 장소에 저장

### 포징 주소 위임

**보안 모델**:
- 포징 주소가 블록 보상 수신
- 포징 주소가 블록 서명 가능 (채굴)
- 포징 주소는 할당 수정이나 철회 **불가**
- 플롯 소유자가 완전한 제어권 유지

**사용 사례**:
- **핫 지갑 위임**: 플롯 키는 콜드 스토리지, 포징 키는 채굴용 핫 지갑
- **풀 채굴**: 풀에 위임, 플롯 소유권 유지
- **공유 인프라**: 여러 채굴자, 하나의 포징 주소

### 네트워크 시간 동기화

**중요성**:
- PoCX 합의가 정확한 시간 필요
- 시계 오차 >10초에서 경고 트리거
- 시계 오차 >15초에서 채굴 불가

**해결책**:
- 시스템 시계를 NTP와 동기화 유지
- 모니터링: `bitcoin-cli getnetworkinfo`에서 시간 오프셋 경고
- 신뢰할 수 있는 NTP 서버 사용

### 할당 지연

**활성화 지연** (메인넷/테스트넷 30 블록):
- 체인 포크 중 빠른 재할당 방지
- 네트워크가 합의에 도달하도록 허용
- 우회 불가

**철회 지연** (메인넷/테스트넷 720 블록):
- 채굴 풀에 안정성 제공
- 할당 "그리핑" 공격 방지
- 지연 중 포징 주소가 활성 상태 유지

### 지갑 암호화

**암호화 활성화**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**트랜잭션용 잠금 해제**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**모범 사례**:
- 강력한 암호 사용 (20자 이상)
- 암호를 평문으로 저장하지 않음
- 할당 생성 후 지갑 잠금. 단, 이 노드가 솔로 채굴을 하는 경우는 예외: 블록 서명에는 지갑 잠금 해제가 필요함. 솔로 채굴 노드는 잠금 해제 상태를 유지해야 하며 (채굴 세션 전체를 포괄하는 타임아웃으로 `walletpassphrase "your_passphrase" <seconds>`), 그렇지 않으면 `submit_nonce`가 "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"로 실패함

---

## 코드 참조

- **포징 할당 대화상자**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **트랜잭션 표시**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **트랜잭션 파싱**: `src/qt/transactionrecord.cpp`
- **지갑 통합**: `src/pocx/assignments/transactions.cpp`
- **할당 RPC**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI 메인**: `src/qt/bitcoingui.cpp`

---

## 상호 참조

관련 장:
- [3장: 합의 및 채굴](3-consensus-and-mining.md) - 채굴 과정
- [4장: 포징 할당](4-forging-assignments.md) - 할당 아키텍처
- [6장: 네트워크 매개변수](6-network-parameters.md) - 할당 지연 값
- [7장: RPC 참조](7-rpc-reference.md) - RPC 명령어 세부사항

---

[← 이전: RPC 참조](7-rpc-reference.md) | [📘 목차](index.md)
