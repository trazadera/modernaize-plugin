---
name: modernaize
description: Use when the user works with ModernAIze, TIL (Trazadera Intermediate Language), legacy program migration or modernization, ModernAIze projects, the Understand views, enrichment, proposals or generated outputs. Teaches how to drive the ModernAIze MCP tools.
---

# Working with ModernAIze

ModernAIze converts legacy programs (SAS, Qlik, Informatica, DataStage, COBOL and others) into
TIL, a semantic JSON description of what the program does, and then helps produce a modern
implementation from it. The stages are:

1. **Parse**: source files become a TIL snapshot (phase "source").
2. **Enrichment**: the TIL is enriched with derived knowledge (phase "enriched").
3. **Proposal**: the Proposal Worker designs the new system from the enriched TIL with an
   architecture you choose. A proposal is a series of revisions (phase "system-definition").
4. **Output**: the Output Worker generates code from one exact proposal revision into a
   destination (dbt or Java), has it reviewed and repairs it.

You reach all of it through the ModernAIze MCP tools. Every tool runs with the permissions of the
token the user configured, so a refusal is the product's answer, not a bug.

## Recommended flow

1. `list_projects` to see what exists and where each project stands (tilStatus). Reuse a project
   before creating a new one.
2. `create_project` (needs a name and a sourceLanguage) when the user has new source code.
3. Upload everything first: `upload_source_zip` for many files, `upload_source_files` for up to 20
   small text files. Uploads do not start enrichment by default.
4. `generate_til` once, after all uploads, to parse the whole project.
5. `trigger_enrichment`, then poll `get_til_status` every 10 to 30 seconds until the verdict is
   ENRICHED (or ENRICHED_PARTIAL, PARSE_FAILED or ENRICHMENT_FAILED).
6. Understand the system with the `understand_*` tools and the `til_*` tools below.
7. Proposal: `list_proposal_options` to pick an architecture and a model alias, `create_proposal`,
   then `get_proposal_status` every 30 to 60 seconds until it is SUCCEEDED, FAILED or CANCELLED.
   `list_proposals` shows the proposal and its revisions.
8. Output: `list_output_options` to pick a destination, `create_output` with the proposal revision
   version, then `get_output_status` every 30 to 60 seconds until it is final. Read the results
   with `list_output_files`, `get_output_file_content`, `search_output_files` and
   `get_quality_report` (read the summary and the points each dimension loses first, then page the
   findings of one dimension or kind).

Worked example: "migrate this folder of DataStage jobs to dbt on Snowflake". Call `list_projects`
to check for an existing project, `create_project` with sourceLanguage DATASTAGE, zip the folder
and call `upload_source_zip`, then `generate_til`, `trigger_enrichment` and `get_til_status` until
the verdict is ENRICHED. Call `understand_briefing` for the overview. Ask the user which
architecture they want; `list_proposal_options` lists them (for example a medallion one). Once the
user agrees to start it, call `create_proposal` with that architectureId and follow it with
`get_proposal_status`. When it has SUCCEEDED, `list_proposals` gives its revisions: take the last
revision version. Call `list_output_options`, pick the dbt destination whose platform is
snowflake, and, once the user agrees, call `create_output` with proposalVersion set to that
version and systemBlueprintId set to that destination. Follow it with `get_output_status`.

## Projects and uploads

- `list_projects`: the project catalog, paginated (page, size), with each project's tilStatus.
- `create_project`: new source project. Needs EDITOR.
- `delete_project`: permanently deletes a project and its files. Needs ADMIN and the argument
  confirm set to true, only after the user explicitly agrees.
- `upload_source_files`: up to 20 inline text files, 1 MB each. Needs EDITOR.
- `upload_source_zip`: a base64 ZIP archive, the better choice for many files. Needs EDITOR.
- `generate_til`: parses every source file in the project. It blocks until parsing is done. Needs
  EDITOR.
- `trigger_enrichment`: starts enrichment asynchronously. A reply saying it is already running is
  a normal answer, not an error. Needs EDITOR.
- `get_til_status`: where the TIL stands, as one verdict: NONE, PARSE_FAILED, PARSED, STALE,
  ENRICHING, ENRICHED, ENRICHED_PARTIAL or ENRICHMENT_FAILED. ENRICHED_PARTIAL is usable with
  warnings: report it as is. PARSED right after starting enrichment can be transient, so check once
  more after about 10 seconds.

