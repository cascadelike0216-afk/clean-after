# clean-after · 뒷정리

**작업 한 덩어리가 끝났을 때, compact 전에 버릴 맥락부터.**

AI와 한참 작업하고 나면 대화창과 관련 파일에는 지금 지켜야 할 결정, 이미 반박된 가설, 전제가 바뀐 옛 계산, 몇 번씩 반복된 설명이 한데 뒤섞입니다.
이 상태로 compact를 실행하거나 다음 작업을 이어가면, 폐기된 추측이 되살아나고 정작 중요한 제약과 근거는 묻히기 쉽습니다.

`clean-after(뒷정리)`는 **작업 한 덩어리를 마친 직후**, 대화와 직접 연결된 파일을 대조해 다음 작업에 꼭 필요한 맥락만 추려 내는 Agent Skill입니다.
무엇을 남길지뿐 아니라 **무엇을 왜 덜어냈고 원문은 어디서 다시 찾을 수 있는지**까지 함께 기록합니다.

## 무엇을 받나요?

| 산출물 | 내용 |
|---|---|
| **이어가기 블록** | 현재 목표·제약·근거·다음 행동을 `[확정]`·`[가설]`·`[무효]`로 구분한 복사용 문구 |
| **제외 장부** | 제외한 내용, 판정 이유, 대체·회수 위치, 원문을 다시 찾을 단서 |

- **반박과 전제 변경을 구분합니다.** 실험으로 틀렸음이 확인된 주장과, 예산·목표가 바뀌어 지금 쓰지 않는 계산을 혼동하지 않습니다.
- **유용한 실패는 남깁니다.** 재시도를 막는 실패 원인과 재현 조건은 성능이 낮다는 이유로 버리지 않습니다.
- **미확인 추측을 사실로 올리지 않습니다.** 읽지 못한 파일이나 검증되지 않은 AI 보고서의 반복은 `[가설]`·`미확인`으로 남깁니다.

## 뒷정리(`clean-after`) · 대청소(`clean-day`) 비교

두 스킬은 청소 시점과 범위가 다르며, 각각 독립적으로 설치해 사용할 수 있습니다.

