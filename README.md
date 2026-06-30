# dbt Skills for Microsoft Fabric

Two source-independent agent **skills** for working with **dbt jobs** (`DataBuildToolJob`) in
Microsoft Fabric from a CLI / agentic environment. Each skill is a single self-describing
`SKILL.md` that an AI coding agent (GitHub Copilot CLI, Claude Code, Cursor, etc.) can load to
create, run, inspect, and monitor Fabric dbt jobs via the Fabric REST API (`az rest` / `curl`).

The facts in these skills were **verified hands-on** by building and running a working dbt job
end-to-end against the live Fabric API — not just copied from documentation.

## Skills

| Skill | Purpose |
|---|---|
| [`dbt-authoring-cli`](dbt-authoring-cli/SKILL.md) | Create, configure, update, and run Fabric dbt jobs. Project/profile/command structure, OneLake project upload, cross-workspace & cross-database patterns, Fabric Warehouse T-SQL limits. |
| [`dbt-consumption-cli`](dbt-consumption-cli/SKILL.md) | List, inspect, monitor, and trigger dbt job runs. Definition discovery, run history, status polling. |

## Verified key facts

- The definition **content part is `dbt-content.json`** on the live API (the public docs say
  `dbtjob-content.json`) — always discover it dynamically via `getDefinition`.
- A **DataWarehouse profile** uses the **nested** `properties.typeProperties` shape with
  `workspaceId` + `artifactId` + **`endPoint`** (the warehouse FQDN). The flatter shape from the
  docs fails at runtime with *"The data source type is not supported"*.
- Create the item with `POST /v1/workspaces/{ws}/dataBuildToolJobs` (display name + description),
  then set the definition with `updateDefinition`. The generic `/items` path returns
  `InvalidDefinitionFormat`.
- Trigger a run with **`jobType=Execute`** (other values return `400`).
- `updateDefinition` **replaces all parts** — always resend the content part **plus** every
  `Code/dbt/*` model file **plus** `.platform`, or the model files silently disappear.
- Fabric Warehouse rejects `nvarchar` — wrap `DATENAME()`/`CONCAT()` results in
  `CAST(... AS VARCHAR(n))`.

## Usage

Point your agent at the relevant `SKILL.md`, or open it yourself as a runbook. The skills are
**source-independent**: they use generic placeholders (workspace IDs, warehouse names, model
files) with no dataset-specific assumptions.

## Requirements

- `az` CLI (authentication + `az rest` against the Fabric REST API)
- `jq` for JSON manipulation
- A Microsoft Fabric workspace with the **dbt jobs (preview)** tenant setting enabled

## Attribution

These skills were originally developed as part of, and follow the conventions of, the
[microsoft/skills-for-fabric](https://github.com/microsoft/skills-for-fabric) collection. Some
links in the skill bodies point back to shared reference docs in that repository.

## License

[MIT](LICENSE)
