# 풀 리퀘스트 가이드 / Pull request guide

이 문서는 사람이 쓰든 Claude가 쓰든, 모든 PR을 리뷰어가 빨리 이해할 수 있게 하는 규칙입니다. 커밋 규칙과 검사 명령은 [CONTRIBUTING.md](../CONTRIBUTING.md)에 있고, 그 문서가 이 가이드보다 우선합니다. 본문 틀은 [.github/pull_request_template.md](../.github/pull_request_template.md)입니다.

These rules make every PR, written by a person or by Claude, quick for a reviewer to understand. Commit rules and the check commands live in [CONTRIBUTING.md](../CONTRIBUTING.md), which wins over this guide. The body skeleton is [.github/pull_request_template.md](../.github/pull_request_template.md).

## 이 저장소의 "화면" / What "UI" means here

LocalThings는 Home Assistant 커스텀 통합이라 자체 앱이 없습니다. 화면 변경은 Home Assistant가 그리는 것들입니다: 설정 흐름(config flow) 단계와 오류 문구, 엔티티 이름·상태·아이콘·단위, 기기 페이지의 컨트롤, Repairs 알림, `translations/*.json`의 문구. 이 중 하나라도 바뀌면 UI 변경입니다.

LocalThings is a Home Assistant custom integration, so it has no app of its own. A UI change is anything Home Assistant renders from it: config flow steps and their errors, entity names, states, icons and units, the controls on a device page, Repairs notices, and the text in `translations/*.json`. Changing any of these is a UI change.

## 필수 규칙 / Required rules

1. **UI를 바꾸면 모바일과 데스크톱 스크린샷.** 바뀐 화면마다 전·후를 모두 넣습니다. 테마나 색(아이콘 색, 카드 상태 색 등)이 바뀌면 라이트와 다크도 넣습니다.
   **UI changes come with mobile and desktop screenshots**, before and after for each changed screen, and light and dark too if the theme or colours changed.
2. **PR마다 사람이 보기 쉬운 그림이 하나 이상.** 흐름·권한·데이터(라우팅, 설정 단계, 폴링/푸시, 쓰기 경로, 레지스트리)가 바뀌면 Mermaid 다이어그램, 그 밖에는 전·후 표나 스크린샷을 넣습니다.
   **Every PR has at least one human-friendly visual:** a Mermaid diagram for any change to a flow, permission or data path (routing, setup steps, polling and push, writes, the registry), otherwise a before/after table or a screenshot.
3. **화면이 안 바뀌었으면** 스크린샷 섹션을 지우지 말고 "화면 변경 없음 / No UI change"라고 씁니다.
   **If nothing on screen changed**, write "화면 변경 없음 / No UI change" instead of deleting the section.
4. **합성 데이터만.** 스크린샷, 예시, 픽스처에 실제 기기 UUID, MAC 주소, 시리얼 번호, IP 주소, 토큰, 개인 키, Wi-Fi 이름, 계정 이메일을 넣지 않습니다. 진단 파일은 통합이 가린(redacted) 것만 쓰고, IP는 `192.0.2.x` 같은 문서용 주소를, 이름은 "Kitchen Washer" 같은 가짜 이름을 씁니다.
   **Synthetic data only.** Never put a real device UUID, MAC address, serial number, IP address, token, private key, Wi-Fi name or account email in a screenshot, example or fixture. Use only redacted diagnostics downloads, documentation addresses such as `192.0.2.x`, and made-up names such as "Kitchen Washer".

## 좋은 PR의 모습 / What a good PR looks like

