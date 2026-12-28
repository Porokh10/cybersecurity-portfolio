# Selected excerpts from the original project records

These are short excerpts from records I saved during the project. They are not newly generated test logs. Omitted lines are indicated with [omitted]; private paths and most of the hash are redacted. English translations of Russian excerpts are identified separately.

## 1. PERM-003 — my PowerShell transcript (December 11–12, 2026)

I personally ran the backup, restore and verification commands. The validation script was provided by the AI engineering team.

```text
PS [path redacted]> Copy-Item $target $backup
PS [path redacted]> if ((Get-FileHash $backup).Hash -ne (Get-FileHash $target).Hash) {
>>     throw "Backup verification failed"
>> }
[omitted]
PS [path redacted]> Copy-Item $base $target
[omitted]
PS [path redacted]> Get-FileHash $base, $target | Format-List

Algorithm : SHA256
Hash      : FBF6650A5A06[truncated]
Path      : [redacted]

Algorithm : SHA256
Hash      : FBF6650A5A06[truncated]
Path      : [redacted]

[omitted]
PASS  no broad code-running allows
PASS  no stale dangerous allows
PASS  no node ask/deny over test allows
PASS  build.ps1 needs owner approval
[omitted]
PASS  bypass mode disabled
PASS  writes outside working dirs blocked
[omitted]
PASS  WORK settings.local.json = base
[omitted]
PASS  global settings.json unchanged
RESULT: PASS
```

The full hashes matched in the original transcript. This shows the checked configuration matched the approved baseline; it is not a full security audit.

## 2. C012-B — AI engineering report (December 12, 2026)

Original Russian excerpt:

> ## 1. Итог: BLOCKED (код готов, доказательство требует действий владельца)
>
> [omitted] Тесты: 18 из 18 PASS.
>
> [omitted]
>
> Не проверено: настоящий Codex CLI, elevated sandbox, живой Controller. Это проверяет владелец (B1–B7).

English translation: BLOCKED — the code was ready, but proof required owner actions. 18 of 18 tests passed offline. The real Codex CLI, elevated sandbox and live Controller were not verified.

The saved [console photo](agent-watch-blocked.jpg) shows a later blocked attempt, not a successful live isolation test.

## 3. A2-042 — separate AI review (December 17–18, 2026)

Original English excerpt:

> Verdict: PARTIAL — Voice & Personality 2.0 acceptance withheld.
>
> Production: NO-GO.

| Verification | Independent result |
|---|---:|
| A2-042 SHA-256 manifest | 706/706 PASS |

The original report also states:

> Evidence boundary: The manifest excludes the mutable runtime-profile directory, containing 164 files, and the manifest itself. Accordingly, 706/706 verifies the complete declared artifact set. It does not authenticate every byte of the working QA profile.

The AI reviewer performed this check. I reviewed the results and did not treat the manifest result as release approval.

## 4. My decision on a security concern (December 21, 2026)

Original message from me:

> D5 принимаю, а в D3 устраняем риск раскрытия секретов.

English translation: I accept D5, but for D3 we need to remove the risk of secret disclosure.

This was my decision on the reported trust-boundary and secret-exposure findings. The AI team implemented and reviewed the subsequent changes.

## 5. Session 025 — engineering session summary (December 21, 2026)

Selected rows from the original report:

| Карточка | Результат |
|---|---|
| A2-050-R3 | Аудит завершён, H2 закрыт |
| A2-050-R4 | PASS, H1 закрыт |
| A2-051 | TEST TRANSFER PASS |
| A2-052 | CPU / BUILD PASS |

Original report statements:

> Подтверждены 63/63 доверенных нажатия.

| Направление | Статус |
|---|---|
| Production | NO-GO |

English translation: The two findings were closed, the transfer and build checks passed, and 63/63 trusted activations were confirmed. Production was not approved.

These are scoped results from the AI engineering and review process, rather than code or automated tests I authored.
