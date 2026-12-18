---
name: record-and-audit
description: Use when an agent decides on its own (for example with a skill exported from DIP) and the user wants DIP to check those decisions afterwards: send decision records, read the conformance report and the cases that deviated from the approved rules.
---

# Record decisions and read the audit

Some agents run without calling DIP at decision time. They keep a record of each decision (`dip.decision-record/1`) and DIP
scores those records later against the approved rule version. DIP is not on the agent's path: recording never blocks a decision.

## Send a record

Call `record_decision` with `decisionKey` and one `record` object. Keep the record exactly as the agent wrote it (decision key
and version, `recordId`, `at`, `status`, the outcome the agent chose, input). Do not edit a record to make it match the rules: the
point is to see the difference. The call does not run the decision and returns no verdict; DIP scores the record later. Reuse
the same `recordId` to retry safely.

For many records, use `dip_record.py flush` from the exported skill package instead of one call per record.

## Read the audit

- `get_conformance_report` (`decisionKey`, `from`, `to`): share of records that MATCH the approved rules, DEVIATION,
  UNDETERMINED (DIP lacked data) and INVALID, with the report hash.
- `list_deviations`: the records where the agent's outcome differs from DIP's, with both outcomes and the reasons. A person may
  have judged a deviation already (`judgement`).
- `list_change_requests`: deviations a person judged to be a gap in the rules. These are candidates for the
  `propose-rule-change` skill.

## Rules

- Report numbers exactly as DIP returned them, with the period they cover.
- You cannot judge a deviation or delete a record; a person does that on the DIP web review desk.
- To build an agent that decides on its own, a person exports the skill (`export_skill`) for one approved version.
