---
name: run-approved-decision
description: Use when the user asks for a business decision that their organisation keeps as approved rules in DIP (refund, discount, credit, eligibility, intake, fraud check, tax deadline…), or asks to "check with DIP". Runs the deployed rule version and reports what DIP returned, never an outcome you worked out yourself.
---

# Run an approved decision in DIP

DIP holds business rules that a person approved and locked. Your job is to ask DIP, not to decide. The answer you give is the
outcome DIP returned, with its reasons, and the execution id so a person can open the trace.

## Steps

1. **Find the decision.** Call `list_decisions`. Pick the one whose title matches the user's question. If two could fit, ask the
   user which one. If none fits, say that DIP has no approved process for this and stop: do not answer from general knowledge.
2. **Learn what it needs.** Call `describe_decision` for that key. It returns the input contract, the outcome field and the
   possible outcomes. If `get_form` is available and returns a form, ask the user the form's questions in order instead, skip a
   question whose `showWhen` hides it, and offer "not sure" where the form allows it.
3. **Collect the input from the user.** Ask only for fields the contract needs. Never invent a value to fill a gap. A value the
   user does not know is left out (or answered "not sure" on a form): DIP treats it as missing on purpose and may return an
   unknown or a review outcome.
4. **Run it.** Call `execute_decision` with `decisionKey` and either `input` or `formAnswers`. Set `explain: true` when the user
   wants reasons. Reuse the same `idempotencyKey` if you retry after a network error, so the decision is not counted twice.
5. **Report.** Give the outcome exactly as DIP named it, the reasons from the explanation, and the execution id. If the status is
   not `COMPLETED` (for example `WAITING_REVIEW` or a failure), say so plainly: there is no outcome yet, a person will decide or
   the input must be fixed. Do not soften, round or reinterpret the outcome.

## Rules

- Never claim an outcome DIP did not return. If a tool fails, report the error code and message.
- Results are masked: personal data in the output may show as masked values. Do not try to recover it.
- To explain an earlier result, call `explain_execution` with its execution id; `get_execution` gives its status.
- You cannot change rules here. If the user thinks a rule is wrong, use the `propose-rule-change` skill.
