# [최종보고서] foss-8 (초안)

> **작성 기준일**: 2026-12-09 (`v1.0.0` 릴리스 반영 — `[TODO]` 항목은 보강 주 재현 테스트 및 최종 통계 집계 후 반영)
> **제출 마감**: 2026-12-17(목) 18:00 LMS 과제 탭 · 파일명 `[최종보고서] foss-8.pdf` (표지·목차 포함 10~20쪽)

---

## 표지

- **팀명**: foss-8
- **프로젝트 이름**: `foss-8` — 오픈소스소프트웨어 팀 프로젝트 안내·문서·점검 CLI 도구
- **팀원·GitHub 아이디**:
  - 박상재 (팀장, `@sangjaepark0000`)
  - 양하윤 (개발 리드, `@sheep-ship-it`)
  - 백지훈 (문서 담당, `@jihun31`)
  - *(리뷰·품질 담당: 승인된 3인 팀 구성에 따라 공동 책임)*
- **저장소 주소**: https://github.com/sangjaepark0000/foss-8
- **릴리스 주소**: https://github.com/sangjaepark0000/foss-8/releases/tag/v1.0.0 (`v1.0.0`, 2026-12-04 발행)
- **작성일**: `[TODO: 최종 제출일 기입, 예: 2026-12-17]`

---

## 목차

1. 프로젝트 개요
2. 최종 기능
3. 프로그램 구조
4. 협업 기록
5. 개인별 기여
6. 타 팀 기여
7. 문제와 해결
8. 회고와 향후 계획
부록 (회의록 10회 링크 · 부록 A 점검표 최종본 · 팀 약속)

---

## 1. 프로젝트 개요

### 1.1 문제 정의
국립부경대학교 오픈소스소프트웨어(2026-2) 팀 프로젝트 안내서는 48쪽 분량의 PDF로 제공되며, 주차별 할 일·제출 마감·보고서/회의록 서식·평가 기준·협업 규칙이 여러 장과 부록에 흩어져 있다. 매주 회의록을 작성하고 팀원별 GitHub 활동(커밋·PR·리뷰·이슈)을 집계하며 필수 공개 파일과 릴리스 기준을 점검하는 과정에서 반복적인 수작업과 누락 위험이 발생한다.

### 1.2 목표
1. 48쪽 팀 프로젝트 안내서의 핵심 정보(15주 로드맵, 서식, 평가 기준)를 터미널에서 즉시 조회할 수 있는 **Python 표준 라이브러리 기반 CLI 도구**를 구현한다.
2. 회의록·보고서 초안 생성, GitHub 활동 자동 집계, 제출용 PDF 변환, 필수 파일 및 `v1.0.0` 태그 점검까지 **실제 우리 팀과 다른 팀이 바로 설치(`pipx`)해 쓸 수 있는 수준**으로 완성한다.
3. GitHub 이슈·브랜치·PR·코드 리뷰·충돌 해결·타 팀 기여 등 오픈소스 협업 절차를 전 과정에 걸쳐 실제로 준수한다.

### 1.3 결과 요약
- **핵심 기능 3개(승인된 3인 팀 기준) 구현 완료** 및 `pipx` 기반 전역 `oss` 명령 설치 지원
- **외부 Python 의존성 0개** (Python 3.12+ 표준 라이브러리만 사용, Python 3.12/3.14 검증)
- **자동화 테스트 50건 통과** (`python -m unittest discover -s tests`) 및 안내서 원문 무결성 검사 통과 (`48/48 pages`, `306 local links`)
- **타 팀 상호 기여 완료**: 1팀(`MinseoKim01/OSS_TEAM_1`) 이슈 #35 해결 PR #68 병합(11/18) + 7팀(`@Bwaaab`) 영문 README 번역 PR #68 리뷰·병합(11/22)
- **저장소**: https://github.com/sangjaepark0000/foss-8
- **릴리스**: https://github.com/sangjaepark0000/foss-8/releases/tag/v1.0.0 (`v1.0.0` 태그 및 GitHub Release 발행 완료)

---

## 2. 최종 기능

