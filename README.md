# Dataverse Retest Planner for XrmToolBox

**ArvionTech • Free tool • Build 0.3.2.1**

Turn differences between published Dataverse columns into a regression checklist. Compare the same table across two environments or use two snapshots taken before and after a release. The tool opens inside XrmToolBox under the name **Arvion Retest Desk 032**.

## Try a fictional change

1. Open the tool and choose **Preview sample**. Alternatively, import [before.json](before.json) on the left and [after.json](after.json) on the right.
2. Compare the snapshots. Look for three suggestions covering a shorter text limit, a new choice and a newly required reference.
3. Inspect each before and after value. Add a tester and export Excel, CSV or an HTML report. All checks start as **Not run**. The tool does not execute tests.
4. Compare the same snapshot on both sides as a control. Expect no detected differences.

### Free regression checklist

[Try nine manual checks for a Dataverse quote release](Dataverse-9-Checks.md) or [open the CSV](Dataverse-9-Checks.csv). Test a shorter text limit, a new priority choice and a required reference. The example includes checks for older records and imports.

## Compare your environments

Use a sandbox where you have permission to read published metadata. Connect the source in XrmToolBox. Use **Connect target** or **Add environment** to attach the other connection. Choose the correct source and target, then enter the same table logical name for both. Capture each side and check its environment label and field count before comparing. Export your findings before changing environments or closing the tab.

An added item appears in the target. A removed item is absent from the target. A field can produce several checks, including separate additions and removals of choices. Verify scope, renames, virtual fields and permissions before interpreting a difference as deletion.

## Scope and privacy

This version compares field presence, types, requirement levels, text limits and supported numeric choice values. It does not check all labels, forms, business rules, scripts, relationships, permissions or integrations. A clean comparison does not establish release readiness.

Live capture requests published table and attribute metadata through XrmToolBox. The tool does not query business records or update the organization. Reports and snapshots can expose schema details. Store them privately and use fictional examples in issue reports. Do not post tenant URLs, connection data, screenshots of live environments or real customer exports.

For problems, record the tool version, XrmToolBox version, operation, sanitized error code and a reproduction using the two supplied examples. Contact ArvionTech at arviontech.studio@gmail.com.

This is an independent ArvionTech tool. Microsoft and XrmToolBox do not sponsor or endorse it.
