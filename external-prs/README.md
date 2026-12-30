# External PR filings

This directory is the dedicated staging area for **PR drafts we intend to submit to
repositories we do not control** (upstream projects, standards-adjacent handbooks,
third-party conformance suites). It is not a mirror of upstream merges: a filing here
means a draft was prepared for an upstream review process, nothing more.

## Layout

One subdirectory per upstream repository and issue, and one dedicated PR subdirectory
per individual filing:

```text
external-prs/<owner>-<repo>-<issue>/
├── README.md                 # project-level index and provenance
└── <pr-slug>/                # one folder per upstream PR draft
    ├── pr_body_draft.md
    ├── pr_chapter_draft.md   # or the relevant draft files
    ├── official_*comment.txt # verbatim maintainer response, when applicable
    └── ci/                   # verbatim copy of the upstream public CI workflow
```

The root of `external-prs/` holds no PR files; every filing lives in its own folder.
Existing paths in this repository are frozen — new filings are additive only.

Current entry: [`aliyun-ai-agent-handbook-issue15/`](aliyun-ai-agent-handbook-issue15/)
→ [`issue15-pr-13.4.3/`](aliyun-ai-agent-handbook-issue15/issue15-pr-13.4.3/) (PR #47, chapter draft) and [`issue15-pr-48-engineering-case/`](aliyun-ai-agent-handbook-issue15/issue15-pr-48-engineering-case/) (PR #48, reproducible engineering case).

## Technical neutrality

All filings archived here follow one standard of technical neutrality, modeled on the
public review norms of the venues to which they are submitted:

1. **Bytes over identity.** Technical findings are presented as reproducible artifacts:
   pinned digests, frozen public inputs, offline replay commands, and exact references
   to published specification sections. Who wrote a checker, who ran a measurement, or
   which organization a contributor belongs to is recorded only on the technical record
   where attribution is due, never as a substitute for evidence.
2. **General solution, one reference implementation.** Drafts describe a general
   engineering approach and its applicability conditions, trust assumptions and limits.
   Any named implementation (`iqa-mcp`, `iqa-org`, `rttp`, or others) appears only as
   *one open-source reference implementation among possible implementations*, not as
   a required, exclusive, endorsed, adopted, certified or standardized solution.
3. **No status inflation.** `rttp://` and `iqa://` are *IANA Provisional CRI 27/28*;
   `draft-li-rttp-iqa-addressing-04` is an *Independent Submission, in review*
   (Informational) document in the I-D track, stated separately from the IANA status.
   Filings make no claim of standardization, adoption, certification or joint ownership,
   and add no extra status commentary to either line.
4. **Procedural, venue-owned review.** A filing is an invitation to review, decided by
   the upstream maintainers under their own issue, PR and CI process. Verbatim archives
   of public maintainer responses are pinned by URL and digest; draft text is never
   presented as an accepted upstream change.
5. **Attribution by layer, no campaign layer.** Credit follows the technical layer
   (runner, repository, operator, pinned digest, published record). No filing in this
   directory adopts third-party campaign vocabulary, private ledgers, mutual-endorsement
   formulas, reciprocity demands for personal credit, attribution-by-association, or
   any naming of individuals or groups in disputes unrelated to the technical record.
   Feedback stays inside the venue's procedural channel; coordinated endorsement or
   attribution campaigns are neither engaged nor reproduced here.
6. **Public material only.** Filings contain public specifications, public repository
   paths, public package artifacts and public URLs. No private keys, signing-host code,
   internal identifiers, private paths, internal ledgers or non-public correspondence
   are included.

These constraints apply to every future filing placed under `external-prs/`.
