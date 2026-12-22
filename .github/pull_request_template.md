<!-- 가이드 / Guide: docs/pull-requests.md · 제목: 접두사 없는 명령형 영어 문장 / Title: a plain imperative sentence, e.g. "Keep Wh precision in energy sensors" -->

## 무엇을 바꿨나요 / What changed
<!-- 첫 줄은 Closes #N (일부만 해결하면 Refs #N, 없으면 "없음 / none"). 사용자 말로 Before/After, 그다음 파일별 한 줄. / First line Closes #N; Before/After in user terms, then one line per file. -->
Closes #

**Before:** (한국어) … / (English) …
**After:** (한국어) … / (English) …

-

## 왜 / Why
<!-- 왜 필요했고, 어떤 대안을 검토했고 왜 버렸는지. / Why it was needed, alternatives considered and why they were dropped. -->

## 어떻게 작동하나요 / How it works
<!-- 흐름·데이터·라우팅이 바뀌면 Mermaid (flowchart / sequenceDiagram / erDiagram / stateDiagram-v2). 한국어나 / 가 든 이름은 "따옴표". / Mermaid for any flow or data change; quote labels with Korean or "/". -->
```mermaid
```

## 스크린샷 / Screenshots
<!-- 모바일 390×844, 데스크톱 1280×800, 합성 데이터만. 색이 바뀌면 라이트·다크 둘 다. 화면이 안 바뀌면 "화면 변경 없음 / No UI change". / Mobile and desktop, synthetic data only; light and dark if colours changed. -->
| | Before | After |
|---|---|---|
| Mobile | | |
| Desktop | | |

## 테스트 / Tests
<!-- 실제로 돌린 명령과 결과(통과·스킵 수)를 붙이고, 안 돌린 것은 "not run". 기기에서 확인 못 한 것은 Not confirmed on hardware에. / Paste real commands and results; mark what you didn't run. -->
- [ ] 바꾼 동작에 테스트를 추가하거나 고쳤어요 / Added or updated tests
  - 테스트 파일 / Test files:
- [ ] 고치기 전에 그 테스트가 실패하는 걸 확인했어요 (red → green) / Saw the test fail before the fix
- 테스트를 못 쓴 이유 / Why no test (only if none):
- Not confirmed on hardware:

```sh
.venv/bin/ruff format --check custom_components tests   # always: formatting
.venv/bin/ruff check custom_components tests            # always: lint
.venv/bin/ty check custom_components tests              # always: type check
.venv/bin/pytest tests/<file>.py -q                     # while iterating: one file, without -n auto
.venv/bin/pytest tests/ -q -n auto                      # before pushing: full suite on every core
docker compose up -d --build                            # UI changes or a new smartthings-local pin: dev HA at :8123
# Hassfest and HACS validation run in CI only (validate.yml)
```

## 확인 / Checklist
<!-- 해당 없는 항목은 체크하고 "n/a"라고 적어요. / Tick and write "n/a" for items that don't apply. -->
- [ ] 제목이 결과를 말하는 명령형 문장이에요 / Title is an imperative sentence stating the outcome
- [ ] 한 가지 목적, 리뷰할 줄 약 400줄 이하 / Single purpose, about 400 reviewable lines at most
- [ ] 실제 기기 UUID·MAC·시리얼·IP·토큰·개인 키가 없어요 / No real device UUIDs, MACs, serials, IPs, tokens or private keys
- [ ] 새 문구는 `en.json`에 넣고 모든 언어 파일에도 넣었어요 / New strings are in `en.json` and every other translation file
- [ ] 새 기기·모델은 픽스처와 골든 파일을 추가했어요 / New appliance or model has a fixture and a golden file
- [ ] 테스트가 실제 시간을 기다리지 않아요 / Tests don't wait on real time
- [ ] 주석은 "무엇"이 아니라 "왜"를 써요 / Comments say why, not what
- [ ] 프로토콜 수정은 `smartthings-local`에 따로 보냈어요 / Protocol-level fixes went upstream to `smartthings-local`
- [ ] 커밋 작성자는 책임지는 사람이고 AI 공동 작성자 줄이 없어요 / Commits are authored by the accountable person, with no AI co-author trailers
- [ ] 스크린샷과 다이어그램을 넣었거나 n/a로 표시했어요 / Screenshots and a diagram included, or marked n/a

## 위험·되돌리기 / Risk and rollback
<!-- 무엇이 깨질 수 있나요? 단순 revert로 되나요, 아니면 config entry·엔티티 ID·기록을 손봐야 하나요? / What could break? Is a plain revert enough, or do config entries, entity IDs or history need fixing? -->

## 운영 적용 단계 / Owner steps
<!-- 순서대로 번호를 매기고, 순서가 틀리면 무엇이 깨지는지 적어요 (예: smartthings-local을 먼저 PyPI에 올린 뒤 manifest.json 핀 올리기). 없으면 "없음 / none". / Numbered, in order, with what breaks if the order is wrong. -->
없음 / none
