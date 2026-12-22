# CLAUDE.md

Follow @AGENTS.md and [CONTRIBUTING.md](CONTRIBUTING.md) in full. They win over this file if anything conflicts.

## Pull requests

- Follow [docs/pull-requests.md](docs/pull-requests.md) and fill every section of `.github/pull_request_template.md`, writing "없음 / none" or "n/a" rather than deleting one.
- Keep PRs small and single-purpose, with a plain imperative outcome title (e.g. "Keep Wh precision in energy sensors"), `Closes #N` on the first line and Before/After in user terms first.
- For UI changes (config flow, entities, Repairs, translations), include mobile 390×844 and desktop 1280×800 screenshots, before and after. Use synthetic data only: no real UUIDs, MACs, serials, IPs or keys.
- You can't upload images, so commit them to the `pr-assets` branch under `<pr-branch>/` (add files only, never on `main`) and link them with `blob/pr-assets/...?raw=true`.
- Every PR needs at least one visual (a Mermaid diagram for flow or data changes, otherwise a table or screenshot), risk and rollback, and numbered owner steps.
- Commit as the accountable person with no AI co-author trailers (CONTRIBUTING.md). Never merge unless the owner asks.
