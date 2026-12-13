# Home
<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Copyright 2026 Peter Shiller -->

This page answers what the guard is and where each answer stands in the wiki. The guard runs one command under a finite deadline and ends the whole process tree at the deadline.

## Contents

- [What the guard is](#what-the-guard-is)
- [Who the guard is for](#who-the-guard-is-for)
- [A first run in one line](#a-first-run-in-one-line)
- [Map of the wiki](#map-of-the-wiki)
- [Sponsors](#sponsors)

## What the guard is

The guard is a universal process-tree guard. A process tree is a process and every process that starts from it. The guard holds one run inside one job object on the proven backend. The job object ends every process in the tree when the job closes.

The guard is a library and four role programs: full, deadline, gate and contain. The short name `ptg` is the full program under a shorter file name. The current version is 1.0.0. The guard has no third-party dependencies. The license is the Apache License, Version 2.0.

The command forms, the exit codes, the notices, the environment variables, the program names and the install layout are fixed for all 1.x releases. [Fixed for 1.x](Command-Reference#fixed-for-1x) lists them.

[↑ Back to Contents](#contents)

## Who the guard is for

Use the guard when a command can outlive its purpose. A test run can hang. A server can stay in the background. A child process can stay after its owner ends. A plain timeout ends only the process that it started, and the children keep running. The result is a hung agent session, a stuck Continuous Integration (CI) runner, a locked file or a port that stays busy.

An artificial intelligence (AI) coding agent starts many such commands. A CI job starts many such commands. The guard gives each command a deadline that ends the whole tree.

Start with [Getting Started](Getting-Started) for a first run. Start with [Hook Integrations](Hook-Integrations) to wire a host.

[↑ Back to Contents](#contents)

## A first run in one line

```powershell
process-tree-guard --timeout 60 -- my-command arg1 arg2
```

The command runs for at most 60 seconds. Exit code 124 means the deadline ended the tree. Exit code 125 means a guard error, or the owner exited first. Any other code is the code of the command. The [Command Reference](Command-Reference) lists every form.

[↑ Back to Contents](#contents)

## Map of the wiki

The sidebar lists the same pages. Its group Repository lists the files that stand outside the wiki.

| Group | Page | What it answers |
|---|---|---|
| Use | [Getting Started](Getting-Started) | Install, verify, run and remove the guard. |
| Use | [Programs and Roles](Programs-and-Roles) | Choose a program. |
| Use | [Command Reference](Command-Reference) | Forms, options, exit codes, notices, variables, and what is fixed for 1.x. |
| Use | [Extendable Runs](Extendable-Runs) | Work that outlives one deadline under a cap. |
| Use | [Extension Log and Holds](Extension-Log-and-Holds) | The log, the hold and rate limits, and when the log is evidence. |
| Use | [Approval Above the Cap](Approval-Above-the-Cap) | Approval, refusal and record of a cap over six hours. |
| Use | [Hook Integrations](Hook-Integrations) | Wire an agent host; what each vendor does. |
| Use | [Policy File and Layout](Policy-File-and-Layout) | Where the programs and the policy file stand. |
| Use | [Linux Components](Linux-Components) | The two opt-in Linux components. |
| Understand | [Guarantees and Limits](Guarantees-and-Limits) | What the guard promises, what not, and what is supported. |
| Understand | [Security Model](Security-Model) | Report scope, known behaviour, stored data. |
| Understand | [Platform Support](Platform-Support) | The evidence tier of each target. |
| Understand | [Architecture](Architecture) | The shape of the source tree. |
| Understand | [Source Tree](Source-Tree) | What each folder and file under `src/` holds. |
| Understand | [Dependency Graph](Dependency-Graph) | Which module uses which module. |
| Understand | [The Seam Criterion](The-Seam-Criterion) | Which files reach the platform, and why. |
| Understand | [Decision Records](Decision-Records) | Why each design choice is as it is. |
| Understand | [Glossary](Glossary) | What each term means. |
| Prove | [Testing](Testing) | The suites, how to run them, what they cover. |
| Prove | [Manual Prompt Check](Manual-Prompt-Check) | The prompt behaviour a person checks before a release. |
| Prove | [Benchmark](Benchmark) | How to run and read the release benchmark; what 1.0.0 measured. |
| Prove | [Measurement](Measurement) | The cost of each path in counted calls. |
| Build | [Building From Source](Building-From-Source) | Build and check the programs. |
| Build | [Contributing and Release](Contributing-and-Release) | The rules for a change, what continuous integration runs, how a release is made. |

[↑ Back to Contents](#contents)

## Sponsors

process-tree-guard was built at the Meta Global AI Developer Hackathon, sponsored by [Cerebral Valley](https://cerebralvalley.ai), [Meta](https://www.meta.com), [Baseten](https://www.baseten.co), [Fireworks AI](https://fireworks.ai) and [Modal](https://modal.com). We thank them for their support.

[↑ Back to Contents](#contents)
