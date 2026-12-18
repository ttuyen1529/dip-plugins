---
name: propose-rule-change
description: Use when the user wants to change a business rule kept in DIP (a threshold, a row of a rule table, a new case). Prepares a change proposal and its test impact for a person to approve on the DIP review desk. It never publishes or deploys anything.
---

# Propose a rule change in DIP

You prepare the change; a person approves it. DIP has no tool that approves, publishes or deploys, and the person who edited a
proposal cannot approve it. Your work ends with a link to the review desk.

## Steps

1. **See what can be edited.** Call `get_editable_rules` with the decision key. It lists the rule tables, their rows and columns.
   Call `get_change_proposal` too: if a proposal is already open, continue that one (with its `etag`) instead of starting another.
2. **Agree the change with the user in plain words** before you call anything that writes: which rule, which cell, old value,
   new value, and why. Ask when the request is ambiguous.
3. **Propose it.** Call `propose_rule_change` with `edits` (`ruleSet`, `ruleId`, `set` of column → cell text, `enabled`,
   `description`, or `addRule`) and a short `reason`. When the rule's description states the value you change (a threshold, a
   list), rewrite the `description` in the same edit, in the rule's language. When a policy step's reason names it too (see
   `policySteps` from `get_change_proposal`), rewrite it with `reasons` (`step`, `rule`, `reason`). To change an open proposal, call
   `update_change_proposal` with the `etag` you read.
4. **Check the impact.** Call `preview_change_proposal`. Tell the user which test cases now give a different outcome and whether
   any check failed. A lint item `CHANGE.STALE_TEXT` means a description or a policy reason still names the old value: fix a
   description with an edit and a policy reason with `reasons` in `update_change_proposal`. A changed test case that now fails is
   accepted by the person on the review page, not by you. If `get_review_notes` returns notes from a reviewer, answer them with a new edit, not in chat only.
5. **Hand over.** Give the user the `reviewUrl`. Say clearly that the change is **not live** until a person approves it there.

## Rules

- Never say a change is live, approved or deployed.
- A 409 with `heldBy` means someone else holds a draft: tell the user who, and stop.
- Keep cell text in the DIP expression syntax that `get_editable_rules` shows; if a value is refused, report the error and ask.
- Deeper edits (new contracts, decision graphs) use the draft tools (`create_*_draft`, `update_*_draft`, `validate_*`,
  `run_decision_tests`, `simulate_decision`). They also end at a person's approval on the web.
