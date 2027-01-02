# 오픈소스 활동 이력

- 2026-12-23 [release-scope](https://github.com/lsszz2100/release-scope) 최초 공개. Git 인덱스 검사 CLI 및 4개 언어 문서, 테스트 6개 통과.

[v0.1.0 릴리스](https://github.com/lsszz2100/release-scope/releases/tag/v0.1.0), README 다이어그램·JSON 예제 및 GitHub 토픽 추가. Product Hunt·Reddit 초안 작성, 게시 미완료.

- 2026-12-23 · [AutoLog](https://github.com/lsszz2100/autolog/commit/d4156b6bfc8cdab033d3784c9cd0cb110cda681b) — `3) 준비물` 형식의 소제목 판별과 번호 재정렬을 수정했습니다. Python 테스트 5건 통과. Windows 화면은 미검증입니다.

- 2026-12-23 · [release-scope v0.2.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.2.0) — 개인정보 검사(신분 번호, 카드 번호, 휴대폰 번호, 사용자 폴더 경로)와 pipx 설치를 추가했습니다. 단위 테스트 12개 통과.

- 2026-12-23 · [release-scope v0.2.1](https://github.com/lsszz2100/release-scope/releases/tag/v0.2.1) — 전각 숫자에서 멈추던 문제와 한글에 붙은 번호를 놓치던 문제를 고쳤습니다. 단위 테스트 15개 통과.

- 2026-12-23 · [skilltrigger v0.1.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.1.0) — Agent Skill 트리거 평가 도구입니다. 라벨 붙은 질의를 Claude Code로 돌려 Skill 도구 호출을 판정하고 질의별 PASS/FAIL을 표시하며 의존성이 없습니다. 테스트 38개 통과, Python 3.9–3.13 CI 통과, 예제 weekly-report 스킬 demo 실행 12/12 통과. 프로필 쇼케이스(lsszz2100/lsszz2100)를 12월 공개작과 현재 스타 수로 최신화했습니다.

- 2026-12-24 · [Release Scope ](https://github.com/lsszz2100/release-scope/commit/b80077009f05b979005c261055d61a83d5b41d22) · 빈 줄 뒤 자격증명의 줄 번호 오류를 수정했습니다. 테스트 16개 통과 (LF, CRLF).

- 2026-12-24 · [release-scope](https://github.com/lsszz2100/release-scope/commit/c82e3bb1b594b15ca6f6746f8fb19dc871e3e952) — 무작위 입력 시험으로 휴대폰 번호 뒤 카드번호를 놓치는 문제를 찾아 고쳤고, 매우 긴 줄의 검사 속도도 개선했습니다. 테스트 20개 통과.

- 2026-12-24 · [skillweight v0.1.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.1.0) — 에이전트 스킬 컨텍스트 무게 검사기: SKILL.md 프런트매터를 Agent Skills 규격에 맞는지 검증하고, 시작 메타데이터·본문 토큰을 예산과 비교하며, 겹치는 설명(단어 집합 Jaccard)과 누락 참조를 표시합니다. 의존성 없음, 테스트 73개 통과, 예제 스킬 3개. 영문·한국어·일본어·중국어 문서. GitHub 토픽 추가, Product Hunt·Reddit·Hacker News 런치 초안 준비(미게시).

- 2026-12-24 · [VibeHacking](https://github.com/lsszz2100/VibeHacking/commit/077d9daf0def1836ad5ddf6600933c7ec5859837) — 워게임 문제 630개의 분류가 "undefined"로 보이던 문제를 고치고, README에 바로 플레이하는 링크를 넣었습니다. 브라우저로 확인했습니다.

- 2026-12-25 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/cd624aa2034c4ef8b7eced8f05bc6530d39c3050) — 규칙별로 직전 일치 지점부터 줄바꿈을 세도록 개선했습니다. 테스트 21개가 통과했습니다.

- 2026-12-25 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/583daf55605d3be212ba1b995e4b1942f6e2f6f6) — 손 라벨 21줄이 든 정답셋 평가기(nunchi.evaluate, python -m nunchi.run eval)를 추가하고 테스트 8개를 보강(총 36개), Python 3.11–3.13 CI와 CI 배지, README.ja.md·README.zh.md를 넣었습니다. 저장 기록 점수는 결정 21/21, 자격 7/8(ev-007 한 건은 검토자 라벨과 불일치), 차단 관문 12/12, 모델 호출 0회 침묵 12/12, 인용 16/16입니다.

- 2026-12-26 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/5e35c14628011795d2634c36352ae6c2b998de1d) — 셸 `export` 뒤의 따옴표로 감싼 인증값 할당을 탐지합니다. 테스트 22개 통과.

- 2026-12-26 · [kshorts-studio](https://github.com/lsszz2100/kshorts-studio/commit/b6ed4b4c1447fd9e19ee19cf004b6d71e10b4a57) — 보관함에 예약·발행 상태 필터, 길이 필터(30초 미만·30~60초·60초 이상), 상태별 개수와 총 길이 요약, 보이는 목록의 CSV 내보내기(UTF-8, 수식 주입 방지)를 추가했습니다. 테스트 36개 추가(총 462개 통과). GitHub Actions CI([ci.yml](https://github.com/lsszz2100/kshorts-studio/commit/9eb9d52b5a0b9172cb1ecfa6b611a20c682be746))를 Node 20·22에서 돌려 두 잡 모두 통과했고, CI 배지와 일본어·중국어 README 전체 문서를 넣었습니다.

- 2026-12-27 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/a4fdd4b4c8e4b1662033976c3719a1d36abcc260) — UTF-8 BOM 뒤 첫 줄의 자격 증명 탐지 누락을 수정했습니다. 테스트 23개가 통과했습니다.

- 2026-12-27 · [skillweight v0.2.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.2.0) ([커밋](https://github.com/lsszz2100/skillweight/commit/5a77fefcc6bc87f1427f549cf3521de60fb25e4a)) — 기준선 스냅샷과 증가 관문을 추가했습니다. `--save-baseline FILE`로 스캔을 기록하고, `--baseline FILE`이 `Baseline` 블록(시작 메타데이터·본문 토큰의 전후 값, 추가·삭제 스킬, 스킬별 변화, 새로 생기거나 해소된 발견 사항; `--json`에는 `baseline` 객체)을 붙이며, `--max-growth N`은 시작 메타데이터가 N토큰 넘게 늘면 종료 코드 1로 실패합니다. 없거나 형식이 다른 기준선 파일은 종료 코드 2입니다. 테스트 23개를 추가해 총 96개가 Python 3.9–3.13에서 통과했고, README와 한국어·일본어·중국어 문서를 갱신했습니다.

- 2026-12-27 · [grok-builders-kit v0.4.0](https://github.com/lsszz2100/grok-builders-kit) ([커밋](https://github.com/lsszz2100/grok-builders-kit/commit/9427cc34a8eee2773cb32ce74b45867643de9a61)) — 이미지 이해를 추가했습니다. `grok-kit ask --image PATH|URL --image-detail low|high|auto`와 `Grok.ask(images=...)`가 로컬 파일을 base64 데이터 URL(JPEG·PNG·WebP·ICO, 25MiB 제한)로 바꿔 `input_text` 앞에 넣고, MCP 도구 `grok_ask`도 같은 인자를 받습니다. 기본 base URL을 `https://api.grok.com/v1`(2026-12-17부터 Grok API의 새 주소, `api.x.ai`도 `--base-url`로 계속 지원)으로 옮기고 `XAI_API_KEY`가 비면 `GROK_API_KEY`를 읽습니다. 테스트 30개 추가(총 145개)와 ruff 검사 통과, Python 3.9–3.13 CI 통과, 4개 언어 README·아키텍처 문서·`examples/07_vision.py`를 갱신했습니다.

- 2026-12-28 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/72a58a65bdaac3adbe418c4ce11fd85b64cb69c7) — 마감 캘린더 내보내기: `GET /export.ics`가 대시보드의 판단·검색·마감 임박·정렬 필터를 그대로 따라 다가오는 마감마다 종일 iCalendar 일정 하나씩을 씁니다. 침묵 처리 기록과 지난 마감은 빼고, 감지된 마감 연장을 반영하며 하루 전 알림이 붙습니다. 개별 기록은 `/d/<run_key>/calendar.ics`. RFC 5545 이스케이프와 75옥텟 접기 처리. 테스트 10개 추가(총 67개), Python 3.11–3.13 CI 통과, 4개 언어 README 갱신.

- 2026-12-28 · [skilltrigger v0.3.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.3.0) ([커밋](https://github.com/lsszz2100/skilltrigger/commit/196b9ddbef1241b8428ad42852be9a13927f3b30)) — `--jobs N`으로 실제 에이전트 질의를 최대 N개 병렬 실행하면서 보고서 순서는 질의 파일 그대로 유지합니다(demo 에이전트는 그대로, JSON에 `jobs` 기록, 표 머리글에 `Jobs: N` 표시). 배리어 테스트를 포함한 테스트 7개 추가(총 59개), Python 3.9–3.13 CI 통과, 4개 언어 README·문서와 CHANGELOG·ACTIVITY 갱신.

- 2026-12-28 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/435afd6e868a6da6ec395d104cd4de55c8eff9bf) — CR·CRLF·LF 혼용 시 자격 증명 누락과 행 번호 오류를 수정했습니다. 테스트 24건 통과.

- 2026-12-29 · [Skillweight v0.3.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.3.0) ([커밋](https://github.com/lsszz2100/skillweight/commit/6d45f0e59a615ad3579059967102c5b25b730a2d)) — 필요할 때 읽는 참조 파일의 토큰 무게(`Refs` 열, JSON `reference_tokens`), 본문 중복 `W055`·미참조 파일 `W056` 경고, `--ignore GLOB`을 추가했습니다. 테스트 108건, Python 3.9–3.13 CI.

- 2026-12-29 · [Release Scope v0.3.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.3.0) ([커밋](https://github.com/lsszz2100/release-scope/commit/c9d4f2fd7d74bb58b6de03dda27c670826c64a65)) — 커밋 범위(풀 리퀘스트)를 끝 커밋 트리에서 검사하는 `--range A..B`, `HEAD` 추적 파일 전체 검사 `--all`, 커밋 전 훅 `--install-hook`·`--uninstall-hook`, 하위 폴더에서도 저장소 기준 상대 경로를 추가했습니다. 테스트 34건.
- 2026-12-30 · [skilltrigger v0.4.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.4.0) ([커밋](https://github.com/lsszz2100/skilltrigger/commit/652b4f26177750902eea6b59726327ccc6637cb3)) — CI 출력: `--md FILE`은 GitHub 마크다운 보고서(요약, 질의별 표, 못 켜진·엉뚱하게 켜진 질의, `--compare` 시 기준선 대비 변화, `-`이면 표 대신 stdout)를, `--badge FILE`은 5단계 색 구간의 shields.io 엔드포인트 JSON 배지를 씁니다. 신규 테스트 12개(총 71개), Python 3.9–3.13 CI 통과, 4개 국어 README·문서와 CHANGELOG·ACTIVITY 갱신.

- 2026-12-30 · [research-brief-kit v0.2.0](https://github.com/lsszz2100/research-brief-kit/releases/tag/v0.2.0) ([커밋](https://github.com/lsszz2100/research-brief-kit/commit/46d753a34383f21a2c0b146a2c9f8a98b99c286f)) — 발췌보다 먼저 도는 출처 필터: `--max-per-domain N`은 호스트당 최대 N건, `--exclude-domain LIST`는 하위 도메인까지 제외하고 남은 출처를 [1]부터 다시 매깁니다. `--diff PREV.json`은 이전 매니페스트와 비교해 새·빠진 출처 절과 매니페스트 `diff` 객체를 더합니다. 신규 테스트 19개(총 38개), Python 3.11–3.12 CI 통과, 4개 국어 README 갱신.

- 2026-12-31 · [skillweight v0.4.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.4.0) ([커밋](https://github.com/lsszz2100/skillweight/commit/6bde68f27642c89a1bfec0dd1fe0e5674360eef3)) — `--sarif FILE`이 GitHub 코드 스캐닝용 SARIF 2.1.0 로그를 씁니다: 발견 사항마다 결과 하나(`ruleId`, 등급, 메시지, 작업 디렉터리 안이면 그 기준 상대 `SKILL.md` 경로), 규칙 목록은 이번 스캔에서 나온 코드만. `--sarif -`은 텍스트 보고서 대신 표준 출력(`--json`과 동시 불가), `W060` 예산 경고 같은 스캔 전체 발견 사항은 위치 없이 보고. 새 테스트 9개(총 117개); Python 3.9–3.13 CI 통과; README·4개 언어 문서·CHANGELOG 갱신.

- 2026-12-31 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/b96cccca06e7a590073f9040d506e1bf060f60c2) — JSON 내보내기: `GET /export.json`이 대시보드의 필터·정렬 결과를 구조화 JSON으로 돌려줍니다(`exported_at`, `count`, `total`, 적용된 `filters`, 기록마다 판단과 한국어 라벨, 자격, 공고명, 주최·주관·포털·URL, 연장 감지가 반영된 마감, `days_left`, `next_action`, `approval_status`, 검증·전체 인용 수, `llm_calls`, `reason`). **JSON 내보내기** 링크가 현재 필터를 유지합니다. 새 테스트 8개(총 75개); Python 3.11–3.13 CI 통과; 4개 언어 README 갱신.

- 2026-12-31 · [Release Scope](https://github.com/lsszz2100/release-scope/blob/main/tests/test_release_scope.py) — 테스트용 임시 저장소에서 전역 Git 설정을 격리했습니다. 전역 훅으로 실패하던 9건이 통과했습니다. 31건 통과, 3건 건너뜀.

- 2027-01-01 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/914160c2622426f0fdabec4bdd58c1e3f29bf546) — HEAD 전체 검사 결과를 변경 경로로 잘못 표시하던 문제를 수정했습니다. unittest ✅ 31 · ⏭ 3 (Hypothesis)

- 2027-01-01 · [skilltrigger v0.5.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.5.0) — `--suggest`가 설명 진단을 더합니다. 못 켜진 질의에는 설명에 없는 질의 단어와 이미 겹치는 단어, 엉뚱하게 켜진 질의에는 설명과 겹친 단어, 두 질의 이상에서 반복된 단어를 보여 줍니다. 같은 내용이 `--md` 절과 JSON 보고서 `suggestions` 객체에 들어갑니다(커밋 6bc451e). 테스트 84개 통과(신규 13개), Python 3.9–3.13 CI 통과, 4개 국어 README·CHANGELOG·ACTIVITY 갱신.

- 2027-01-02 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/3fbd3fe0b72377916f49f97353b09e459473f0e3) — 하위 폴더에서 실행해도 기본 검사는 저장소 전체의 스테이지 파일을 확인합니다. 경로는 저장소 루트 기준입니다. unittest ✅ 32 · ⏭ 3 (Hypothesis)

- 2027-01-02 · [Claude-architect-Certification · 연습 퀴즈](https://github.com/lsszz2100/Claude-architect-Certification/commit/ded2f7726ac841d06957ace53b677f3b4e03382a) — Ch.26 Markdown 원본에서 만든 50문항 인터랙티브 퀴즈 웹앱: `docs/quiz.html`(단일 파일·오프라인) — 연습 모드(즉시 채점·해설·복습 챕터 링크), 시험 모드(문항당 2분 타이머·검토 표시·문제 번호판·일괄 채점·시간 종료 자동 제출), 도메인·문항 수·섞기 설정, 합격선 720점 기준 도메인별 정답률 결과표, 오답 노트·이어서 풀기(localStorage). `tools/build_quiz.py`가 파싱·검증 후 `docs/quiz.html`·`docs/quiz-data.json` 생성(`--check`로 최신성 검사), 테스트 21개 통과, README(한·영)·TOC·Ch.26 페이지에 링크. 공개 주소 https://lsszz2100.github.io/Claude-architect-Certification/quiz.html