- **작고 한 가지 목적.** 리뷰할 줄이 약 400줄을 넘지 않게 합니다(픽스처·골든 파일·번역 파일은 제외). 리팩터링과 동작 변경은 나눕니다. 여러 이슈를 한 PR에 묶어야 하면 이슈마다 커밋 하나로 나누고 본문에 커밋↔이슈 표를 넣습니다(#1216처럼).
  **Small and single-purpose.** Keep it to about 400 reviewable lines (fixtures, golden files and translation files don't count). Split refactors from behaviour changes. If several issues must share a PR, make one commit per issue and add a commit-to-issue table, as #1216 does.
- **결과를 말하는 제목.** 이 저장소는 접두사 없는 명령형 영어 문장을 씁니다. 예: `Keep Wh precision in energy sensors`, `Add a rinse aid dose select for dishwashers`. 번호 `(#N)`은 머지할 때 붙습니다.
  **A title that states the outcome**, in this repo's format: a plain imperative English sentence with no prefix, such as `Keep Wh precision in energy sensors`. The `(#N)` is added at merge.
- **첫 줄에 `Closes #N`**(또는 일부만 해결하면 `Refs #N`). 이슈가 없으면 "없음 / none".
  **`Closes #N` on the first line** (or `Refs #N` for a partial fix); "없음 / none" if there is no issue.
- **사용자 말로 Before/After**를 먼저 쓰고, 그다음 파일별 짧은 목록을 씁니다.
  **Before/After in plain user terms first**, then a short per-file list.
- **결정과 검토한 대안.** 왜 이 방식인지, 무엇을 버렸는지 한두 줄로 씁니다.
  **Decisions and alternatives considered**, in a line or two each.
- **하드웨어 확인 여부.** 실제 기기에서 확인하지 못한 것은 "Not confirmed on hardware" 목록에 씁니다.
  **Hardware status.** List anything not tried on a real appliance under "Not confirmed on hardware".
- **위험과 되돌리기.** 단순 revert로 되는지, 아니면 사용자의 config entry, 엔티티 ID, 기록(history)이 바뀌어 손이 가는지 씁니다.
  **Risk and rollback:** is a plain revert enough, or does it change users' config entries, entity IDs or history so that something needs fixing by hand?
- **운영 적용 단계**를 순서대로 번호 매겨 쓰고, 순서가 틀리면 무엇이 깨지는지 씁니다. 예: "`smartthings-local` 새 버전을 먼저 PyPI에 올린 뒤 `manifest.json`의 핀을 올린다. 반대로 하면 설치가 실패한다."
  **Numbered owner/deploy steps in order**, saying what breaks if the order is wrong, for example "publish the new `smartthings-local` to PyPI before raising the pin in `manifest.json`, or installs fail".
- **테스트:** 실제로 돌린 명령과 결과(통과·스킵 수, 종료 코드)를 붙이고, 돌리지 않은 것은 "not run"이라고 씁니다.
  **Tests:** the exact commands run with their results (pass and skip counts, exit codes), and what was not run.
- **리뷰어가 먼저 볼 곳**을 한두 개 짚어 줍니다.
  **Pointers for the reviewer** on where to look first.

## Mermaid 다이어그램 고르기 / Choosing a Mermaid diagram

| 바뀐 것 / What changed | 다이어그램 / Diagram | 이 저장소 예 / Example here |
|---|---|---|
| 화면 흐름, 분기, 오류 / Screen flow, branches, errors | `flowchart` | 설정 흐름 단계, `resolve()` 라우팅 순서 / config flow steps, `resolve()` routing order |
| 클라이언트 ↔ 서버 ↔ 외부 호출 / Client ↔ server ↔ external calls | `sequenceDiagram` | HA ↔ 코디네이터 ↔ 기기(CoAP/DTLS, 8888 HTTPS), Observe 푸시, 재시도 / HA ↔ coordinator ↔ appliance, Observe push, retries |
| 테이블(데이터 구조) 변경 / Table changes | `erDiagram` | 레지스트리: DeviceRegistry ↔ Capability ↔ 엔티티 설명자 / registry: DeviceRegistry ↔ Capability ↔ entity descriptors |
| 상태 수명 주기 / Status lifecycles | `stateDiagram-v2` | 기기 온라인·오프라인·복원, 세탁 코스 진행 / appliance online, offline and restored; a wash cycle's progress |

노드 이름은 코드 이름보다 사용자가 보는 말로 쓰고, 한 다이어그램에 노드는 10–15개를 넘기지 않습니다. 한국어, `/`, 괄호가 들어간 이름은 `A["설정 / Setup"]`처럼 따옴표로 감싸야 GitHub에서 그려집니다.

Use user-facing node labels rather than code names, and at most 10–15 nodes per diagram. Quote any label with Korean, `/` or parentheses, as in `A["설정 / Setup"]`, or GitHub won't render it.

## 스크린샷 찍고 붙이기 / Taking and attaching screenshots

이 저장소에는 Playwright나 Cypress 같은 e2e 도구가 없습니다. 스크린샷은 개발용 Home Assistant에서 찍습니다.

This repo has no e2e tool such as Playwright or Cypress. Take screenshots from the dev Home Assistant instance:

1. `docker compose up -d --build`로 띄우고 `http://localhost:8123`을 엽니다(CONTRIBUTING.md의 Dev environment). 실제 기기 대신 가짜 이름과 문서용 IP를 쓴 기기, 또는 테스트 픽스처로 만든 상태를 씁니다.
   Start it with `docker compose up -d --build` and open `http://localhost:8123` (see Dev environment in CONTRIBUTING.md). Use an appliance with a made-up name and a documentation IP, or state built from a test fixture, never your real home's data.
2. 브라우저 개발자 도구의 기기 모드(또는 Playwright MCP 같은 브라우저 도구)로 크기를 맞춥니다: 모바일 **390×844**, 데스크톱 **1280×800**.
   Set the viewport with the browser's device mode (or a browser tool such as Playwright MCP): mobile **390×844**, desktop **1280×800**.
3. 라이트·다크는 프로필 > 테마에서 바꿉니다.
   Switch light and dark under Profile > Theme.
4. 파일 이름은 `<기기>-<테마>-<전후>.png`로 씁니다: `mobile-light-before.png`, `mobile-light-after.png`, `desktop-dark-after.png`.
   Name files `<device>-<theme>-<before|after>.png`, e.g. `mobile-light-before.png`, `desktop-dark-after.png`.
5. 찍은 뒤 MAC, IP, 시리얼, 실명이 보이지 않는지 확인합니다.
   Before attaching, check that no MAC, IP, serial or real name is visible.

**붙이는 방법 / Attaching**

- **사람:** 이미지를 PR 편집기에 끌어다 놓습니다.
  **A person** drags the images into the PR editor.
- **Claude:** 이미지를 직접 올릴 수 없으므로, 별도 브랜치 `pr-assets`의 `<pr-branch>/` 폴더에 커밋하고(main 브랜치에는 절대 넣지 않음) 본문에서 이렇게 링크합니다:
  **Claude** can't upload images, so it commits them to a separate branch named `pr-assets`, under `<pr-branch>/`, never to `main`, and links them like this:

  ```html
  <img src="https://github.com/<owner>/<repo>/blob/pr-assets/<pr-branch>/mobile-light-after.png?raw=true" width="220">  <!-- mobile -->
  <img src="https://github.com/<owner>/<repo>/blob/pr-assets/<pr-branch>/desktop-light-after.png?raw=true" width="380"> <!-- desktop -->
  ```

  `pr-assets` 브랜치에서는 파일 추가만 합니다. 기존 파일을 고치거나 지우거나 강제 푸시하지 않습니다. 브랜치가 없으면 `git switch --orphan pr-assets`로 빈 브랜치를 만듭니다.
  Only add files on `pr-assets`: never edit, delete or force-push there. If the branch doesn't exist yet, create it empty with `git switch --orphan pr-assets`.

- 새 UI 문구가 있으면 번역 키와 언어별 문구를 표로 적습니다(`en.json`이 원본이고, 새 키는 모든 언어 파일에 넣습니다).
  List new UI strings with their translation keys and text per language (`en.json` is the source; new keys go in every language file).

## 예시 본문 / Example PR body

````markdown
## 무엇을 바꿨나요 / What changed
Closes #1234
**Before:** 세탁기 남은 시간이 분 단위로만 보였어요. / A washer's time remaining showed only in minutes.
**After:** 1시간이 넘으면 "1:25"처럼 보여요. / Over an hour it shows as "1:25".

- `registry/capabilities/laundry.py`: 남은 시간 변환 / converts the remaining time
- `tests/test_laundry_remaining.py`: 새 테스트 / new test

## 왜 / Why
사용자가 큰 숫자를 읽기 어려워했어요(#1234). / Users found large minute counts hard to read (#1234).
대안: 단위를 시간으로 바꾸기 — 기존 자동화가 깨져서 버렸어요. / Alternative: switch the unit to hours; dropped because it breaks existing automations.

## 어떻게 작동하나요 / How it works
```mermaid
flowchart LR
  A["기기 응답 / Appliance reply"] --> B{"60분 이상? / Over 60 min?"}
  B -->|"예 / yes"| C["NEW 시:분 / NEW h:mm"]
  B -->|"아니요 / no"| D["분 / minutes"]
```

## 스크린샷 / Screenshots
| | Before | After |
|---|---|---|
| Mobile | <img src="…/mobile-light-before.png?raw=true" width="220"> | <img src="…/mobile-light-after.png?raw=true" width="220"> |
| Desktop | <img src="…/desktop-light-before.png?raw=true" width="380"> | <img src="…/desktop-light-after.png?raw=true" width="380"> |

## 테스트 / Tests
- [x] 테스트 추가 / Added tests: `tests/test_laundry_remaining.py`
- [x] 고치기 전에 실패 확인 (red → green) / Saw it fail before the fix
```
.venv/bin/pytest tests/test_laundry_remaining.py -q   # 3 passed
.venv/bin/pytest tests/ -q -n auto                    # 5970 passed, 40 skipped
```
Not confirmed on hardware: 2시간 넘는 코스 / cycles over two hours.

## 확인 / Checklist
(템플릿의 체크박스 / the template's checkboxes)

## 위험·되돌리기 / Risk and rollback
단순 revert로 충분해요. 상태 값만 바뀌고 엔티티 ID는 그대로예요. / A plain revert is enough; only the state text changes, entity IDs don't.

## 운영 적용 단계 / Owner steps
없음 / none
````
