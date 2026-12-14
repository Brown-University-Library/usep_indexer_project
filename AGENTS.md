# AGENTS.md — Repository Agent Instructions (Source of Truth)

This file defines the canonical coding directives for this repository.

Keep this `AGENTS.md` file at no more than 300 lines, counting blank lines and the final `---`. Shorten repeated guidance first. Preserve the project index, repository-specific instructions and shared conventions that contributors may lack in their global instructions.

If other instruction files exist (Copilot, IDE rules, contributor docs) and conflict with this file, follow this file and treat the others as stale.

## Table of contents

- [Project basics](#project-basics)
- [How to run code](#how-to-run-code)
- [Coding directives (Python)](#coding-directives-python)
- [Django architecture conventions](#django-architecture-conventions)
- [Front-end change guidance](#front-end-change-guidance)
- [Tests](#tests)
- [Change workflow expectations](#change-workflow-expectations)
- [Privacy and publication](#privacy-and-publication)
- [If instructions are missing or ambiguous](#if-instructions-are-missing-or-ambiguous)
- [Agent project index](#agent-project-index)

## Project basics

- Run commands from the repository root, which contains this file, `.git/`, `.gitignore` and `pyproject.toml`. It usually sits inside the outer “stuff” directory.
- Use Python 3.12 and `uv`. Check `pyproject.toml` for the required versions.

## How to run code

- Use `uv run ./path_to_script.py --help` for scripts and `uv run ./manage.py THE-COMMAND` for Django management commands. Do not invoke `python` directly.
- Run `uv run ./run_tests.py` for the full suite. See [Safe ways to verify changes](#safe-ways-to-verify-changes) for focused tests and commands that affect real data.
- For local type checking, run `uv sync --group local` and select the project's `.venv` interpreter. Keep `types-lxml` and `django-stubs` installed through this group so Pylance sees the actual development environment. Avoid temporary external stubs.

## Coding directives (Python)

### Type hints and imports

- Annotate functions and important variables for the Python version in `pyproject.toml`. Prefer built-in generics (`list[str]`, `dict[str, int]`) and PEP 604 unions (`str | None`). Avoid `typing` and `annotations` imports unless essential.

### Script structure and control flow

- In runnable modules, define `def main() -> None:` and call it from `if __name__ == '__main__':`. Let `main()` parse arguments and coordinate calls.
- Use top-level helpers. Do not nest function definitions. Rarely go deeper than three helper calls below `main()`.
- Prefer clear, explicit code with local variables and one final return.

### Settings

- Keep runtime settings in `config/settings.py` without importing a base settings file. Preserve the independent `config/settings_run_tests.py` for local tests and CI. Existing settings need no general refactor.
- Write fixed, non-secret values directly in settings. Load secrets and values that vary by environment from that environment's `.env`.
- Keep settings to dotenv loading and simple assignments. Read required values with `os.environ['FOO']` or `json.loads(os.environ['FOO_JSON'])` so missing keys raise `KeyError`. Put validation and other logic in helpers.
- Group related settings under short comments such as `## email settings`, with a blank line between groups. List Django settings first, then application settings, using these 50-character headers in order.

```python
## standard django settings ----------------------
## application settings --------------------------
```

### Logging

- Where possible, use the variable name, a comma and a space, then the value in double backticks, as in ```log.debug(f'branch_and_commit, ``{branch_and_commit}``')```.

### HTTP and networking

- Use `httpx` for HTTP calls. Only use another HTTP library if the repository already depends on it and the reason is documented.

### Docstrings and formatting

- Write present-tense docstrings with triple quotes on their own lines. End non-test function docstrings with `Called by: the_caller_function()` or `Called by: module.Class.the_caller_function()`. Start test docstrings with “Checks…”.
- Start section comments inside functions with `##`. Check `ruff.toml` for formatting rules including `max-line-length` and `quote-style`.

### Markdown formatting

- Let paragraphs wrap naturally. For more than three `##` headings, include a linked table of contents near the top.

## Django architecture conventions

- Always use function-based views. Do not use class-based views. Every route in `config/urls.py` must point to a function in `usep_indexer_app/views.py`. Every view must serve a route.
- Keep only endpoint functions in `views.py`. Parse and minimally validate inputs, call helpers, and return the appropriate HTML, JSON or redirect response. Import only the Django tools and application helpers needed.
- Put shared logic, integrations and other helpers in `usep_indexer_app/lib/`. Prefer pure functions that accept plain Python values. Pass the request object only when necessary.

## Front-end change guidance

- Prefer CSS, Python and Django templates. Use JavaScript only when required.

## Tests

- Use Django's test framework here and standard `unittest` for non-Django projects. Avoid pytest. Cover new behavior with a focused success case and at least one failure or edge case.

## Change workflow expectations

1. Read the surrounding code, follow existing conventions and make the smallest correct change. Start from the user's request. Local work requires no issue, template, label or prior discussion.
2. When implementing code changes, update tests and run `uv run ./run_tests.py`. If you cannot run them, still update the tests and report the command and blocker.
3. Preserve manual edits. Save plans, documents and code locally for review. Leave them uncommitted unless the user explicitly requests a commit.

### Issue-based work and review

- For authorized issue work, focus each issue on one outcome. Create a branch for its changes with the issue number and a short description. Include the branch in reports.
- Report changed files, checks performed and remaining work or review. Distinguish local, committed and pushed changes. Link relevant issues, commits and pull requests. Work ready for review still awaits the user's acceptance.

### GitHub attribution

- Identify Codex visibly on every GitHub post or text edit, including issues, pull requests, comments, reviews and discussions. Use accurate wording such as `Posted by Codex` or `Edited by Codex` regardless of the account name.
- Begin new issue bodies with `Created by Codex at the user's request.` on a separate line. Distinguish the user's words from Codex's proposals, summaries and reports.

### Issue bodies and user prompts

- Apply [Privacy and publication](#privacy-and-publication) first. Only reproduce a prompt explicitly supplied and authorized for publication. Mark any necessary omissions and explain redactions outside the quotation.
- When asked to use that prompt as the issue, put it in the body after attribution. Preserve its exact wording, spelling, punctuation, Markdown, links, paragraph breaks and order. Add no criteria or interpretation. Put authorized analysis in a separately attributed comment.
- When asked to draft an issue, use **Goal**, **Context** and **Tasks**. Specify whether the request is for advice, a plan, documentation or implementation. Include **Completion criteria** only when observable checks help.
- For issues and comments, use structured body arguments or a temporary file passed to `gh` with `--body-file`. Fetch the result and verify the text and attribution after posting or editing. Check supplied prompts against the original, allowing only marked redactions. Return the direct link.

### GitHub issue comments

- Only create issues or post comments when authorized. Local work grants no posting permission. A request to comment authorizes only the comment. Ongoing authorization to record work covers meaningful milestones within its scope.
- Read the issue, all comments and applicable `AGENTS.md` files first. Follow newer maintainer guidance if comments conflict. Check for an existing comment before retrying an uncertain post.
- Begin with `Codex response` and a type such as **answer**, **advice**, **proposal** or **implementation report**. Distinguish proposals from accepted decisions. Follow the reporting guidance above.
- When asked to post a prompt as a comment, use `Codex response — **prompt record**`. Apply [Privacy and publication](#privacy-and-publication) first. Identify the prompt as the user’s words from the local session. Quote only text supplied for publication in a Markdown blockquote. Mark required omissions. Keep explanations outside the quote.

### Commit authorization

- Create or amend commits through any tool only when the user explicitly requests it for those changes. Approval of work, a suggested message, planning, implementation, branching, reporting or an earlier commit request does not authorize committing new changes.
- Honor clear authorization without asking again. Otherwise finish the local work and report it as uncommitted and ready for review. Pushing, opening or merging a pull request and closing an issue require separate authorization.

### Issue closure

- Leave issues open for the user unless specifically asked to close an identified issue. This applies after review, tests, commits, pushes and merges, including when posting a comment.
- Use `Refs #123` or an ordinary issue URL. Avoid automatic closure through keywords such as `Closes`, `Fixes` or `Resolves`, links or automation. Before an authorized merge, check for unintended closure. Remove closing instructions if authorized, otherwise leave the merge pending.

### Commit messages

- After [commit authorization](#commit-authorization), group related files into focused commits. Use plain language and at most fifteen words. Complete “This commit…” with a present-tense verb such as “Adds”, “Implements” or “Updates”.

## Privacy and publication

- Apply these rules to public and private repositories, tracked files, agent notes, issues, comments, pull requests, commits and attachments. Permission to investigate does not authorize publication.
- Write fresh, minimal summaries. Never paste private conversations, raw logs, configuration, tracebacks or tool output. Exclude server names, hostnames, IP addresses, private URLs, credentials, tokens, personal details, cookies, session data and unreviewed browser material.
- Use relative paths or variables in documentation, examples and notes. Omit full local and server paths. Keep all server deployment documentation, including references to deployment caller scripts, outside READMEs.
- Keep sensitive notes out of tracked files. Discuss security findings privately. Describe only general improvements and safe checks in the repository. Omit known or suspected vulnerabilities, affected systems and exploitation details.
- Before each post or edit, review the exact title, text, examples, links, screenshots and attachments, including combinations of details. Prior publication grants no permission to repeat them.
- Proceed when authorized and clearly safe. If unsure, show sanitized wording privately, explain the uncertainty without sensitive values and wait for confirmation of that exact text. Never ask about sensitive material in a repository post.

## If instructions are missing or ambiguous

- State reasonable assumptions and proceed. Ask only when necessary. Never infer permission to commit or close issues.
- If blocked, explain what you tried, what you found and the next concrete step.

## Agent project index

Use this index to find the relevant code, then read it. Paths are relative to the repository root. The outer `.env` determines runtime locations.

### How the service works

- This synchronous Django 5.2 WSGI service accepts GitHub pushes, queues events on disk and indexes USEP TEI XML in Solr.
- The listener saves events before acknowledging queued work. The processor handles Git, file copying and Solr later. `/list_orphans/` prepares public files immediately before comparing IDs.
- There is intentionally no database. Do not add models, migrations, Django admin/auth/contenttypes, or database-backed sessions without an explicit architecture change. The only session use is the signed-cookie orphan-confirmation flow.
- See `README.md` for local setup, commands and endpoints. `REPORT__processing_and_indexing_flows.md` illustrates how the listener, processor and indexer work together.

### Find code by concern

Short paths starting with `lib/`, `management/`, `tests/` or `usep_indexer_app_templates/` are relative to `usep_indexer_app/`, as is `views.py`.

| Concern | Start here | Follow into |
| --- | --- | --- |
| URL, HTTP method, response, or protection | `config/urls.py`, `usep_indexer_app/views.py` | `lib/auth.py`, then the concern-specific module |
| Basic Auth | `usep_indexer_app/lib/auth.py` | `config/settings.py` for setting names |
| GitHub payload parsing | `usep_indexer_app/lib/payloads.py` | `views.handle_github_push()` and the sanitized test fixture |
| Durable queue schema and lifecycle | `usep_indexer_app/lib/spool.py` | `management/commands/process_spool.py`, `lib/processing_check_helper.py` |
| Technical-failure email | `management/commands/process_spool.py` | `config/settings.py` for `ADMINS` and mail settings, plus `tests/test_spool.py` |
| Data team email | `usep_indexer_app/lib/data_issue_email.py` | `indexer.py` records problems and `process_spool.py` collects them for one report. See `tests/test_data_issue_email.py`. |
| Git pull, `rsync`, and XInclude rewriting | `usep_indexer_app/lib/processor.py` | `lib/reindex.py` for the full workflow |
| Complete XML-to-Solr document construction | `usep_indexer_app/lib/indexer.py` | runtime XSL configured by `SOLR_XSL_PATH`. The source copy is normally under `../usep-data/resources/xsl/` |
| Solr HTTP requests and batching | `usep_indexer_app/lib/solr_client.py` | `indexer.py` and `reindex.py` share one client per run. See `orphans.py` for manual review. |
| Solr access verification, active-schema inspection, and version reporting | `usep_indexer_app/lib/solr_check.py` | `management/commands/check_solr.py`, `lib/solr_client.py`, and `tests/test_check_solr.py` |
| Bibliography inheritance | `usep_indexer_app/lib/bibliography.py` | runtime `resources/titles.xml` and direct local publication pointers in parsed inscription XML. This module has no Solr access. |
| Searchable transcription | `usep_indexer_app/lib/transcription.py` | Uses the parsed inscription and the XSL from `TRANSCRIPTION_PARSER_XSL_PATH`, compiled once per run. This module has no Solr access. |
| Indexing-XSL dependency discovery | `usep_indexer_app/lib/stylesheet_dependencies.py` | `processor.index_affecting_resources_changed()` and freshly copied configured stylesheets |
| Full rebuild and stale-ID removal | `usep_indexer_app/lib/reindex.py` | `processor.py`, `indexer.py`, `orphans.py` |
| Single inscription refresh | `management/commands/refresh_inscription.py` | `reindex.process_single_reindex()` and `tests/test_refresh_inscription.py` |
| XML checks | `usep_indexer_app/lib/xml_validation.py` | `validate_xml` checks a local file or URL. `validate_all_xml` checks the configured inscription tree. |
| Manual orphan listing/deletion | `usep_indexer_app/lib/orphans.py`, `views.py` | `lib/processor.py`, `lib/spool.py`, `usep_indexer_app_templates/orphan_list.html` |
| Processor health | `usep_indexer_app/lib/processing_check_helper.py` | `spool.get_processor_health()` |
| Public version metadata | `usep_indexer_app/lib/version_helper.py` | `.git/HEAD` and Django cache behavior |
| Tests and supported test entry point | `run_tests.py` | `usep_indexer_app/tests/` |
| Integrated local listener check | `check_web_listener.py` | `tests/test_check_web_listener.py` |
| Environment setting names | `config/example.env` | `config/settings.py`. Never copy values from a real outer `.env` |

### From a request to the index

1. `POST /` or a forced `GET`/`POST /force/` passes HTTP Basic Auth using `BASIC_AUTH_USERNAME` and `BASIC_AUTH_PASSWORD`, then `payloads.prepare_files_to_process()` collects added, modified, and removed paths across every commit in the JSON body.
2. `spool.write_event()` writes a strict schema-version-1 JSON document to `pending/` using a synchronized temporary file and atomic rename. `X-GitHub-Delivery` becomes `request_id`. When absent, the generated event UUID is used.
3. `uv run ./manage.py process_spool` takes a non-blocking `flock`, recovers files left in `processing/`, claims a batch and quarantines malformed events. It combines valid events, keeping the latest change to each path.
4. If any event requests a full rebuild, rebuild once for the entire batch. Otherwise, process the combined changes in one incremental run.
5. Both workflows run `git pull`, flatten the files with `rsync` and rewrite public XIncludes. A UTF-8 error produces a warning and other rewrites continue. Full rebuilds validate inscriptions while building documents. Explicit validation commands and orphan review still check source XML strictly.
6. Incremental indexing groups changed paths by basename across all three source directories. All three directories share the same filename and ID space. Update the Solr document from the winning file. Delete it only if no copy remains.
7. After copying resources, check `resources/titles.xml` and both indexing stylesheets. Follow imports and includes recursively from the new copies. If these files changed or their role is uncertain, rebuild Solr without another pull or copy. Publish unrelated display stylesheets without reindexing.
8. The base XSL produces each Solr `doc`. Replace `bib_ids`, fold normalized transcription into `text`, remove `transcription`, omit empty optional fields and preserve other fields. Validate transcription status and required fields before posting.
9. Record individual failures in `IndexingResources.document_failures`, log warnings and finish valid updates before raising `InscriptionProcessingError` for retry and email. Rebuild the configured core in place. See [Solr request pattern and performance](#solr-request-pattern-and-performance) for batching and deletion rules.
10. `GET /list_orphans/` clears any earlier confirmation state, takes the same non-blocking processor lock, pulls and validates current source XML, rebuilds the copied public data, and then compares public inscription filenames with one current Solr ID read. A busy lock returns 409. Preparation or comparison failures return 503. Successful responses store candidate IDs and the public data revision in the signed session.

### Queue lifecycle and behavior

- `SPOOL_ROOT_PATH` contains `pending/`, `processing/`, `completed/`, `failed/`, and `quarantine/`, plus `processor.lock` and `processor-status.json`. The app creates the lifecycle directories.
- Quarantine queue files with malformed JSON, missing or extra keys, unsupported versions or event types, or invalid UUIDs, timestamps or path lists. Valid events continue. Even an entirely quarantined batch can return `success` with a quarantine count.
- Every valid event in a failed batch records a failed attempt. Return it to `pending/` until it reaches `SPOOL_MAX_ATTEMPTS` (default 2, including the first attempt), then move it to `failed/`.
- After a crash, replay `processing/` before claiming pending files. Make retries safe. Retention uses the completed file’s modification time.
- A busy lock returns `locked` without claiming work. A failed run raises `CommandError`. Successful, locked and retry-only runs send no processor email.
- When any event exhausts its attempts, send the combined data report to editors for recognized findings and alert administrators via `mail_admins()` for technical failures. Mixed failures trigger both. The report exists only in memory, so later runs or mixed attempt counts can repeat findings. Technical failures alone never generate editor reports.
- Require `USEP_DATA_TEAM_EMAILS_JSON`, `USEP_DATA_TEAM_CC_EMAILS_JSON` and `USEP_DATA_TEAM_EMAIL_LABEL` at startup, before command error handling. An empty primary list disables editor mail even with CCs. Use `[]` for no copies. Administrators can join the CC list. Put the environment label in the subject. Send through the existing mail connection using `SERVER_EMAIL`.
- Include revision, counts, safe explanations and all affected filename IDs. Link to the winning source directory at the processed revision or state when unavailable. Keep raw errors and responses in logs or administrator reports. If a service fails on the last attempt, send collected findings with a partial-run notice. Log mail failures without changing retries or hiding the original error. Mail has no separate retry queue.
- Health is based on whether the last `running`/`success` timestamp is fresh enough. Backlog counts are reported, but a backlog by itself does not change `processing_active` to `processing_not_active`.
- Queue correctness assumes a durable local POSIX filesystem with atomic rename, directory synchronization, and `flock`. Revisit these assumptions before moving the queue to network or object storage.

### Source data and generated data

- `../usep-data/` is a separate Git clone containing TEI sources under `xml_inscriptions/`, Schematron, Oxygen Author support and `resources/` with `titles.xml` and XSL files. Edit it only when specifically requested.
- `../temp_unified_inscriptions_dir/` and `../webserved_data/` are generated at runtime. Do not treat local contents or counts as stable fixtures, and do not hand-edit them as a lasting fix.
- Flatten `xml_inscriptions/` in order. `bib_only` resets the temporary directory with `--delete`. Overlay `metadata_only`, then `transcribed`. The last copy of each basename wins. Mirror the result to `webserved_data/inscriptions` with `--delete`.
- Resources mirror directly from the data clone to `webserved_data/resources` with `--delete`. The runtime XSL and `titles.xml` settings should point into that copied resource tree.
- XInclude replacement is literal and limited to the three URLs in `processor.XINCLUDE_REPLACEMENTS`. It rewrites only the web-served inscription copies after flattening. The source clone and temporary flattened copies stay unchanged.

### Solr request pattern and performance

- `solr_client.SolrClient` uses one synchronous persistent `httpx.Client` per indexing run. All requests retain an explicit configurable timeout and `raise_for_status()` behavior.
- An ordinary one-inscription update performs zero Solr reads, one complete-document update, zero atomic enrichment updates, and zero explicit commit/visibility requests.
- `SOLR_COMMIT_WITHIN_MS` is carried on document and delete update commands and defaults to 500 milliseconds. `SOLR_INDEX_BATCH_SIZE` defaults to 100 and bounds full-rebuild document and deletion requests. Confirm these values against deployed Solr update-handler/autocommit behavior before changing them.
- A full rebuild attempts every local document before its first Solr request, selects IDs once, and posts valid documents in bounded batches. HTTP 400 batches are attempted individually. Stale-ID deletion uses bounded batches only when no inscription failed.
- The base and transcription XSL transformers, `titles.xml` graph, and HTTP connection are loaded once per incremental, single-refresh, or full-rebuild run.
- `uv run ./manage.py check_solr` sends one minimal ID query through `/select`, then posts the empty JSON delete list `{"delete": []}` through `/update`. It validates both Solr responses and leaves the indexed document set unchanged. The default mode deliberately does not require Schema API access.
- `check_solr --schema` is a separate read-only mode that prints only the active schema in JSON or Solr's `schema.xml` representation and requires its unique-key field to be `id`. Schema reads can require permission separate from ordinary query and update access.
- `check_solr --solr-version` and `--solr-version-all` are separate read-only modes that request the core-specific `/admin/system` endpoint. The first prints only `lucene.solr-spec-version`. The second prints the complete response as formatted JSON. Django's generic `--version` retains its normal behavior. System-information access can require another distinct permission.

### Failure handling and compatibility

- Set `graphic_name` to the first URL in the first nonblank `facsimile/surface/graphic/@url` in document order, splitting on whitespace. Omit the field when none exists. Do not fetch images. Public XML retains all images. Multiple images alone never trigger failure or email.
- Numeric `notBefore` and `notAfter` values are validated and written as plain integer strings in the Solr document. This removes surrounding whitespace, leading zeroes, and a leading plus sign without changing the year. Non-integer dates and reversed ranges still fail validation. Source XML and descriptive date fields are unchanged.
- Individual inscription parse, transformation, bibliography, transcription, and document-validation failures are warned about and retained while other documents are built and posted. Solr HTTP 400 document rejections are isolated. Full batches are retried individually when needed. After valid work finishes, `InscriptionProcessingError` fails the whole claimed queue batch so the existing retry and email behavior applies. Single-inscription refresh remains strict. Failures loading shared XSL/bibliography resources, Git, `rsync`, Solr service/connectivity, or deletions still propagate immediately.
- A local construction error leaves the previous Solr document intact. Public files, even malformed XML, have already been mirrored. Successful Solr updates remain in place if a later step fails.
- `ProcessResult.technical_failure` distinguishes technical problems from individual inscription errors. Unclassified inscription errors also require administrator review. Queue or setup failures that cannot record attempts alert administrators immediately. Recognized data issues alone never trigger an administrator alert, even if editor mail is disabled or fails. Abrupt termination prevents notification.
- Malformed GitHub JSON is intentionally acknowledged and queued as an incremental event with empty path lists. An empty-body request to `/` queues nothing, while `/force/` queues even without a body.
- Preserve the listener’s Basic Auth behavior over HTTPS. Review `lib/auth.py` and `tests/test_auth.py` before changing authentication.
- `/reindex_all/`, `/list_orphans/`, and `/orphan_handler/` use `remote_admin_auth_required` and the separate `REMOTE_ADMIN_AUTH` setting. Required `REMOTE_ADMIN_AUTH_JSON` supplies exactly two nonempty string fields, `username` and `password`. Parsing rejects control characters and a colon in the username without including credential values in errors. These admin routes use a separate Basic Auth realm and do not fall back to listener credentials. They remain state-changing GET flows. `/list_orphans/` pulls and republishes public data before review. Orphan deletion relies on that response putting all candidate IDs into a signed browser cookie.
- `/processing_check/` compares `REMOTE_ADDR` directly with `LEGIT_IPS` in `views.py` and `lib/processing_check_helper.py`. `/info/` and `/version/` provide public information. `/error_check/` returns 404 with `DEBUG=False`.
- Keep filesystem and Solr locations out of `/list_orphans/` HTML and JSON. Use the public data revision and a safe index label alongside the candidate IDs. Preserve the neutral fallback for unknown environments.
- The main settings module asserts that `../.env` exists during import and loads it with `override=True`. JSON-suffixed values must be valid JSON, required email/log/cache values must exist even when not central to a command, and the log directory must already exist. Prefer absolute configured paths because unresolved relative paths depend on the process working directory. Use `config/example.env` for configuration shape, never a real outer `.env`.
- `USE_TZ` is false for Django-facing times, while spool document timestamps are timezone-aware UTC and queue filenames are rendered in `settings.TIME_ZONE`.
- The version endpoint reads loose `.git/HEAD` and branch-ref files directly. A deployment without `.git`, with packed refs, or with a detached head can return fallback/detached metadata. Results are cached briefly.

### Safe ways to verify changes

- `uv run ./run_tests.py -v` uses `config.settings_run_tests` and requires no outer `.env`, database, Solr, data clone, Git pull, or `rsync`.
- Pass dotted Django test targets after `run_tests.py` for focused work, for example `uv run ./run_tests.py -v usep_indexer_app.tests.test_spool`.
- CI in `.github/workflows/ci_tests.yaml` runs `uv sync --locked --group ci_tests` and `uv run ./run_tests.py` on Ubuntu for pushes and pull requests targeting `main`.
- `uv run ./check_web_listener.py` starts a loopback WSGI server and uses a temporary queue by default. It checks rejected and accepted Basic Auth requests without invoking the processor or external services.
- `check_solr` contacts the configured core. [Check what each mode sends](#solr-request-pattern-and-performance) before running it. None pulls Git data, copies files, consumes events or takes the processor lock. Keep live responses private.
- `check_web_listener.py --use-real-directory` reads selected outer `.env` values, writes the configured log and leaves a real pending event. Use only when requested.
- Use `process_spool`, `refresh_inscription`, `/reindex_all/`, `/list_orphans/` and `/orphan_handler/` only with explicit authorization in a known-safe environment. They can queue or consume events, pull Git data, replace generated files with `rsync --delete` or change Solr.
- See `tests/test_views.py` and `test_auth.py` for endpoints and sessions, `test_helpers.py` and `test_indexing_*.py` for indexing, `test_spool.py` for retries, `test_data_issue_email.py` for reports and `test_settings.py` for configuration.

### Public-repository privacy boundary

- This repository is public. Follow [Privacy and publication](#privacy-and-publication). Never include real webhook payloads, IP allowlists, Solr responses, logs, queue events or status files.
- In the outer directory, `.env`, `backups/`, `logs/`, `spool_dir/`, and ad hoc payload/report files are local operational material. They may be inspected only when a task truly requires it and must not be copied into this repository or summarized with identifying values.
- `temp_unified_inscriptions_dir/` and `webserved_data/` are generated data trees and can be large. Describe their roles and configured setting names. Omit machine-specific contents.
- `config/example.env` and `config/settings_run_tests.py` contain placeholders/test-only values and are the safe sources for documenting configuration shape.

---
