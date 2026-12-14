# Google Docs AI Editing Skill

[English](README.md) | [繁體中文](README.zh-TW.md)

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/dingyunstudio)

**A practical way for AI to work with Google Docs: read the rules, back up first, then edit precisely and verify.**

Created by 定沄整合設計工作室 (DingYun Studio), this Skill brings together document editing methods, troubleshooting experience and verification practices developed through actual use. It supports precise text changes, document formatting, native tables, controlled whole-document revisions and recovery.

> Version: 0.1.0 | Includes SKILL.md, eight operating chapters, two operational references and two templates.

**Quick links:** [Key features](#features) · [Quick start](#usage) · [What you can do](#capabilities) · [Workflow](#workflow) · [Operating documents](#chapters) · [License and commercial use](#license)

<a id="features"></a>

## Key features

- **Read the rules first:** obtain SKILL.md, the applicable chapters and concrete operating methods before starting; do not act from memory or guess at indices or tool capabilities.
- **Pre-edit backup:** create and verify the backup required by §04.2 before writing. Each Work Package requires a verified backup before its first edit to each formal document; new high-risk tasks, a changed baseline and recovery have their own requirements.
- **Precise edits:** identify the document, tab, exact target and protected boundaries; use fresh indices and revisions as required, while preserving surrounding text, formatting, links and tables.
- **Immediate readback:** verify actual text, structure and neighboring content after every Write Unit at the applicable verification depth; do not treat tool success as acceptance.
- **Document formatting and layout:** use established native formatting and table methods; where a local DOCX or rendered preview is appropriate, distinguish its visual checks from verification of the online Google Doc.
- **Structured troubleshooting:** inspect current state after a mismatch, missing paragraph or interrupted response; use an eligible bounded correction or stop and propose recovery, rather than blindly replaying a write.

<a id="usage"></a>

## Quick start

### First use

Provide this repository or the complete Skill folder to an AI that can read it, then supply your document link and request. For example, in an environment with GitHub and Google Drive connections:

```text
@github Use dingyunstudio/google-docs-ai-skill.
Read SKILL.md, the overview, and the applicable chapters and operational references in full first, then follow their rules.
@google drive Here is my Google document: [document link]
Read it and propose a clearer layout. Keep the wording unchanged. Do not edit yet.
```

### Continue using DYS in the same conversation

After loading the Skill, refer to it as “DYS” in the same conversation without repeating the entire instruction.

```text
Use DYS for this document: [document link]
Change only the later occurrence of this sentence. Leave everything else alone.
```

Carry forward the confirmed constraints. Identify a new document, tab or scope afresh and perform Current State Verification for each new Write Task. A new conversation must obtain the Skill and current state again. When using both Docs and Sheets methods, select by document URL and actual task, not the DYS brand name alone.

<a id="capabilities"></a>

## What you can do

| Request | What you can say | How the Skill guides the AI |
|---|---|---|
| Read-only discovery | “Read this document and propose a better layout. Do not edit yet.” | Identify content, structure, available tools and constraints; keep planning read-only. |
| Precise text updates | “Change the last sentence of the second paragraph. Leave everything else alone.” | Identify the exact target and verify its text and neighboring content. |
| Repeated text or whole-document replacement | “Change only the second occurrence,” or “Replace every ‘Draft’ with ‘Final’.” | Distinguish unique and repeated targets, choose bounded replacements, and verify coverage, formatting and link URLs. |
| Continue after your own edits | “I just updated the document. Read it again before continuing.” | Re-establish current content, revision and indices rather than using an old draft. |
| Headings and layout | “Improve the layout, but keep the wording, links and tables.” | Plan the visual changes, protect content and structure, and check the actual result; use render or visual QA where needed. |
| Native tables | “Insert a small table at this location and enter the approved text.” | Establish a safe insertion point, create the table, re-read the actual cell indices, then perform and verify approved writes. |
| New document or approved replacement | “Create a new version for review,” or “Replace the original with this approved draft while keeping its link.” | Compare eligible routes and confirm document identity, link, content and replacement scope before proceeding; formal adoption is a separate authorized decision. |
| Troubleshooting and recovery | “A paragraph disappeared after the last edit. Investigate first.” | Stop further writes, compare current content with the trusted baseline, then propose recovery subject to its separate approval gates. |

These are operating methods provided by the Skill. Actual execution depends on current tools, permissions, authorization and verification capability. Keeping the original link, creating another file, formal adoption and sharing changes follow the approved plan.

<a id="workflow"></a>

## How the AI handles your request

1. **Read the methods:** obtain [SKILL.md](SKILL.md), [the overview](references/00-overview.md), and all applicable rules and operational references before proceeding. Required text must be read in full, not inferred from filenames or summaries.
2. **Confirm target and authorization:** use current tools to identify the document, tab, revision, indices, structure, scope, risk and required verification. Present a concrete plan in plain language and obtain explicit approval. Read-only and planning tasks do not write. The [task contract](templates/task-contract.md) is an AI work record, not a mandatory user form; obtain technical details with tools rather than asking the user to fill them in.
3. **Verify the current state and back up first:** follow §04.1 → §04.2 → §04.3 in [preparation and trust baseline](references/02-preparation-and-trust-baseline.md). Create and verify the required pre-edit Backup Copy in the specified, verified Google Drive backup folder. Report the actual backup ID or link, location and verification before writing. If a required backup or other prerequisite cannot be verified, do not write. A local export or version history is not a substitute for the required long-term backup.
4. **Edit precisely and read back:** select the approved route and risk-appropriate Write Units. Use current indices and the latest revision where required. Immediately check actual results and protected boundaries after each Unit, including full structural integrity and visual checks where applicable; use only the permitted correction or stop rule if an anomaly appears.
5. **Report outcomes:** use the [verification report](templates/verification-report.md) to state actual changes, backup, revision, protected scope, readback evidence, verified and unverified items, and the final result or stopping point. No claim of completion without the required evidence.

<a id="verification"></a>

**Acceptance is based on the current task's result.** The AI applies established operating methods, checks tool support and authorization, and verifies the actual document after each applicable change.

## Environment

- An AI environment that can read the complete Skill and applicable chapters. The workflow was developed for ChatGPT Chat; actual capabilities depend on the available tools and permissions, not merely a subscription label.
- Tools and permissions for the necessary native Google Drive/Docs reads, edits, backups and readback.
- Structural evidence for headings, lists, tables, links, styles, tabs and revisions; appropriate local document tools and rendered or visual evidence for layout-sensitive work.

The package includes no connector, editing program, automatic layout engine or document wizard and does not guarantee error-free AI behavior. Plain-text access supports understanding and planning, not native write or structural verification capability. GitHub loading requires repository read access; local installation depends on the AI tool. Keep SKILL.md, references, templates, LICENSE, LICENSES and COMMERCIAL.md together.

<a id="chapters"></a>

## Operating documents

Start with [SKILL.md](SKILL.md) and the overview, then follow the applicable reading paths, including the mandatory Write rules. Operational references provide concrete requests, readback, troubleshooting and tested operating patterns; they are not independent authorization.

| File | Original section numbers / purpose |
|---|---|
| [00 Overview](references/00-overview.md) | Workflow, rule index, and navigation by need |
| [01 Governance and task control](references/01-governance-and-task-control.md) | §00–03: identity, authorization, current evidence, required reports |
| [02 Preparation and trust baseline](references/02-preparation-and-trust-baseline.md) | §04–06: CSV, backup, revision, risk, and verification depth |
| [03 Boundary and structural planning](references/03-boundary-and-structural-planning.md) | §07: boundaries, structural units, and the two correction models |
| [04 Execution and verification](references/04-execution-and-verification.md) | §08: per-unit writes, readback, integrity, evidence |
| [05 Stop and safeguards](references/05-stop-escalation-and-guards.md) | §09–10: stopping, recovery sources, connector guards |
| [06 Modes and checklists](references/06-operating-modes-and-checklists.md) | §12–14: Modes A/B/C, failure patterns, checklists |
| [07 Maintenance and responsibilities](references/07-maintenance-and-cross-sop.md) | §15–16: rule reuse, read-only review, input responsibilities |
| [08 Native editing](references/08-operational-native-editing.md) | Precise targeting, per-occurrence replacement, native structure and recovery |
| [09 Formatting and tables](references/09-operational-format-and-table.md) | Native table/cell creation, paragraph and font styles, local pagination, render QA and resumption |

Operating chapters and templates are written in Traditional Chinese; the English README is a user introduction. Package chapter numbers and original section and rule IDs serve different purposes. L0–L5, V1–V5, boundary checks, exceptions, Stop/Recovery and §09.3 routing remain applicable. The task contract and evidence report replace private cross-manual inputs; no private handbook is required. This public edition preserves the practical methods developed through use by DingYun Studio.

<a id="license"></a>

## License and commercial use

### Noncommercial use

© 2026 定沄整合設計工作室. Documentation and prose templates are licensed under [CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt). See [LICENSE](LICENSE) for file coverage.

### Commercial permission and contact

This project is source-available and free for noncommercial use under its license; it is not licensed as OSI-defined open source. For commercial permission, see [COMMERCIAL.md](COMMERCIAL.md) and contact [dingyun.studio@gmail.com](mailto:dingyun.studio@gmail.com).

Questions and improvement suggestions are welcome. Licensing and commercial sublicensing arrangements must be clarified before incorporating substantive third-party contributions.

## ☕ Support this project

If this Skill helps you, consider [buying me a coffee](https://ko-fi.com/dingyunstudio) to support ongoing maintenance.

Support is voluntary and does not include commercial permission. For commercial use, see [COMMERCIAL.md](COMMERCIAL.md) and contact the studio separately.