> 승인된 3인 팀 구성에 따라 1인 1핵심 기능(총 3개 핵심 기능)을 중심으로 구현하였으며, 추가 구상했던 TUI는 13주차 기능 동결 일정상 범위에서 제외하였다(7장 참고).

### 2.1 기능 요약 (계획 vs 실제)

| 기능 | 주요 명령 | 계획 | 실제 구현 결과 | 담당 |
|---|---|---|---|---|
| **1. 주차별 일정 확인·진행 기록** | `oss week`, `oss week --list`, `oss week <N> --done / --memo` | 현재·특정 주차 일정과 할 일 조회 | 15주 로드맵 + 4주차 보강(`makeup`) 조회, 할 일 완료 토글(`--done`), 주차별 메모(`--memo`), XDG/AppData 영구 저장 및 안내서 변경 시 진행 상태 동기화까지 구현 (PR #37, #65) | 양하윤 |
| **2. 서식 조회·초안·PDF 변환** | `oss format <minutes\|proposal\|midterm\|final>`, `oss activity` | 빈 서식 조회 및 기본 초안 출력 | 회의록·제안서·중간·최종보고서 Markdown 초안 생성, 팀 정보 자동 채움(`.foss8/team.json`/README), 이전 회의록 할 일 이어받기(`--previous`), `gh` 기반 GitHub 활동 로그 자동 채움(`--fetch-activity`), Chrome/Chromium 기반 제출용 PDF 변환(`--pdf`)까지 확장 구현 (PR #33, #36, #41~#45, #66) | 박상재 *(활동 자동 채움 협업: 백지훈)* |
| **3. 평가 기준·기본 파일·활동 점검** | `oss check`, `oss check --path`, `oss check activity` | 평가 기준 출력 및 기본 파일 존재 점검 | 결과물 평가 기준 4개(30점) 안내, 필수 공개 파일 6종 존재/누락 개수 요약, `origin`의 `v1.0.0` 태그 존재 여부 검사, `gh` 기반 주간 최소 활동 기준 대비 팀원별 실적 점검(`--rules`, `--last-7-days`, `--show-links`) 구현 (PR #27, #47, #57, #71, #75) | 백지훈 |
| *(공통/배포)* | `pipx install`, `oss --help` | 클론 후 `python main.py` 실행 | `pyproject.toml` 패키징으로 다른 팀 프로젝트 폴더에서도 `oss` 명령으로 바로 실행 가능 (PR #60), 한·영 README 및 실행 스크린샷 정비 (PR #68, #72, #78) | 박상재 |
| *(보류)* TUI 화면 | — | 중반부 추가 아이디어로 검토 | `tui-test` 브랜치에서 시제품 작업 후 13주차 기능 동결(11/27) 일정 및 CLI 완성도 우선 원칙에 따라 이번 범위에서 제외 | 박상재·양하윤 |

### 2.2 실행 화면 캡처
- **기본 실행 개요**: `docs/images/cli-overview.png` *(README에 포함된 실행 화면 활용)*
- `[TODO: 아래 3~4장 실제 실행 캡처 삽입 — (1) oss week 13 & --done/--memo, (2) oss format minutes --fetch-activity & --pdf 결과, (3) oss check & oss check activity 출력]`

---

## 3. 프로그램 구조

### 3.1 디렉토리 및 모듈 구성
외부 패키지 설치 부담을 없애기 위해 Python 3.12+ 표준 라이브러리만으로 구성했으며, `pyproject.toml`을 통해 `docs/guide/` 안내서 원문을 `foss8.guide_data` 패키지 데이터로 함께 배포한다.

```text
foss-8/
├── main.py                  # 개발용 진입점 (foss8.cli:main 호출)
├── pyproject.toml           # pipx / pip 패키징 및 oss 콘솔 스크립트 정의
├── foss8/
│   ├── cli.py               # argparse 서브커맨드 라우팅 (week, format, activity, check)
│   ├── guide.py             # 안내서 Markdown 로드·파싱 (로컬 docs/guide 또는 패키지 리소스)
│   ├── weeks.py             # 15주 로드맵 및 보강 주차 파싱·출력
│   ├── week_progress.py     # 주차별 완료 표시(--done)·메모(--memo) JSON 영구 저장
│   ├── templates.py         # 회의록·제안서·중간·최종보고서 템플릿 생성
│   ├── minutes.py           # 회의록 초안 생성(주차 계산, 팀 정보, 이전 할 일, 활동 병합)
│   ├── minutes_pdf.py       # Markdown → HTML → Headless Chrome/Chromium PDF 변환
│   ├── activity.py          # GitHub CLI(gh) 호출 및 팀원별 커밋·PR·리뷰·이슈 집계
│   └── check.py             # 평가 기준 안내, 필수 파일 6종 검사, v1.0.0 태그·활동 점검
├── docs/
│   ├── guide/               # 안내서 48쪽 전체 Markdown 분해본 + source-map.json
│   ├── meetings/            # 1~10회차 팀 회의록
│   ├── release/             # v1.0.0 릴리스 노트 (v1.0.0.md)
│   ├── final/               # 최종보고서 초안 및 최종발표 구성안
│   ├── images/              # CLI 실행 스크린샷
│   └── team-agreement.md    # 팀 약속
├── tests/                   # unittest 단위 테스트 7개 모듈 (총 50개 테스트)
└── scripts/check_guide.py   # 안내서 PDF 원문 대비 Markdown 무결성 검증 스크립트
```

### 3.2 데이터 흐름

```mermaid
flowchart LR
    User["사용자 (CLI / pipx oss)"] --> CLI["foss8/cli.py (서브커맨드 라우팅)"]
    Guide["docs/guide (foss8.guide_data)"] --> GuideMod["foss8/guide.py (원문 파싱)"]

    CLI --> Weeks["weeks.py / week_progress.py"]
    CLI --> Format["templates.py / minutes.py / minutes_pdf.py"]
    CLI --> Check["check.py / activity.py"]

    GuideMod --> Weeks
    GuideMod --> Format
    GuideMod --> Check

    Weeks <--> Progress["week_progress.json (XDG/AppData)"]
    Check <--> GH["GitHub CLI (gh) / origin 태그"]
    Format <--> GH
    Format --> PDF["Headless Chrome/Chromium (A4 PDF)"]
```

1. **안내서 기반 조회 (`week`, `format`, `check`)**: `guide.py`가 `docs/guide/`(또는 설치된 `foss8.guide_data`)에서 마크다운 원문을 읽어 주차 일정·서식 구조·평가 항목을 동적으로 파싱한다.
2. **상태 영구 저장 (`week --done / --memo`)**: `week_progress.py`가 OS별 사용자 데이터 디렉토리(`$XDG_DATA_HOME/foss8/week_progress.json`, macOS `Application Support`, Windows `%APPDATA%`)에 저장해 저장소 사본이 달라도 진행 상태를 유지한다.
3. **GitHub 활동 수집 (`activity`, `format --fetch-activity`, `check activity`)**: `activity.py`가 `gh` CLI로 저장소 커밋(중복 SHA·병합 커밋 제외)·PR·리뷰·이슈를 조회하고 한국 시간(KST) 기준으로 팀원별 집계 및 근거 링크를 생성한다.
4. **PDF 생성 (`format minutes --pdf`)**: `minutes_pdf.py`가 완성된 Markdown을 HTML로 렌더링한 뒤 로컬 Chrome/Chromium 헤드리스 모드로 A4 PDF를 생성하며, 실패 시 기존 제출본을 보존한다.

### 3.3 사용 라이브러리 및 외부 도구
- **Python 런타임**: Python 3.12+ (표준 라이브러리만 사용: `argparse`, `json`, `pathlib`, `re`, `subprocess`, `urllib`, `datetime`, `unittest` 등)
- **외부 Python 패키지**: 없음 (`requirements.txt` 의존성 0개)
- **선택 외부 도구**: `gh` (GitHub CLI — 활동 조회), Chrome/Chromium + 한글 글꼴(Noto Sans CJK KR 등 — PDF 변환)

---

## 4. 협업 기록

### 4.1 GitHub Insights & 브랜치 그래프 캡처
- `[TODO: 릴리스·회의록 #10 완료 후 GitHub Insights → Contributors 캡처 삽입]`
- `[TODO: 릴리스·회의록 #10 완료 후 GitHub Insights → Pulse 캡처 삽입]`
- `[TODO: 소스트리(또는 git log --graph) 전체 브랜치 병합 그래프 캡처 삽입]`

### 4.2 팀 통계 표 (누적)
> `[TODO: 최종 제출 직전(12/14~16) foss8 activity 명령 또는 GitHub Insights로 최종 수치 확정]`

| 팀원 | GitHub | 커밋(main) | PR 생성/병합 | 리뷰(Approve/Comment) | 이슈 등록 | 충돌 해결 |
|---|---|---:|---:|---:|---:|---:|
| 박상재 | `@sangjaepark0000` | `[TODO]` *(11/28 기준 45+)* | `[TODO]` | `[TODO]` | `[TODO]` | 실습 + `cli.py`·PR #65 등 |
| 양하윤 | `@sheep-ship-it` | `[TODO]` *(11/28 기준 17+)* | `[TODO]` | `[TODO]` | `[TODO]` | 실습 PR #51 + PR #65 |
| 백지훈 | `@jihun31` | `[TODO]` *(11/28 기준 47+)* | `[TODO]` | `[TODO]` | `[TODO]` | 실습 PR #54 등 |

### 4.3 충돌 해결 사례
1. **사례 1 — 의도적 충돌 해결 실습 (PR #49~#51, #54~#55)**
   - **상황**: 10~11주차 협업 규칙에 따라 팀원 전원이 같은 파일(`docs/drill.md`)의 동일 영역을 각자 브랜치(`feature/drill-a`, `feature/drill-b`, `feature/drill-c`)에서 수정해 병합 충돌을 재현했다.
   - **해결**: 로컬에서 `main` 최신 변경을 가져온 뒤 충돌 마커(`<<<<<<<`, `=======`, `>>>>>>>`)를 직접 비교해 양쪽 변경 내용을 보존하도록 병합하고, 테스트 확인 후 PR #51 등으로 정상 병합했다.
2. **사례 2 — 실제 기능 병합 중 공통 진입점(`foss8/cli.py`) 및 PR #65 충돌 해결**
   - **상황**: `week` 기능(PR #37, #65)과 `check activity`(PR #57), CLI UX 개선(PR #71)이 병렬로 진행되면서 공통 파일인 `foss8/cli.py`와 테스트 코드에서 실제 병합 충돌이 발생했다.
   - **해결**: `main`을 기능 브랜치로 병합(`Merge branch 'main' into feature/weeks`)하며 양쪽 서브커맨드 옵션과 인자를 통합하고, `result_line`의 `week_progress` 인자를 선택적으로 처리해 기존 테스트 호환성까지 복구한 뒤(커밋 `1ae746a`) 전체 단위 테스트 50건 통과를 확인하고 PR #65를 병합했다.

---

## 5. 개인별 기여

### 5.1 박상재 (팀장 · `@sangjaepark0000`)
- **담당 기능**: 서식 조회·회의록/보고서 초안·PDF 변환(`format`, `activity`), 안내서 원문 Markdown 분해, `oss` CLI 패키징, 공개 문서 정비, 1팀 타 팀 기여
- **대표 풀 리퀘스트**:
  1. [PR #36 — 회의록 초안 생성과 제출용 PDF 저장](https://github.com/sangjaepark0000/foss-8/pull/36) (및 연계 PR #41~#45: 팀 정보 재사용, 이전 회의록 할 일 이어받기, GitHub 활동 수집, 보고서 근거 초안)
  2. [PR #60 — 다른 팀 프로젝트에서 `oss` 명령 사용 (`pipx` 패키징)](https://github.com/sangjaepark0000/foss-8/pull/60)
- **리뷰 및 협업 활동**: CLI UX 개선(PR #71)·공개 문서 최신화(PR #72, #78) 작성·병합, 팀 저장소 PR #37·#57·#58·#65·#66·#67·#80 등 리뷰·승인, `cli.py` 실제 충돌 해결, 1팀 기여 PR #68 작성·병합

### 5.2 양하윤 (개발 리드 · `@sheep-ship-it`)
- **담당 기능**: 주차별 일정 확인·진행 기록(`week`, `week_progress`)
- **대표 풀 리퀘스트**:
  1. [PR #37 — 현재 주차, 주차별 내용 출력 · 주차 목록 확인 구현](https://github.com/sangjaepark0000/foss-8/pull/37)
  2. [PR #65 — 캘린더 완료 표시(`--done`), 메모(`--memo`) 추가](https://github.com/sangjaepark0000/foss-8/pull/65)
- **리뷰 및 협업 활동**: 충돌 해결 실습 PR #51 수행, TUI 프로토타입(`tui-test`) 실험 및 기능 동결 범위 판단 참여, `[TODO: 추가 리뷰 PR 번호 확인 후 보완]`

### 5.3 백지훈 (문서 담당 · `@jihun31`)
- **담당 기능**: 평가 기준·기본 파일·GitHub 활동·`v1.0.0` 태그 점검(`check`, `check activity`), 회의록 활동 로그 자동 채우기, 주차별 회의록 서기
- **대표 풀 리퀘스트**:
  1. [PR #57 — 팀원별 GitHub 활동 점검 추가 (`check activity`)](https://github.com/sangjaepark0000/foss-8/pull/57) / [PR #75 — 활동 조회 실패 안내 정리 및 `v1.0.0` 태그 검사 추가](https://github.com/sangjaepark0000/foss-8/pull/75)
  2. [PR #66 — 회의록 생성 시 GitHub 활동 로그 자동 채우기](https://github.com/sangjaepark0000/foss-8/pull/66)
- **리뷰 및 협업 활동**: 7팀 영문 README 번역 PR #68 리뷰·병합, PR #41~#45·#60·#71·#72·#78 리뷰·승인, `v1.0.0` 릴리스 노트 PR #80 작성, 회의록 PR #4·#53·#58·#67·#76 작성

---

## 6. 타 팀 기여

### 6.1 우리가 기여한 타 팀 프로젝트 (1팀 `MinseoKim01/OSS_TEAM_1`)
- **맡은 이슈**: [1팀 Issue #35](https://github.com/MinseoKim01/OSS_TEAM_1/issues/35) — README 설치 및 실행 안내 보완
- **제출 PR**: [1팀 PR #68 — #35 설치 및 실행 안내보안 관련 DB Linux설치 안내 및 .env 설정 수정](https://github.com/MinseoKim01/OSS_TEAM_1/pull/68)
- **병합 여부**: **병합 완료** (2026-11-18, 담당: 박상재)
- **내용**: Linux 환경에서 DB 설치 절차와 `.env` 환경 변수 설정 안내가 누락되어 신규 사용자가 실행에 막히는 부분을 실제 환경 기준으로 검증해 보완했다.

### 6.2 우리 저장소에 병합한 타 팀 기여 (7팀 `@Bwaaab`)
- **관련 이슈**: [foss-8 Issue #38](https://github.com/sangjaepark0000/foss-8/issues/38) — 영문 README 번역
- **받은 PR**: [foss-8 PR #68 — README 영어 번역(`README.en.md`) 및 한·영 전환 링크 추가 (#38)](https://github.com/sangjaepark0000/foss-8/pull/68)
- **병합 여부**: **리뷰 및 병합 완료** (2026-11-22, 리뷰·병합: 백지훈, 사전 변경 안내: 박상재)
- **협업 과정**: `oss` 명령 도입(PR #60)으로 설치 안내가 바뀌는 시점에 이슈 #38 댓글로 변경 예정 사항을 먼저 공유해 외부 기여자가 최신 내용 기준으로 번역할 수 있도록 조율했다.

### 6.3 배운 점
- 외부 저장소에 기여할 때는 코드 수정보다 먼저 상대 팀의 브랜치·이슈·문서 맥락을 파악하고, 제3자 환경(Linux 등)에서 실제로 재현해 근거를 제시하는 것이 리뷰 통과에 결정적임을 배웠다.
- 반대로 외부 기여를 받는 입장에서는 저장소 구조가 변경될 때 이슈를 통해 선제적으로 공지해야 기여자의 중복 작업과 충돌을 줄일 수 있음을 체감했다.

---

## 7. 문제와 해결

### 7.1 기술적 문제 1 — 안내서 원문과 CLI 파싱 결과의 불일치 방지 및 다른 팀 재사용
- **상황**: 48쪽 PDF 안내서에서 주차·서식·평가 기준을 수동으로 코드에 하드코딩하면 오타나 누락이 생기기 쉽고, `pipx`로 다른 팀 폴더에서 실행할 때 로컬 `docs/guide/` 경로를 찾지 못하는 문제가 있었다.
- **시도**: 안내서 48쪽 전체를 장·부록별 Markdown으로 분해하고(PR #18), `scripts/check_guide.py`로 PDF 원문 글자·링크 수와 자동 대조했다. 또한 `pyproject.toml`의 `package-dir`/`package-data`로 안내서 Markdown을 `foss8.guide_data` 리소스로 묶어 패키징했다(PR #60).
- **해결**: `guide.py`가 로컬 개발 환경과 `pipx` 설치 환경 모두에서 동일한 안내서 데이터를 읽도록 통합했고, `check_guide.py` 통과(48/48쪽, 33,355자, 306개 링크 검증)로 원문 정합성을 보장했다.
- **배운 점**: 데이터(안내서)와 로직(CLI)을 분리하고 자동 검증 스크립트를 두면 기능 확장과 배포 시 회귀 오류를 크게 줄일 수 있다.

### 7.2 기술적 문제 2 — `check activity` 오류 메시지 중복 및 PR #65 테스트 호환성 깨짐
- **상황**: `check activity` 조회 실패 시 오류 메시지가 중복 출력되는 문제(#74)와, `week` 기능에 진행 상태(`week_progress`) 인자를 추가한 PR #65가 기존 테스트 및 `main`과 충돌하는 문제가 발생했다.
- **시도**: `check.py`의 예외·안내 출력 경로를 단순화하고 `v1.0.0` 원격 태그 검사를 함께 정비했다(PR #75). PR #65는 `result_line`의 `week_progress` 인자를 기본값(`None`)이 있는 선택 인자로 설계해 기존 호출부와의 호환성을 유지했다(커밋 `1ae746a`).
- **해결**: 전체 50개 단위 테스트가 모두 통과하는 상태에서 기능 동결 전 병합을 완료했다.
- **배운 점**: 공통 함수 시그니처를 변경할 때는 하위 호환성(선택 인자)을 우선 고려하고 단위 테스트로 즉시 검증하는 습관이 중요하다.

### 7.3 협업 문제 — TUI 추가 구현과 기능 동결 일정 충돌
- **상황**: 중반부 이후 CLI 위에 TUI를 얹는 아이디어를 논의하고 `tui-test` 브랜치에서 구현을 시도했으나, 13주차 기능 동결(11/27)까지 완성도 있는 통합과 테스트를 마치기에 시간이 부족했다.
- **시도**: 12주차 회의에서 다이어그램 기반으로 구조를 먼저 검토했으나, 13주차 비동기 회의(Basecamp)에서 남은 일정과 핵심 기능 완성도를 재평가했다.
- **해결**: 제안서의 핵심 기능 3개가 이미 모두 구현된 상태였으므로 TUI를 이번 릴리스 범위에서 과감히 제외하기로 합의하고, 대신 CLI UX 개선(PR #71), 공개 문서 정비(PR #72, #78), `check` 보완(PR #75)에 집중했다.
- **배운 점**: 마감과 기능 동결 시점에서는 욕심을 내어 미완성 기능을 넣기보다, 합의를 통해 범위를 조정하고 기존 기능의 안정성·문서 완성도를 높이는 것이 오픈소스 릴리스 원칙에 맞다.

### 7.4 중간발표 이후 보완 및 방향 점검
- 10주차 중간발표(11/6)에서는 프로젝트 방향성과 핵심 기능 구성에 대해 별도의 수정 지적은 없었으며, 이후 팀 자체 점검을 통해 타 팀에서도 바로 쓸 수 있는 `pipx` 설치 패키징(PR #60), 회의록·점검 기능 간 GitHub 활동 연동(PR #57, #66), CLI UX 및 공개 문서 정비(PR #71, #72, #78)를 중심으로 후반부 완성도를 높였다.

---

## 8. 회고와 향후 계획

### 8.1 잘한 점
- 외부 라이브러리 없이 표준 라이브러리만으로 동작하고 `pipx` 한 줄로 다른 팀도 바로 쓸 수 있는 실용적인 CLI를 완성했다.
- 실제 우리 팀의 매주 회의록 작성·PDF 변환·활동 점검에 `foss-8`을 직접 사용(Dogfooding)하면서 발견한 불편함(PR #66, #71, #75)을 바로 개선했다.
- 3인 팀이지만 이슈 등록 → 브랜치 → PR → 상호 리뷰 → 충돌 해결 → 타 팀 상호 기여까지 오픈소스 협업 워크플로를 끝까지 지켰다.

### 8.2 아쉬운 점
- TUI 기능까지 완성해 보려 했으나 일정상 `tui-test` 브랜치에서 중단하고 범위에서 제외한 점이 아쉽다.
- `[TODO: 양하윤·백지훈 팀원별 아쉬운 점·회고 한 줄씩 취합 후 추가]`

### 8.3 다음에 시도할 것 & 릴리스 이후 계획
- `v1.0.0` 릴리스 이후 새 폴더 클론 재현 테스트 결과에 따라 필요 시 `v1.0.1` 패치 발행
- 다음 학기(2027-1 등) 안내서 개정에 대응할 수 있도록 외부 안내서 설정 파일 지원
- 이번 릴리스에서 보류했던 TUI 대시보드 모드를 별도 마이너 버전(`v1.1.0`)으로 확장

---

## 부록

### 부록 1. 회의록 10회 링크
- [회의록 #1 (2026-09-21)](https://github.com/sangjaepark0000/foss-8/blob/main/docs/meetings/2026-09-21.md)
- [회의록 #2 (2026-10-07)](https://github.com/sangjaepark0000/foss-8/blob/main/docs/meetings/2026-10-07.md)
- [회의록 #3 (2026-10-14)](https://github.com/sangjaepark0000/foss-8/blob/main/docs/meetings/2026-10-14.md)
- [회의록 #4 (2026-10-28)](https://github.com/sangjaepark0000/foss-8/blob/main/docs/meetings/2026-10-28.md)
- [회의록 #5 (2026-11-04)](https://github.com/sangjaepark0000/foss-8/blob/main/docs/meetings/2026-11-04.md)
- [회의록 #6 (2026-11-11)](https://github.com/sangjaepark0000/foss-8/blob/main/docs/meetings/2026-11-11.md)
- [회의록 #7 (2026-11-18)](https://github.com/sangjaepark0000/foss-8/blob/main/docs/meetings/2026-11-18.md)
- [회의록 #8 (2026-11-25)](https://github.com/sangjaepark0000/foss-8/blob/main/docs/meetings/2026-11-25.md)
- `[TODO: 회의록 #9 (2026-12-03 LMS 제출 완료 — GitHub PR 병합 후 링크 추가)]`
- `[TODO: 회의록 #10 (2026-12-10 보강 주 제출 — 새 폴더 실행 재현 결과 포함) 링크 추가]`

### 부록 2. 부록 A 점검표 최종본
- `[TODO: 14주차 v1.0.0 릴리스 및 보강 주 실행 재현 완료 후 docs/guide/appendix-a-checklist.md 기준 전체 체크박스 완료본 삽입]`

### 부록 3. 팀 약속
- [docs/team-agreement.md](https://github.com/sangjaepark0000/foss-8/blob/main/docs/team-agreement.md) *(최종 제출 PDF에는 핵심 내용 요약 표 포함)*
