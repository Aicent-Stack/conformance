<!--
Archived from https://github.com/probityai/agent-evidence-vectors/issues/585
(issue comments) on 2026-12-01. The text below the marker is byte-exact as
retrieved, LF-normalized for storage; sha256 of the archived text (the verbatim
section as stored, below the marker): e964e3d21d45878fdac1d375c45f7286a5f2eced3cf24f09c544a62e33ebcdf5.
Issue #585 is still open at archive time: the venue's registration PR merged
with "Refs #585", not "Closes", and the corpus work is tracked in the issue.
-->

THREAD verbatim archive — sha256 of archived text: e964e3d21d45878fdac1d375c45f7286a5f2eced3cf24f09c544a62e33ebcdf5
================================================================


===== astrogilda @ 2026-11-25T05:08:14Z =====
Yes, it fits: a corpus and its readers here, with the byte layout and the closed standing set staying normative in the draft, nothing vendored. The entry carries the [seven items of the registry RFC](https://github.com/probityai/agent-evidence-vectors/blob/main/docs/proposals/predicate-registry-rfc.md), and the refusal-reason-priority entry (#544) is the template.

Between -02 and -03 the layout and standing set match, but -03 makes flags MUST be 0x0000. Is -03 (sha256 73470850daae844c51f281d6acf6d74419bb1b8c762270f1c411469c78cbc52c) the revision the entry should name, so the corpus gets a non-zero-flags case?

===== Aicent-com @ 2026-11-25T07:32:12Z =====
Yes — name -03 (sha256 73470850daae844c51f281d6acf6d74419bb1b8c762270f1c411469c78cbc52c) as the revision the entry cites.

Your reading of the delta is exact: between -02 and -03 the 128-byte layout, the closed standing set, and the refusal vocabulary are unchanged. What -03 adds is the receiver-side tightening — the flags row now reads "MUST be 0x0000 in version 1" (previously "sent as 0x0000"), and the Section 7.2 verification procedure rejects a frame whose flags are not 0x0000. So a non-zero-flags case fits as a negative case under -03: rejected by the verification procedure.

For clarity on pins: our vector families keep their -02 seals (they pin the revision their recorded runs were sealed against); what this entry names is the predicate's normative source, and that should be the current revision.
