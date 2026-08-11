# 참조: Linux SCHED_DEADLINE (EDF + CBS)

`스프린트-우선순위-리눅스-스케줄러.md` 초안에서 "마감 있는 일" 파트를 쓸 때 참고할 1차 자료 정리. 이 파일은 발행 대상이 아님(참조 노트).

## 1차 소스

- [Deadline Task Scheduling — The Linux Kernel documentation](https://docs.kernel.org/scheduler/sched-deadline.html) — 커널 공식 문서. 파라미터 정의, GEDF+CBS 알고리즘, admission control 대역폭 계산식이 여기 다 있음.
- [sched-deadline.rst (torvalds/linux, GitHub 미러)](https://github.com/torvalds/linux/blob/master/Documentation/scheduler/sched-deadline.rst) — 위 문서의 원본 소스 파일.
- [man7.org — sched(7)](https://man7.org/linux/man-pages/man7/sched.7.html) — 스케줄링 정책 전체 계층(SCHED_DEADLINE > SCHED_FIFO/RR > SCHED_OTHER) 및 우선순위 규칙.
- [sched_setattr(2)](https://man7.org/linux/man-pages/man2/sched_setattr.2.html) — runtime/period/deadline 파라미터를 실제로 등록하는 시스템 콜 시그니처.
- [Automotive Linux Wiki — sched_deadline](https://wiki.automotivelinux.org/sched_deadline) — 실제 프로덕션 사용 사례(차량용 리눅스의 결정론적 태스크 타이밍).

## 핵심 사실 (본문 인용용)

- 우선순위 계층: `SCHED_DEADLINE(최상위) > SCHED_FIFO/SCHED_RR(1~99) > SCHED_OTHER(CFS)/SCHED_BATCH/SCHED_IDLE(정적 우선순위 0)`.
  man7 sched(7) 원문: "if any SCHED_DEADLINE thread is runnable, it will preempt any thread scheduled under one of the other policies."
- 세 파라미터: **runtime**(period당 보장 실행 시간) / **period**(반복 주기) / **deadline**(period 시작부터 runtime을 다 써야 하는 시한).
- 알고리즘 = GEDF(Global Earliest Deadline First) + CBS(Constant Bandwidth Server).
  - EDF: 실행 가능한 마감-작업 중 절대 마감이 가장 가까운 것 우선.
  - CBS: runtime 예산을 다 쓰면 마감 전이라도 강제로 멈추고 다음 period까지 대기 (다른 마감-작업 보호용 격리 장치).
- **Admission control**: `sched_setattr()` 호출 시점에 커널이 모든 마감-작업의 `runtime/period` 합이 대역폭 한도(루트 도메인당 기본 최대 95%, 나머지 5%는 비-마감 작업 몫으로 예약)를 넘는지 계산 → 넘으면 등록 자체를 거부(EBUSY). **한 번 통과하면 그 이후엔 재계산 없이 파라미터대로 그냥 돈다.**
- 실사용처: 자동차(ADAS/인포테인먼트), 오디오/멀티미디어 파이프라인, 로보틱스 제어 루프 — "결과 자체가 시간 안에 안 나오면 무의미해지는" 워크로드. 일반 서버/웹 앱은 대부분 CFS로 충분해서 잘 안 씀(capacity 계산 부담 때문).

## 스프린트 매핑 메모 (초안 작성용, 검증 필요)

| SCHED_DEADLINE 개념 | 스프린트 매핑 (가설) |
|---|---|
| EDF (마감 가장 가까운 것 우선) | 마감 있는 일들끼리는 마감일 기준으로만 순서 결정 |
| Admission control (사전 대역폭 계산, 안 되면 거부) | 스프린트 커밋 시점에 "이 마감들을 다 지킬 여력이 되는지" 계산 → 안 되면 애초에 안 받음 |
| CBS (예산 초과 시 강제 정지) | 마감 있는 일도 예상 소요 시간을 넘기면 일단 멈추고 재검토 — 마감 압박에 무한정 잠식되지 않게 |
| DEADLINE > CFS 우선순위 계층 | 마감 있는 일은 마감 없는 일(형평성/vruntime 기준 일들)보다 항상 우선 |

## 검증 필요 항목

- 대역폭 한도 "95%/5%"가 커널 기본값인지, 배포판·설정에 따라 달라지는지 재확인 필요 (`/proc/sys/kernel/sched_rt_runtime_us` 계열 sysctl과의 관계 포함).
- 본문에 인용할 때는 "CFS만 있는 게 아니라 리눅스는 애초에 마감 있는 작업을 별도 클래스로 분리해뒀다"는 팩트 하나만 정확히 박아주면 충분 — 알고리즘 세부(GEDF 수식 등)까지 본문에 넣을 필요는 없어 보임.
