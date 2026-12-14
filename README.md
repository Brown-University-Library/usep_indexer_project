# USEP indexer project

## Brief overview

The USEP indexer keeps inscription pages and search results up to date. When editors change XML files in [usep-data](https://github.com/Brown-University-Library/usep-data), the indexer prepares copies for the website and updates Solr, the search engine behind USEP.

## More info

### Contents

- [Brief overview](#brief-overview)
- [More info](#more-info)
- [Local installation](#local-installation)
- [Usage](#usage)
- [Management commands](#management-commands)
- [Endpoints](#endpoints)
- [Retries and email reports](#retries-and-email-reports)
- [Tests](#tests)
- [Primary dependencies](#primary-dependencies)

### What happens after a GitHub push?

1. **The listener saves the request.** GitHub sends a notification called a webhook. The listener collects the paths added, changed or removed across all the commits in the push. It saves one JSON file in `pending/` and replies `received`. At this point the search results can still show the previous version.
2. **The processor prepares the files.** Each run of `process_spool` takes one batch of requests and combines the changes, keeping the latest change for each path. It pulls the latest data from GitHub, copies the resources and gathers the inscription files into one directory for the website.
3. **The indexer updates Solr.** Usually it updates just the inscriptions that changed. If an inscription moved between directories, it uses the copy that remains. If no copy remains, it removes the record from Solr.

The **spool** is the directory where requests wait for processing. The listener and processor run separately. If you're running the application locally, [run the processor](#process-waiting-requests) to put queued changes into effect.

This Django 5.2 application replaced the Flask `usep_gh_handler_app`. There's no application database to set up or migrate.

See the [processing and indexing diagrams](REPORT__processing_and_indexing_flows.md) for examples of individual changes, full rebuilds and recovery after an interruption.

### Which files does the website use?

The processor copies `resources/` and gathers the XML files from three directories under `xml_inscriptions/`. It copies `bib_only` first, then `metadata_only`, then `transcribed`. If the same filename appears more than once, the last copy wins. For example, a transcribed inscription takes precedence over a metadata-only copy.

In the website copies, the processor changes three XML references (XIncludes) to point to the local publication statement, taxonomies and bibliography. If it can't read a file as UTF-8, it logs a warning, leaves that copy unchanged and continues. The original XML in `usep-data` stays intact.

### What goes into a search record?

The indexer reads each inscription once. It uses the researchers' XSL stylesheets, which describe how to turn the XML into search fields. It checks that the record ID matches the filename without `.xml`, then prepares the record for Solr.

- **Bibliography.** The indexer follows references in `resources/titles.xml` to include related publications in `bib_ids`.
- **Transcription.** It adds the searchable transcription to `text`, removes the separate `transcription` field and checks that the inscription's status agrees with the presence of a transcription.
- **Images.** It puts the first nonempty image URL in `graphic_name` without downloading any images. All the image references remain in the XML for the inscription page.
- **Dates.** It writes `notBefore` and `notAfter` as integer years, including negative years. It flags invalid dates and ranges that end before they start.

The indexer keeps other fields from the base stylesheet, including fields added by researchers. It skips blank values in [certain optional fields](usep_indexer_app/lib/indexer.py). For a single inscription, it checks the complete record locally and sends it to Solr in one request without first reading the old record.

### When does the whole index change?

The processor rebuilds the whole index once for a batch if any of these conditions apply.

- Someone requested a full rebuild through `/reindex_all/`.
- A change affects `resources/titles.xml`, either indexing stylesheet or a local stylesheet they use, even through several levels of imports or includes.
- The processor can't tell whether a changed stylesheet affects indexing.

A change to a stylesheet used only for display updates the website files without triggering a rebuild.

For a full rebuild, the indexer tries to build every record locally before contacting Solr. It reads the existing IDs in one request (up to 100,000), then sends valid records in batches. It removes IDs with no matching XML file **only if every inscription succeeded**. It reuses the copied files, stylesheets, bibliography and Solr connection throughout the run.

## Local installation

### Install the application

You'll need Git, [uv](https://docs.astral.sh/uv/getting-started/installation/) 0.13.4 or later, and a system with Unix file locking (such as macOS or Linux). Start in the directory where you want to keep the project and its data.

```bash
mkdir usep_indexer_project_stuff
cd usep_indexer_project_stuff
git clone https://github.com/Brown-University-Library/usep_indexer_project.git usep_indexer_project
cd usep_indexer_project
uv sync --locked --group local
```

`uv` selects Python according to [pyproject.toml](pyproject.toml) and installs the versions in [uv.lock](uv.lock). The `local` group includes type information for your editor.

### Try the tests and listener with sample data

You can run both commands below right away. The first runs the test suite. The second [checks the listener](#check-the-listener-separately) on your computer. You don't need a local configuration file, a copy of `usep-data` or access to Solr.

```bash
uv run ./run_tests.py -v
uv run ./check_web_listener.py
```

Run the remaining examples from `usep_indexer_project`, the directory containing `manage.py`. The prefix `../` points to the surrounding `usep_indexer_project_stuff` directory.

### Set up local files

```bash
mkdir -p ../logs ../cache_dir ../spool_dir
cp -n config/example.env ../.env
```

The copy command leaves an existing `../.env` alone. Compare it with [config/example.env](config/example.env) if you're updating an older setup. Django reads `../.env` when it starts. Values there take precedence over matching shell variables.

To process requests, you'll also need `rsync`, a local copy of the data and access to a Solr core (the search index for this collection). If you already have a data checkout, skip the clone step and set the path below accordingly.

```bash
git clone https://github.com/Brown-University-Library/usep-data.git ../usep-data
mkdir -p ../temp_unified_inscriptions_dir ../webserved_data
```

**Use dedicated directories and a Solr core intended for local testing.** The processor runs `git pull` in the data checkout. It uses `rsync --delete` to remove files that no longer belong in the temporary directory or the website's `inscriptions/` and `resources/` directories. A rebuild can also delete records in the selected Solr core. You can check the copied XML locally without running a separate web server for those files.

### Configure Django and the indexer

Edit `../.env`. The example below assumes you run commands from the directory containing `manage.py`. If you run from another directory, use absolute paths in your private settings.

```dotenv
LOG_PATH="../logs/usep_indexer.log"
SPOOL_ROOT_PATH="../spool_dir"
USEP_DATA_GIT_CLONED_DIR_PATH="../usep-data"
TEMP_UNIFIED_INSCRIPTIONS_DIR_PATH="../temp_unified_inscriptions_dir"
WEBSERVED_DATA_DIR_PATH="../webserved_data"
SOLR_XSL_PATH="../webserved_data/resources/xsl/USEp_to_Solr.xsl"
TRANSCRIPTION_PARSER_XSL_PATH="../webserved_data/resources/xsl/transcription_index_val.xsl"
```

The listener and processor create the queue subdirectories as needed. The log directory must already exist. Both stylesheets and `resources/titles.xml` appear in the website copy when the processor first copies the data.

Review the rest of the example file, including settings for features you won't use immediately. Django reads them together at startup.

- **Local access.** Replace `SECRET_KEY` and review `ALLOWED_HOSTS_JSON`, `CSRF_TRUSTED_ORIGINS_JSON` and `LEGIT_IPS_JSON`. For local HTTP development, use `DEBUG_JSON="true"` and `SESSION_COOKIE_SECURE_JSON="false"`.
- **Usernames and passwords.** Set `BASIC_AUTH_USERNAME` and `BASIC_AUTH_PASSWORD` for GitHub notifications and `/force/`. For administrative requests, set `REMOTE_ADMIN_AUTH_JSON` to a separate JSON object containing just `username` and `password`, both nonempty strings.
- **Queue.** Choose a local directory that survives restarts. Its filesystem needs to support atomic file replacement (so readers see only complete files) and `flock` (so two processors can't work at once). The listener and processor both need write access.
- **Solr.** Set `SOLR_URL` to the full URL of your test core. Check which core you're using even if you connect through a local tunnel. The default request timeout is 30 seconds (`SOLR_TIMEOUT_SECONDS`).
- **Email.** Review `ADMINS_JSON`, `SERVER_EMAIL`, `EMAIL_HOST` and `EMAIL_PORT`. Set all three [data team email settings](#who-gets-email) even if you want to turn those reports off.
- **Other settings.** Review the cache, static files, log level and `README_URL`. Keep local settings and logs outside the repository.

If the listener and processor use different accounts, make sure new queue files belong to a group they share. The application sets new files to `0664` so the owner and group can both update them. Existing permissions stay unchanged.

Check that Django can load your settings. This command doesn't contact Solr.

```bash
uv run ./manage.py check
```

## Usage

### Build a local index

From the directory containing `manage.py`, check your [Solr connection](#check-solr-access). If both checks pass, start the listener.

```bash
uv run ./manage.py check_solr
uv run ./manage.py runserver
```

Open `/reindex_all/` at the local address printed by `runserver`. Sign in with the username and password from `REMOTE_ADMIN_AUTH_JSON`. A successful response means the request is waiting in the queue.

If you prefer the command line, you can make the same request with `curl` in a second terminal. Skip this step if you already used the browser. In your shell, set `LISTENER_URL` to the local address without the trailing slash and `ADMIN_USER` to the administrative username. `curl` prompts for the password.

```bash
curl --fail --user "$ADMIN_USER" "$LISTENER_URL/reindex_all/"
```

Leave `runserver` running. In a second terminal, run the processor from the directory containing `manage.py`.

```bash
uv run ./manage.py process_spool
```

Check the summary for `status` and `processed`. Each run handles one batch, which may include other requests already waiting. If earlier requests fill the batch, run the command again to reach yours.

### Check the listener separately

```bash
uv run ./check_web_listener.py
```

This starts a temporary web server on your computer and sends two requests using [a sample GitHub push](usep_indexer_app/tests/fixtures/github_push_2026_07_11.json). It checks that the listener rejects incorrect credentials, accepts the valid request and writes exactly one matching event. You'll see the log messages and a success message. The script stops the server and removes the temporary queue.

To use your own sample, pass its filename with `--payload`. Replace `../sample-push.json` with your file's path. Relative paths start in the project directory.

```bash
uv run ./check_web_listener.py --payload ../sample-push.json
```

**To leave a request in your configured queue**, use the following option.

```bash
uv run ./check_web_listener.py --use-real-directory
```

You can combine this with `--payload`. The script reads `SPOOL_ROOT_PATH`, `LOG_PATH` and `LOG_LEVEL` from `../.env`, writes to your log and leaves a file in `pending/`. It still uses test credentials. Neither mode runs Git, copies the data or contacts Solr. A later `process_spool` run can act on that request.

## Management commands

Run `uv run ./manage.py help` to list the available commands. The five below belong to the indexer. Run them from the directory containing `manage.py`.

### Check Solr access

```bash
uv run ./manage.py check_solr
```

This sends a small query to `/select` and an empty delete list to `/update`. It reports the document count and whether Solr accepted the update. No documents change. These checks tell you whether you can query and update the core. They don't test whether Solr will accept every field in an inscription.

The following alternatives read information from Solr without sending an update. They may need additional permissions.

```bash
uv run ./manage.py check_solr --schema
uv run ./manage.py check_solr --schema --schema-format=schema.xml
uv run ./manage.py check_solr --solr-version
uv run ./manage.py check_solr --solr-version-all
```

- `--schema` shows the active field definitions as JSON by default. Use `--schema-format` with `--schema` to select `json` or `schema.xml`. Both print the schema and then report an error if the unique key isn't `id`.
- `--solr-version` shows the Solr release number. `--solr-version-all` shows the full response from `/admin/system` as JSON. Django's `--version` reports the Django version.

Choose one of the three information options at a time. **If you redirect the output to a file**, remember that `manage.py` normally prints the Python and Django versions first. Remove those lines before reading the file as JSON or XML. Keep the output private.

### Process waiting requests

```bash
uv run ./manage.py process_spool
```

The processor picks up unfinished requests from `processing/` first, then fills the batch from `pending/`. `SPOOL_BATCH_SIZE` defaults to 100 requests. If another update holds the lock, the command reports `locked` and leaves the queue alone.

The summary starts with the local time and message level, followed by JSON. **The counts refer to requests.** One processed request can represent thousands of inscriptions. A failed run returns a nonzero exit status. See [retries and email reports](#retries-and-email-reports) for what happens next.

`SOLR_INDEX_BATCH_SIZE` sets a separate limit for Solr requests. By default the indexer sends up to 100 records at a time during a full rebuild, or up to 100 IDs at a time for deletion.

The indexer asks Solr to commit each update or deletion within 500 milliseconds by default (`SOLR_COMMIT_WITHIN_MS`). It includes this request as `commitWithin` with the changes. Solr controls when they appear in search results.

### Refresh one inscription

```bash
uv run ./manage.py refresh_inscription KY.Lou.SAM.L.1929.17.567A-D
```

Use the inscription ID without a directory or `.xml` extension. This command **pulls and copies the full set of files**, then builds and sends just the selected record to Solr. It runs immediately, without reading or adding queued requests. It reports an error if another update holds the lock, the inscription is missing or the record can't be built or sent. Correct the problem and run the command again.

### Check XML files

```bash
uv run ./manage.py validate_xml usep_indexer_app/tests/fixtures/indexing/transcribed.xml
uv run ./manage.py validate_all_xml
```

`validate_xml` reads one file and reports whether the XML is well formed. You can also pass an HTTP or HTTPS URL in place of the filename. In that case it downloads the XML for the check.

`validate_all_xml` checks every XML file under `xml_inscriptions/` in your configured data checkout. It reports totals and lists files it couldn't parse. Both commands check XML syntax only. They don't pull changes, edit files or update Solr. A file can pass this check and still have missing or inconsistent data that prevents indexing.

## Endpoints

The listener and administrative pages use separate usernames and passwords with HTTP Basic Auth. Some GET requests change data, so check the action before opening a URL.

| Path | Method | Access | What happens |
| --- | --- | --- | --- |
| `/` | GET, POST | Listener | Saves a request when the body contains data. An empty request queues nothing. |
| `/force/` | GET, POST | Listener | Saves a request even with an empty body. The processor will refresh the files. This alone doesn't request a full rebuild. |
| `/reindex_all/` | GET | Administrator | Queues a full rebuild for the processor. |
| `/list_orphans/` | GET | Administrator | Refreshes files immediately and lists Solr records with no matching XML. Add `?format=json` for JSON. |
| `/orphan_handler/` | GET | Administrator | Deletes the listed Solr records if you choose **Yes** on the review page. |
| `/processing_check/` | GET | Addresses in `LEGIT_IPS_JSON` | Reports recent processor activity and queue counts. |
| `/info/` | GET | Public | Returns the current date and time and the configured README link. |
| `/version/` | GET, HEAD | Public | GET returns the Git branch and commit when available. HEAD returns just the headers. |
| `/error_check/` | GET | Public | Raises a test exception in debug mode and returns 404 otherwise. |

### Review records with no matching XML

An **orphan** is a Solr record whose ID no longer matches a copied inscription filename. Opening `/list_orphans/` clears the previous list and tries to reserve the processor lock. If it succeeds, the application pulls the latest data, checks every source inscription for valid XML syntax and refreshes the website files. It then compares filenames with Solr IDs and shows the data revision used for the comparison.

- If the page returns **409**, another update is running. Try again when it finishes.
- If it returns **503**, preparation or comparison failed. Check the application log, correct the problem and reopen the page. Neither error leaves an earlier list ready for deletion.
- If the page lists records, review them in the same browser session. A signed cookie holds the list. **Yes** asks Solr to delete every listed record. **No** leaves them alone. If one deletion fails, the application tries the remaining IDs. Any successful deletions remain in effect. Check the log and refresh the list before trying again.

### Check processor activity

`/processing_check/` returns JSON. Look at `response.result` first. A recent `running` or `success` result gives `processing_active`. Otherwise you'll see `processing_not_active`. The time limit is `SPOOL_HEALTH_MAX_AGE_SECONDS`, which defaults to 300 seconds. An active processor can still have requests waiting.

| Fields | Meaning |
| --- | --- |
| `request.timestamp`, `request.url` | Local request time and URL |
| `response.processor_status`, `response.last_started_at`, `response.last_finished_at` | Latest recorded state and run times in UTC, when available |
| `response.pending_count`, `response.processing_count`, `response.failed_count`, `response.quarantine_count` | Files currently in each queue directory |
| `response.oldest_pending_age_seconds` | Age of the oldest pending file, or `null` if none are waiting |
| `response.info`, `response.timetaken` | README link and time taken to prepare the response |

## Retries and email reports

### What if only some records succeed?

If the indexer can't build a record, it logs the problem and continues with the others. If Solr rejects a group of records with HTTP 400, the indexer tries them individually. After it finishes the valid records, it reports the batch as failed if any inscription failed. A problem with Git, copying files, shared resources, the Solr connection or a deletion can stop the run immediately.

A failed local build leaves that inscription's previous Solr record in place. Its website XML may already have changed because copying happens first. Successful updates remain in place even if a later step fails.

### What happens to the queue?

- **Success.** Requests move to `completed/`. The processor removes older completed files after `SPOOL_COMPLETED_RETENTION_DAYS` (default 30 days).
- **Failure.** A processing error counts as one attempt for every valid request in the batch. Requests with attempts left return to `pending/`. Fix the cause and run `process_spool` again. It may repeat updates that already succeeded.
- **Attempt limit reached.** `SPOOL_MAX_ATTEMPTS` defaults to two attempts in total. Requests that reach the limit move to `failed/`. The processor won't retry those files automatically. After correcting the cause, request a new update for the affected data.
- **Unreadable or invalid event format.** The processor sets malformed queue documents aside in `quarantine/` and continues with valid ones. Check `quarantined` even when the run reports `success`.

### Who gets email?

Django requires all three data team settings in `../.env`. To disable these reports locally, use the following values.

```dotenv
USEP_DATA_TEAM_EMAILS_JSON='[]'
USEP_DATA_TEAM_CC_EMAILS_JSON='[]'
USEP_DATA_TEAM_EMAIL_LABEL="Development"
```

To enable reports, put recipient addresses in the first JSON list. The second list is for copies. A CC list alone won't enable mail. The label identifies the environment in the subject. Missing settings stop Django at startup, before the processor can send an alert.

Successful runs and runs that only schedule retries send no processor email. Once any request reaches its attempt limit, the processor reports problems for the combined batch.

- **Data team.** The report groups recognized inscription problems, gives counts and lists affected IDs with links to the source XML at the revision used, when available. It leaves out raw errors and server details. If processing stopped early, the report identifies the partial results. Administrators can join the CC list to receive these reports.
- **Administrators.** Django's `ADMINS` receive technical errors and problems the indexer can't classify. If both kinds of problem occur, both reports can go out. A queue failure that prevents recording attempts can trigger an immediate alert. The alert points to the application log and queue directories. Check the log even if the counts are zero. A queue error can occur after Solr has accepted updates.

Reports are assembled in memory. A later batch can report an unresolved problem again. If sending mail fails, the processor logs that failure and keeps the original indexing result. It doesn't retry email separately.

## Tests

From the directory containing `manage.py`, use the first command to run all tests or the second to run just the queue tests.

```bash
uv run ./run_tests.py -v
uv run ./run_tests.py -v usep_indexer_app.tests.test_spool
```

The tests use [separate Django settings](config/settings_run_tests.py), sample XML and simulated Solr responses. They check the records the indexer sends and how many requests it makes. They don't use your `../.env`, a data checkout or a live Solr core.

## Primary dependencies

The indexer uses four packages directly. You'll find them under `[project].dependencies` in [pyproject.toml](pyproject.toml).

| Package | What the indexer uses it for |
| --- | --- |
| Django | Routes incoming requests to [views](usep_indexer_app/views.py), runs [management commands](usep_indexer_app/management/commands/) and sends email. |
| httpx | Sends [Solr requests](usep_indexer_app/lib/solr_client.py) and reads [XML from URLs](usep_indexer_app/lib/xml_validation.py). |
| lxml | Parses inscription XML and applies XSL stylesheets to build [search records](usep_indexer_app/lib/indexer.py) and [transcriptions](usep_indexer_app/lib/transcription.py). |
| python-dotenv | Reads `../.env` for [Django settings](config/settings.py) and the [listener check](check_web_listener.py) when it uses the configured queue. |

For editor type checks, the `local` group adds `django-stubs` and `types-lxml`. [uv.lock](uv.lock) records exact versions, including packages that Django and httpx need, such as `sqlparse` and `httpcore`. The entries in `constraint-dependencies` limit versions without installing anything by themselves. The queue uses files and needs neither Redis nor RQ.

---
