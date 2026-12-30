# External PR filing — aliyun/ai-agent-handbook issue #15

This directory archives the draft of a PR we intend to file upstream to
[`aliyun/ai-agent-handbook`](https://github.com/aliyun/ai-agent-handbook),
following the maintainer's invitation in
[issue #15, comment `8171763834`](https://github.com/aliyun/ai-agent-handbook/issues/15#issuecomment-8171763834).
Nothing here is an upstream PR, an accepted change, or an endorsement by Aliyun.

## Contents

All PR files live in [`issue15-pr-13.4.3/`](issue15-pr-13.4.3/), a dedicated folder for this single upstream filing.

- [`issue15-pr-13.4.3/pr_chapter_draft.md`](issue15-pr-13.4.3/pr_chapter_draft.md) — proposed new section `13.4.3 面向第三方独立验证的证据封存与离线复核`,
  to be inserted after `13.4.2 审计事实与可复核证据链` in
  `04-governance/第 13 章　Agent 的可观测性.md`. Existing sections `13.4.3`–`13.4.5`
  would be renumbered by the editors if merged.
- [`issue15-pr-13.4.3/pr_body_draft.md`](issue15-pr-13.4.3/pr_body_draft.md) — PR description, five-point mapping to the official comment,
  reproducibility notes, version-alignment status and scope.
- [`issue15-pr-13.4.3/official_issue15_comment.txt`](issue15-pr-13.4.3/official_issue15_comment.txt) — verbatim archive of the official response.
- [`issue15-pr-13.4.3/ci/aliyun_pages.yml`](issue15-pr-13.4.3/ci/aliyun_pages.yml) — verbatim copy of the upstream repository's public GitHub Actions
  workflow (`Build and publish reading site`), kept here so the draft can be checked against
  the same `npm run check` / `npm run build` / `npm run check:build` / `npm test` chain
  before filing upstream. It is an archived reference, not an active workflow of this repository.

## Technical neutrality

The chapter describes a general engineering approach and uses `iqa-mcp 1.0.4` only as one
open-source reference implementation. `rttp://` and `iqa://` are *IANA Provisional CRI 27/28*;
`draft-li-rttp-iqa-addressing-04` is an *Independent Submission, in review* (Informational)
document. No claim of standardization, adoption, certification or joint ownership is made.

## Sibling PR filing

- [PR #48 — reproducible engineering case](https://github.com/aliyun/ai-agent-handbook/pull/48): [`issue15-pr-48-engineering-case/`](issue15-pr-48-engineering-case/), independent of PR #47.