## Proposals

A proposal needs an ENRICHED (or ENRICHED_PARTIAL) project.

- `list_proposal_options`: the architectures (id, name, description), the model aliases with
  their level (high or medium) and the default, and the user's own ARCHITECTURE blueprints
  (userBlueprints). launchable false means no proposal can start now.
- `create_proposal`: starts the Proposal Worker with an architectureId, and optionally a
  modelAlias, a name, ordered userBlueprintIds (up to 20 of the user's ARCHITECTURE blueprints,
  the first wins a conflict) and instructions. Needs EDITOR. This is a paid run: only start it when
  the user asked for it.
- `get_proposal_status`: the runs of a project, or one run by runId. QUEUED, LAUNCHING and RUNNING
  are in progress; SUCCEEDED, FAILED and CANCELLED are final. PAUSED means an operator stopped it
  at a save point and may resume it. error says why it failed.
- `list_proposals`: the proposals and their revisions. Pass a revision version to `create_output`.
  The NAKED entry is the enriched TIL, not a proposal.
- `cancel_proposal`: stops a running proposal. Needs EDITOR and confirm set to true, only after the
  user explicitly agrees.

## Outputs

- `list_output_options`: the destinations the Output Worker supports (dbt ones with a
  systemBlueprintId, Java ones with a frameworkRealizationId), the target platforms for Java, the
  available CONVENTIONS blueprints with appliesTo (DBT, JAVA_SPRING or ANY), and the model aliases
  with their level.
- `create_output`: starts the Output Worker on one proposal revision (proposalVersion) and exactly
  one destination: systemBlueprintId (dbt, optional orchestration) or frameworkRealizationId (Java,
  optional targetPlatformId). Optional ordered userBlueprintIds (up to 20), modelAlias and name. Needs EDITOR. This is a
  paid run: only start it when the user asked for it.
- `list_outputs`: every output of a project with its status, its origin (WORKER, or GIT_IMPORT when a
  sync brought it from the repository), parentOutputId, git revision (commit, branch, pull request)
  and validation state.
- `get_output_status`: the authoritative status of an output. PENDING and GENERATING are in
  progress; COMPLETED, COMPILE_FAILED, ERROR and ABANDONED are final. worker.error says why a
  Worker failed; read it when errorMessage is empty. proposalVersion is the proposal revision the
  output was generated from. worker.phase PAUSED means an operator stopped
  the Worker at a save point: the output stays GENERATING until it is resumed. fileCount is the
  number of files; list them with `list_output_files`. It also carries origin, parentOutputId,
  revision and validation.
- `cancel_output`: stops an output that is still generating. Needs EDITOR and confirm set to true,
  only after the user explicitly agrees.
- `retry_output`: generates a failed or abandoned output again, as a new output whose id it
  returns. Needs EDITOR. This is a paid run.
- `list_output_files`: one page of the files of an output (size defaults to 200), each with path,
  size, type, status, a content hash and whether it changed against the parent output. Filter by
  a path substring with q or by changed. The answer carries total: ask for the next page until
  page times size reaches it. No contents.
- `get_output_file_content`: the content of one file, by its exact path from the file list. It
  stops at 1 MiB and says truncated; pass preview false to read the whole file. A binary file
  returns its size and hash, not its content.
- `search_output_files`: finds text in the files of an output, literal or regex, with optional
  caseSensitive and a path glob. Returns matches (path, line, text), skipped (files it could not
  search, with the reason) and truncated.
- `get_quality_report`: the quality report of an output. The text is a markdown summary with the
  overall score, the nine dimensions (score, the counts behind it, points it takes off the overall,
  and a one-sentence meaning of what each measures) and the findings counted by dimension and kind, with how many are listed; then the Legacy QA of
  the original (`legacyQa` in the JSON): how many of the recorded legacy cases pass (X of Y), for
  each failing case the exact differences (files, tables with rows missing or extra, return code)
  or why it did not run, the tables and files each case touches, and the files changed between the
  check that found a case different and the one that passed it. The Legacy QA is not part of the
  score. structuredContent is the same report as JSON. It states no verdict. Findings come one group at a time: set detail to
  full and give dimension, kind, limit and offset; a finding's location is path:line (open it with
  `get_output_file_content`) or project when no file holds it. Needs EDITOR.
