---
name: build-form
description: Use when the user wants a friendly question form for a DIP decision, so people who are not experts can answer it (on a public page, a private link or through an assistant). Writes the form draft from the decision's rules; a person publishes it.
---

# Write a friendly form for a DIP decision

A form turns the decision's input contract into plain questions. You write it once; DIP scores the answers with the approved
rules, with no model at run time. A person publishes the form on the web.

## Steps

1. Call `get_form_skeleton` for the decision (and `versionNumber` if the user names one). It lists every input the rules read,
   who reads each, suggested `showWhen`/omit conditions and the decision's test cases.
2. Write the form document (`dip.form/1`) in the user's language: one short question per input in everyday words, a hint where a
   term needs explaining, choices with readable labels, "not sure" where a missing answer is acceptable, and `showWhen` so people
   only see questions that matter. Do not drop an input the rules need, and do not add questions the rules never read.
3. Call `create_form_draft` with `decisionKey`, `lang` and `document`, then `check_form`. Fix every error it reports with
   `update_form_draft` (pass the `etag`).
4. Give the user the `reviewUrl`. The form is not visible to anyone until a person publishes it there.

## Rules

- Hidden, blank and "not sure" answers reach the rules as missing data, never as a default value. Do not write questions that
  hide this (for example a pre-selected answer).
- Do not ask for personal data the rules do not need.
