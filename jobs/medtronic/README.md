# Medtronic (GO&SC Insights)

Role: Analyst Data Engineer (ADE).

## Cues that a request is Medtronic
Medtronic, ADE, GO&SC, GOSC, Governance Handbook, procedure IDs (`DFD-P01`, `PBI-P06`, "P06"), DevOps Feature, `GOSC DF WS0# [TEST]` workspaces, Power BI dataflows.

## Work
- Governed Power BI delivery on Snowflake. Work is tracked as Azure DevOps Features.
- Every Feature needs a peer-reviewed Dataflow Diagram (Miro) before build starts (Governance Handbook section 2).
- Dataflows are copied into a `[TEST]` workspace by JSON export / import, repointed, refreshed, then promoted.

## Skills to load
- `dfd-p01` - Dataflow Diagram for a feature; what objects and source systems it needs.
- `pbi-p06` - duplicate a governed dataflow into a `[TEST]` workspace.

A procedure ID on its own is enough to load the matching skill. Follow procedures as written; this client is process-heavy and deviations need a reason.

## Sources
- Notion: Work Hub > Medtronic area (`38244f466f1b8104bb0fd928a6cfaf50`).
- Mail / calendar: TODO (Outlook; confirm client policy before connecting any third-party tool).
- Miro: needs the Miro connector authorized.

## People
TODO: manager, peer reviewers for DFDs, workspace owners.

## Conventions
TODO: other procedure IDs in use, DevOps board / area path, hours reporting.
