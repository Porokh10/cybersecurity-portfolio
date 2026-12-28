# AETERNA — project evidence notes

These are real photos and short excerpts from my private project records, mostly from December 2026. The AI tools performed the automated tests and the separate AI reviewer checked the work. I reviewed their reports and performed the manual checks described in the main project page.

| Record | Result | What it means |
|---|---|---|
| PERM-003 (Dec 11–12) | PowerShell backup verified, SHA-256 hashes matched, permission check PASS | I performed the manual restoration check. It does not prove the whole system is secure. |
| C012-A (Dec 12) | 50/50 offline tests; conditional PASS | The auditor package passed the reported checks, with limits. |
| C012-B (Dec 12) | 18/18 offline tests; live isolation not proven | A saved Agent Watch console photo shows C012B-TEST-01 was blocked before the auditor started. |
| A2-050-R4 (Dec 21) | 189/189 focused tests, 271/271 regression tests, 3 type checks | Separate AI review closed two findings across R3/R4; runtime testing was separate. |
| A2-051 (Dec 21) | 21/21 files matched, 70/70 integrity checks, 17/17 protected memory checks | The transfer to TEST passed. This was not a build or runtime check. |
| A2-052 / Session 025 (Dec 21) | CPU/build PASS; 63/63 trusted activation checks reported | Specific action accepted with exceptions; production not approved. |
| A2-037 / Session 021 (Dec 16) | 39 PASS, 8 PARTIAL, 3 FAIL in manual QA | Live acceptance was incomplete. |
| A2-042 / Session 022 (Dec 17–18) | 706/706 SHA-256 entries matched | The declared manifest excluded the mutable runtime profile and itself. Live QA remained partial. |
| Session 027 (Dec 26) | Gaming Awareness TEST transfer/build reported PASS | Practical runtime acceptance was still open. Production was not approved. |

## Original photos from my project

The photographs below are cropped from the images I took during development, not mockups. Private local paths, internal IDs and full hashes are covered. No result text has been changed.

**Task approval (A2-004)** — the owner reviews the task before starting it.

![A2-004 task approval](evidence/approval-card.jpg)

**Active card (A2-004-AUDIT)** — GO is recorded; the UI provides cancellation and revoke controls. The photo shows the confirmation dialog, not proof that the cancellation was executed.

![Active card and cancel dialog](evidence/active-card-and-cancel.jpg)

**Completed cards (A2-002)** — status and finish proof are recorded.

![Completed cards and finish proof](evidence/completed-cards.jpg)

**Agent Watch (C012B-TEST-01)** — a live attempt was blocked when isolation could not be proven; Codex did not start.

![Blocked auditor console](evidence/agent-watch-blocked.jpg)

## Excerpts from the actual records

Read the short [PowerShell transcript and engineering report excerpts](evidence/report-excerpts.md). Original Russian statements are accompanied by brief English translations. The excerpts show the recorded results and limitations.

The numbers above come from different checks. They should not be added together or treated as proof of complete application security. Unredacted screenshots, full logs, private paths, credentials and source code are not included.