| 구분 | 뒷정리 (`clean-after`) | 대청소 (`clean-day`) |
|---|---|---|
| **언제 쓰나요?** | 작업 한 덩어리를 마친 뒤, compact·새 채팅 전 | 날 잡고 폴더·저장소에 쌓인 AI 자료를 비울 때 |
| **대상 범위** | 현재 대화와 직접 연결된 소수 파일 | 지정한 폴더·저장소 전체의 초안·보고서·메모 |
| **핵심 산출물** | `[확정]`/`[가설]`/`[무효]` 이어가기 블록 + 제외 장부 | 읽기 전용 진단표 + 회수 통합본 + `_cleanup-bags/` 이동·복구 기록 |
| **파일·대화 변경** | 없음 (읽고 선별만 수행, 적용은 사용자가 직접 실행) | 읽기 전용 진단 후 승인된 파일만 분리수거 봉투로 이동 (영구 삭제 금지) |
| **대표 호출** | "뒷정리해 줘", "compact 전에 버릴 것부터", "clean after" | "자료 대청소하자", "날 잡고 정리해 줘", "clean day" |
| **저장소** | 현재 저장소 (`cascadelike0216-afk/clean-after`) | [clean-day · 대청소](https://github.com/cascadelike0216-afk/clean-day) |

## 설치

```sh
npx skills add cascadelike0216-afk/clean-after
```

`gh skill`을 지원하는 GitHub CLI에서는 다음 명령을 사용할 수 있습니다.

```sh
gh skill install cascadelike0216-afk/clean-after clean-after
```

수동 설치는 [`skills/clean-after/`](skills/clean-after/) 폴더를 사용하는 에이전트의 스킬 디렉터리로 복사합니다.
예를 들어 프로젝트의 `.claude/skills/clean-after/`에 둘 수 있습니다.
기존 동명 스킬이 있다면 덮어쓰기 전에 내용을 확인하십시오.
에이전트별 스킬 발견 경로와 호출 방식은 해당 도구의 문서를 따릅니다.

## 사용 (한·영 호출 예시)

### 한국어 호출 예시

```text
작업 한 덩어리 끝났으니 뒷정리해 줘.
compact 전에 이 대화와 관련 파일을 대조해서 이미 폐기된 추측과 중복 설명부터 덜어내고,
지금 필요한 이어가기 블록과 제외 장부를 만들어 줘.
```

```text
맥락 뒷정리하자. 최신 기획서와 대화의 결정을 대조해서
지금 쓸 맥락만 이어가기 블록으로 추리고, 뺀 항목은 이유와 원문 위치까지 남겨 줘.
```

### English examples

```text
Let's clean after this task. Cross-check this conversation with the linked files,
prune conversation before compact by dropping superseded guesses and repetition,
and give me a continuation block plus an exclusion ledger.
```

```text
Clean up context from this session: separate confirmed decisions, open hypotheses,
and invalidated assumptions so I can paste a clean continuation block into a new chat.
```

### 언제 쓰고, 언제 쓰지 않나요?

다음과 같은 상황에 적합합니다.

- 새 결과로 과거 가설이 반박됐거나 작업 조건이 바뀌었습니다.
- 대화의 최신 결정과 여러 파일의 내용·버전이 어긋납니다.
- 작업 한 덩어리를 끝내고 compact나 새 세션으로 넘어가기 전에 불필요한 맥락부터 골라내고 싶습니다.

단순한 세션 종료 인계, 문서 한 편 요약, 신규 문서 작성, 코드 리팩터링은 이 스킬의 자동 발동 대상이 아닙니다.
폴더 전체에 쌓인 자료를 날 잡고 정리하려면 별도 스킬인 **[clean-day · 대청소](https://github.com/cascadelike0216-afk/clean-day)**를 사용합니다.

## 적용 방법과 범위

- 이어가기 블록은 **사용자가 직접** 새 채팅에 붙여 넣거나, 사용 중인 호스트가 compact를 지원하면 집중 지시문으로 활용합니다.
- 제외 장부는 나중에 원문을 확인할 수 있도록 별도로 보관합니다.
- `clean-after`는 **기존 대화나 파일을 직접 삭제하지 않습니다.** 호스트의 compact 기능을 실행하거나 실제 토큰을 회수하는 도구도 아닙니다.
- 파일 이동이 필요하면 후보와 근거만 기록하고 `clean-day`의 진단·승인·복구 절차로 넘깁니다.
- 대화와 허용된 자료를 읽을 수 있는 에이전트에서 사용하며, 파일 도구가 없으면 제공된 내용만 다룹니다.

## 구성과 검수

- [`SKILL.md`](skills/clean-after/SKILL.md): 실행 절차와 판단 기준
- [출력 템플릿](skills/clean-after/references/output-template.md): `[확정]`·`[가설]`·`[무효]` 이어가기 블록과 제외 장부
- [트리거 평가 사례](evals/trigger-evals.json): 이 스킬을 사용할 요청과 사용하지 않을 요청
- [판단 평가 시나리오](evals/semantic-scenarios.md): 반박·전제 변경·미검토·고유 정보 보존 점검

평가 사례는 에이전트의 판단을 점검하기 위한 자료입니다. 실제 호스트의 자동 발동 정확도를 보장하지 않습니다.
실제 자료의 정리 개수와 토큰 절감률은 아직 측정하지 않았습니다.

<!-- TBD: 실제 사용 후 검토 범위와 실측 결과 기록 -->

## 라이선스

[MIT](LICENSE). [Agent Skills 규격](https://agentskills.io/specification)을 따르는 독립 스킬입니다.