- `get_output_git_status`: the git status of an output: origin, parent and child outputs, revision,
  the project's repository link, lastOperation (the project's newest push or sync), validation,
  `pullRequest` (number, url and state OPEN, MERGED, CLOSED or UNKNOWN of the pull request the
  output's push opened), and
  `repository`, the live check of whether the repository moved past the newest output (ahead TRUE,
  FALSE or UNKNOWN; UNKNOWN is never "up to date"). Without a link or without GitHub in this
  environment it answers a reason and no `repository`. After a sync the output you pushed is no
  longer the newest: call it to find the output that matches the commit you are looking at.
- `sync_output_from_git`: brings the linked repository into the project as a NEW output that
  continues the lineage (optional ref and rootPath); nothing is overwritten. Needs EDITOR. It
  returns an operationId: poll `get_output_git_status` until lastOperation with that id is
  SUCCEEDED, NO_CHANGE or FAILED. A new output gets a validation job.
- `push_output_to_git`: pushes the output to the linked repository as one commit on a new branch
  plus a pull request; the default branch is never touched, except that a repository with no base
  branch yet (a new empty one) first gets that branch with one empty initial commit. Needs EDITOR. Poll
  `get_output_git_status` the same way; the answer names the branch and the pull request.
- `validate_output`: builds and tests the output's delivered files, with no model; the result is
  the validation field of `get_output_git_status`. With review set to true it starts a REVIEW
  instead, which is paid and runs a Worker model (optional model alias): only start one when the
  user asked for it. Needs EDITOR.
- `delete_output`: permanently deletes an output. Needs EDITOR and confirm set to true, only after
  the user explicitly agrees.

## Models

Proposals and outputs are made by Workers. You choose a Worker only by its model alias (for
example ultraC or ultraT) and see only its level (high or medium). Never ask which model, vendor
or agent is behind an alias: ModernAIze does not disclose it. Omit the alias to use the default.

## Understand views

Read-only, available to any user with read access. Each reply carries status and enrichmentState:
show them as they are. "pending_enrichment" means the answer does not exist yet. Only wait for it
if enrichmentState is not FAILED; if it is FAILED, enrichment must be run again.

- `understand_briefing`: "what does this system do?", the executive overview and effort index.
- `understand_landscape`: regions of the system and their effort.
- `understand_search`: find constructs by text and type. Start here to obtain a ref.
- `understand_construct`: details of one construct, by ref.
- `understand_source`: the source lines behind a construct, by ref, with optional from and to
  (give both or neither).

## TIL tools

TIL snapshots have a phase (source, enriched or system-definition) and a version (default
latest). A proposal revision is a system-definition snapshot: read it with phase
system-definition and the revision version from `list_proposals`. Any other phase answers
PHASE_NOT_SUPPORTED.

Reading:

- `til_spec`: the TIL specification itself. Same for every project.
- `til_summary`: precomputed summaries of a project or a scope.
- `til_search`: substring search over the entity index.
- `til_find`: search by text, column, dataset read or written, kind or SQL presence.
- `til_get`: one construct (nodeKey), a path inside the document (path), or both; omit both to read the document root, system (a small depth gives an overview). Depth and paging controls.
- `til_slice`: a scoped slice or raw JSON path of a snapshot.
- `til_navigate`: one lineage step (callers, dependents, flowsContaining).
- `til_lineage`: lineage around a node, at construct or field level, upstream or downstream.
- `til_explain`: one construct with its evidence and neighbours.
- `til_provenance`: where a construct comes from, and through which proposal revisions it reached
  which outputs. For a proposal revision it also gives the delivery inventory; pass the exact
  locations you need as delivery items to get only those, with the header of the whole inventory.
- `til_diff`: compare two exact revisions.
- `til_assist`: focused explanation or suggested corrections on selected evidence.

Text that the enrichment authored (descriptions and intentions) is marked with its provenance.
When the provenance is "llm", say "the enrichment describes this as ..." and never present it as
a verified fact about the source system.

Editing a native system definition (needs EDITOR; checking needs USER):

- `til_create`: create a new system definition version from a complete TIL document.
- `til_check`: validate an exact revision, optionally with candidate changes, without writing.
- `til_apply_changes`: apply an ordered batch of changes to an exact revision, creating a new
  revision.

Always run `til_check` before `til_apply_changes`.

Reading a `til_check` answer:

- outstanding: everything the candidate still owes (failed schema or spec gate, every coherence
  error and warning, every original construct and operation nothing cites, every source_refs
  pointer that exists nowhere in the pinned source; each source construct and each operation of a
  source transform is cited by its own pointer). resolved is true only when it is empty. It is
  what to fix next, before `til_apply_changes`. summary counts every outstanding item by source,
  severity and kind; the list itself comes one page at a time (page.total and nextOffset say what
  remains; ask for the next page with outstanding.offset). Coherence findings appear only as
  counts, because each one is already an outstanding item.
- inherited: coherence warnings the original source already had on every construct of its own
  kind that the element cites. They are not outstanding; never clear them by inventing what the
  original system never had.
- advisories: run_flow targets and feeds values that the pinned source does not resolve to a single
  candidate (the candidates are listed when there are several). They never block and never change
  resolved; you get a count, a summary and the first items. A target or feeds value with exactly
  one candidate is outstanding instead, and its message ends with "suggested: <name>".
  Also listed here, with kind reexpressed_twice: one original construct that the revision defines
  twice under two names, by two constructs of the same kind with the same origin that declare
  neither two layers nor a split (cardinality 1:N). Keep one of them, or declare why they are
  two. When the revision pins one fraction of a split run, this item is outstanding instead.
- merge: present only when the revision pins one fraction of a split run. A preview of how the run
  will merge that fraction, assuming every other fraction returns its input unchanged: the merge
  status, the constructs it drops, the boundaries at risk and its diagnostics (or available false
  with the reason it cannot be computed). What that merge refuses of the fraction is in the
  outstanding list with the rest: an owned item its result does not cover, and a construct it
  returns in versions the merge cannot choose between. A construct the merge drops for its owner's
  version is listed in superseded and does not block. An item in boundaries at risk does not block
  either, but the run fails if another fraction keeps its declaration of that item. The preview
  cannot see what the other fractions will really return.
- The check does not prove semantic equivalence, and it never accepts latest or a shard or internal
  intermediate: always pass an exact revision.

## Context tools

Questions about generated code and its origin:

- `listProjects`: the generated outputs, each with the source project it came from.
- `whoIsThisFile`: the constructs and source references behind a generated file or model.
- `explainDecision`: where a construct sits in the proposal the output was generated from
  (architecture, layer, rationale). By model name it answers directly when a generated file
  implements one of the matching constructs; otherwise it returns candidates: call it again with
  the constructId of the one you want.
- `querySourceSemantics`: source semantics by construct id or name query.

## Rules for agents

- **Roles.** Reading needs a USER token. Changing things needs EDITOR. Deleting a project needs
  ADMIN. FORBIDDEN on a write tool is expected for a read-only user: tell the user which role is
  missing and stop, without trying workarounds.
- **Never retry blindly after a timeout.** `upload_source_files`, `upload_source_zip`,
  `generate_til`, `create_proposal` and `create_output` may have succeeded on the server even if
  the call timed out. Read the status first (the file listing, `get_proposal_status` or
  `list_outputs`) and compare with what you sent, or you may start a second paid run.
- **Paid runs need the user's go-ahead.** `create_proposal`, `create_output`, `retry_output` and
  `validate_output` with review set to true start Workers that cost money and take minutes. Start
  one only when the user asked for it.
- **Relay "your repository is ahead" and ask before syncing.** When `get_output_status`,
  `list_output_files`, `get_output_file_content`, `search_output_files`, `get_quality_report` or
  `get_output_git_status` answers with `repository` ahead TRUE and a message, tell the user that
  message in your own reply and ask whether to sync before you rely on those files. Call
  `sync_output_from_git` only after they agree: a sync creates a new output and starts a
  validation job. Ahead UNKNOWN means it could not be checked: say so, never call it up to date.
  Pushing needs the user's go-ahead as well.
- **Confirm before deleting or cancelling.** Ask the user, then pass confirm set to true.
- **Large replies.** If a reply is too large, the client saves it to a file. Read that file in
  parts, or ask for less with a narrower path, id, depth, offset or limit.
- **The token is a secret.** Never print it, echo it, write it to a file or commit it.
- **Report what the tools say.** Quote statuses and error codes as they are, and say so when
  something is not recorded rather than guessing.
