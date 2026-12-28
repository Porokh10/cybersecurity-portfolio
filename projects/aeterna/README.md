# AETERNA / ANNA GAMING

Personal project, November 2026 to present

## Why I started it

I wanted a local AI assistant for my own use. As the project grew, I organized AI tools to help with development, testing and review. I wanted to control what they could do on my computer and make sure they did not change files or start sensitive tasks without my permission.

## My role

I decide what the team works on, set access rules, approve tasks, review the results and take part in manual testing. Most of the code and automated tests were written by the AI tools. The separate AI reviewer checked their work. This is my personal project, not a cybersecurity job or an external security audit.

## My Engineering UI

![Original approval dialog showing task scope and owner approval](evidence/approval-card.jpg)

This is a photo I took during development. It shows the task scope, restrictions and Approve & Start button. Private paths are covered.

## Example 1: Checking and restoring permissions

A development permission file no longer matched the approved version.

**What I did:** I used Windows PowerShell to make a backup and check that it matched the existing file. I restored the approved file, compared the SHA-256 hashes and ran the project's existing permission check.

**Result:** The restored file matched the approved version and the check passed. I did not write the validation script.

**What I learned:** A matching hash tells me that two files match. It does not tell me whether the whole system is secure.

## Example 2: Controlling access for AI agents

I wanted a separate reviewer to check the work without being able to edit the code or read private credentials.

**What I did:** I asked for a read-only AI reviewer, set limits on its role and required my approval for sensitive operations.

**Result:** The team reported successful offline checks. Agent Watch blocked a live attempt because isolation was not proven. I cannot claim that full live isolation has been verified.

![Agent Watch console showing a blocked attempt](evidence/agent-watch-blocked.jpg)

This real console photo shows that the auditor did not start when isolation could not be proven.

**What I learned:** Give tools only the access they need. If a required safety check is missing, stop rather than assume it is safe.

## Example 3: Testing changes before release

One action in the assistant needed to work only when I authorized it. The AI reviewer found security issues that needed to be fixed.

**What I did:** I asked the team to fix a possible secret exposure, approved changes in development (DEV) only, reviewed the test and audit results, and took part in manual checks. I kept the test environment (TEST) separate.

**Result:** The team reported that all 21 transferred files matched. The specific action passed practical checks with exceptions, but the overall production release remained on hold.

**What I learned:** A successful build is not the same as a safe release. I need to review the evidence and make sure the acceptance requirements are met.

## More details

[Project evidence notes](evidence-index.md) contain the task IDs, reported test results and limits. The evidence page contains cropped photos and short excerpts from my saved records. Private paths, identifiers and credentials are withheld. These are past results, not new tests.
