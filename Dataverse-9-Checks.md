# Nine manual checks for a Dataverse quote release

**ArvionTech · Free checklist for Dynamics 365 testers**

A quote description used to accept 500 characters. Now it accepts 250. A new quote saves correctly, but what happens when someone edits the title of an older quote with 400 characters in its description?

[Open the nine-check CSV](Dataverse-9-Checks.csv) and use **Download raw file** to save a copy. Use a spreadsheet that opens CSV files. No account, plugin or purchase is required to use the checklist.

## Set up the exercise

The fictional `av_quote` example has three changes. The description limit drops to 250, priority gains choice 300 and the reference becomes required on the form. The snapshots describe fields only. Adapt these checks to your own authorized sandbox. Use synthetic quotes and disable any route to real recipients.

For the length checks, use `=REPT("A",249)&"Z"` in a spreadsheet and paste the resulting value. Change 249 to 250 or 399 for the longer examples. The final Z helps you spot a cut-off value. Keep a copy of the original text for comparison.

## Description length · 500 → 250

| ID | What to try | What to verify |
|---|---|---|
| Q-01 | Save exactly 250 plain characters, then reopen the quote. | All 250 characters are present, including the last one. |
| Q-02 | Paste 251 characters and try to save. Reopen any saved version. | The user sees the limit or an error. Flag silent clipping even if the save succeeds. |
| Q-03 | In a sandbox, open a pre-change quote with 400 characters. Change only its title, then save and reopen. | The original text survives or an approved exception is shown. Compare the full text against the baseline. |

## Priority choice · Absent → 300

| ID | What to try | What to verify |
|---|---|---|
| Q-04 | Select the new priority with value 300. Save and reopen the quote. | The intended label appears and the stored choice is 300. |
| Q-05 | Edit a different field on a quote with priority 100. Repeat with 200. | Each original priority keeps its value and label. |
| Q-06 | Send a fictional quote with priority 300 through a sandbox routing rule or export. | The value reaches the expected queue or mapped column. It never silently falls back to a default. |

## Required reference · None → ApplicationRequired

| ID | What to try | What to verify |
|---|---|---|
| Q-07 | On the intended model-driven form, leave the reference blank and try to save. | The form identifies the missing reference and blocks the save as specified. |
| Q-08 | Enter Q-1042 as the reference, save and reopen the quote. | The quote saves and the stored reference is exactly Q-1042. |
| Q-09 | Use an approved test import that omits the reference. Compare the result with the integration contract. | The import follows the agreed rule for missing references. Record any difference from the form behavior. |

## Record the outcome

Assign an owner. Use **Not run**, **Passed**, **Failed** or **Blocked**. If an older test quote or approved integration path is unavailable, record the gap. Keep evidence private and use a reference such as EV-02 in the sheet.

For example, if the 251st character disappears without a warning, record Q-02 as **Failed** against this checklist. Save the observed length, the missing final character and a defect reference. Retest after the fix. A passing form check does not establish how an import behaves.

## Optional offline tracker

To record actual results, link defects and prepare a branded review report, open the CSV in [ArvionTech Regression QA Desk Pro](https://arviontech.gumroad.com/l/keimmv?utm_source=github&utm_medium=referral&utm_campaign=quote_checks) ($29 once for one user). You perform the checks manually. The spreadsheet is yours to use independently.
