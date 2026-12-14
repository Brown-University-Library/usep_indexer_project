# How USEP updates inscription pages and search results

Suppose a researcher adds a transcription to an inscription's XML file and pushes the change to GitHub. How does USEP display the transcription on the inscription page and make its words searchable?

## Table of contents

- [Where the website gets its data](#where-the-website-gets-its-data)
- [What happens after a GitHub push?](#what-happens-after-a-github-push)
- [How does a full rebuild work?](#how-does-a-full-rebuild-work)
- [How do I refresh one inscription?](#how-do-i-refresh-one-inscription)
- [Which changes to shared files require a full rebuild?](#which-changes-to-shared-files-require-a-full-rebuild)
- [What if an inscription moves, gets a new name or disappears?](#what-if-an-inscription-moves-gets-a-new-name-or-disappears)
- [What happens if processing stops or fails?](#what-happens-if-processing-stops-or-fails)
- [Who gets email after a failure?](#who-gets-email-after-a-failure)
- [How do I review Solr records with no matching XML?](#how-do-i-review-solr-records-with-no-matching-xml)
- [Where to find the code](#where-to-find-the-code)

## Where the website gets its data

**Overview**

Both the inscription page and the search record start with the same XML file. The processor copies the inscription files from `usep-data` to the website, along with the bibliography and the XSL stylesheets in `resources/`.

When a reader opens the inscription page, their browser uses a display stylesheet to show the transcription alongside the other details in the XML file.

The indexer uses a different set of stylesheets to turn that same XML into a search record. It sends the record to Solr, the search engine behind USEP. A reader can then find the inscription by searching for a word in the transcription. Solr also supplies the lists of inscriptions for each collection and publication.

```text
Inscription XML and resources in usep-data
            |
            v
Copy the resources and gather the inscription files in one folder
            |
            v
Update the links to the copied publication statement,
taxonomies and bibliography in the website XML
            |
            v
Website files under webserved_data/
    inscriptions/ holds the XML and resources/ holds the shared files
            |
            +--> The browser applies the display stylesheets
            |            |
            |            +--> Inscription XML --> Inscription page
            |            |
            |            +--> titles.xml ------> Bibliography
            |
            +--> The indexer builds and checks one record per inscription
                         |
                         v
                 Send the records to Solr
                         |
                         +--> Search results
                         +--> Inscriptions in a collection
                         +--> Inscriptions listed for a publication
```

## What happens after a GitHub push?

**Overview**

When the researcher pushes the updated XML file, GitHub tells the USEP [listener](README.md#endpoints) which files changed. The listener saves that list as a request in the queue and replies `received` to GitHub.

The [`process_spool` command](README.md#process-waiting-requests) runs on a schedule. It takes a lock so that only one process can update the website files at a time. The processor then combines a batch of waiting requests, pulls the latest files from `usep-data` and refreshes the website's copies of all the inscriptions.

In this example, just one inscription changed. The indexer builds and checks a new search record for that inscription, then sends it to Solr. The processor marks the request as complete.

```text
A researcher pushes the XML file with the new transcription to GitHub
            |
            v
GitHub sends the notification to POST /
            |
            v
The listener checks the credentials and lists the paths added,
changed or removed across all commits in the push
            |
            v
Save one request in pending/
            |
            +--> Can't save it --> Return HTTP 503 to GitHub
            |
            v
Reply "received" to GitHub
            |
            |    Later, process_spool starts
            v
Is another update using the processor lock?
            |
            +-- Yes --> Leave the requests for a later run
            |
            +-- No
                 |
                 v
Take the lock to prevent overlapping updates
Read one batch of requests
                 |
                 v
Check the request files and combine the valid requests,
keeping the latest change for each path
                 |
                 v
Pull the latest usep-data, copy the files and update the links
                 |
                 +--> The browser can now display the transcription
                 |
                 v
Build and check a record for each changed inscription
                 |
                 v
Send each valid record to Solr in a separate request
                 |
                 v
Did the whole batch succeed?
                 |
                 +-- Yes --> Move the valid requests to completed/
                 |
                 +-- No ---> Record the failure and check for retries
```

## How does a full rebuild work?

**Overview**

Suppose an administrator wants to update the search records for every inscription. Opening `/reindex_all/` puts a request in the queue. When the processor picks it up, it refreshes the website files and starts one rebuild covering all the changes in that batch.

The indexer builds and checks a record for each inscription, then asks Solr which IDs it already has. It sends the new records to Solr in groups of up to 100 by default. As Solr updates the existing index, readers can start finding the new information.

Once every inscription has been indexed successfully, the indexer removes Solr records that no longer have a matching XML file. The processor then marks the requests in the batch as complete.

```text
An administrator requests a rebuild with GET /reindex_all/
            |
            v
Save a full_reindex request in pending/
            |
            +--> Can't save it --> Return HTTP 503
            |
            v
Reply "pull and reindex initiated"
            |
            |    Later, process_spool starts
            v
Try to take the processor lock
            |
            +--> Busy --> Leave the request for a later run
            |
            v
When the batch includes a valid full_reindex request,
rebuild the index once for the whole batch
            |
            v
Pull usep-data, copy the files and update the links
            |
            v
Load both indexing stylesheets and titles.xml
            |
            v
Try to build and check every inscription record locally
Keep a list of any that fail and continue with the others
            |
            v
Ask Solr for existing IDs in one request (up to 100,000 IDs)
            |
            v
Send valid records to Solr in groups
If Solr rejects a group with HTTP 400, try its records one at a time
            |
            v
Did any inscription fail to build or did Solr reject one?
            |
            +-- Yes --> Skip deletions and report the failed batch
            |
            +-- No
                 |
                 v
Delete Solr IDs with no matching XML in the website copy
                 |
                 v
Once the deletions succeed, move the valid requests to completed/
```

## How do I refresh one inscription?

**Overview**

To update one inscription's search record right away, run `uv run ./manage.py refresh_inscription INSCRIPTION_ID` from the directory containing `manage.py`. Use just the inscription ID, without a path or `.xml` extension.

The command pulls the latest data and refreshes **all the website files**. It then finds the XML file for the ID you supplied, builds and checks **one search record**, and sends it to Solr. You see the result in your terminal. The command leaves the queue alone.

```text
Run refresh_inscription with one ID
            |
            v
Try to take the processor lock
            |
            +--> Busy --> Stop before pulling or copying anything
            |
            v
Check the ID
            |
            +--> Invalid --> Report the error and stop
            |
            v
Pull usep-data, copy all the files and update the links
            |
            v
Look for INSCRIPTION_ID.xml in the copied inscriptions folder
            |
            +--> Missing --> Report the error and leave Solr unchanged
            |
            v
Build one record with the publication IDs and searchable transcription
Check the ID, dates and transcription status
            |
            +--> Any of these steps fails --> Leave Solr unchanged
            |
            v
Send the complete record to Solr in one request
            |
            +--> Request fails --> Report the error and stop
            |
            v
Report success in the terminal
```

## Which changes to shared files require a full rebuild?

**Overview**

Many inscriptions can cite the same publication. When a researcher edits the bibliography in `resources/titles.xml`, the processor copies the revised bibliography to the website and starts a [full rebuild](#how-does-a-full-rebuild-work). The indexer uses the new bibliography to work out which publications belong in each inscription's search record.

The processor also checks the two indexing stylesheets and follows their references to other local files. A change to any of these files triggers a full rebuild.

For example, if a stylesheet changes how the indexer prepares transcriptions for search, the indexer applies the new instructions to every inscription. If the only change is to a stylesheet used for display, the browser can show the new layout as soon as the processor copies the file. Solr needs no update.

```text
GitHub reports a change under resources/
            |
            v
The listener queues the request
            |
            v
The processor pulls usep-data and refreshes the website files
            |
            v
Did resources/titles.xml change?
            |
            +-- Yes --> Rebuild the whole index
            |
            +-- No
                 |
                 v
Start with the two indexing stylesheets and follow the local
files they import or include, even through several levels
                 |
                 +--> Can't finish checking the references
                 |            |
                 |            v
                 |    Did any .xsl or .xslt file change?
                 |            |
                 |            +-- Yes --> Rebuild the whole index
                 |            +-- No ---> Finish without contacting Solr
                 |
                 v
Did either stylesheet or any of those imported or included files change?
                 |
                 +-- Yes --> Rebuild the whole index
                 +-- No ---> Finish without contacting Solr
```

## What if an inscription moves, gets a new name or disappears?

**Overview**

The indexer uses the filename to identify an inscription. Suppose a researcher finishes transcribing inscription `A` and moves `A.xml` from `metadata_only/` to `transcribed/`. GitHub reports a removal and an addition. The indexer finds `A.xml` in the refreshed website files and updates the existing record for `A` with the transcription.

Renaming the file to `B.xml` gives the indexer two IDs to check. It sends the record for `B` to Solr and removes `A` if no copy of `A.xml` remains in any of the three folders.

The same rule applies when a researcher deletes a file. If a copy remains in another folder, the indexer uses that copy to update the record. Once the last copy is gone, the indexer removes the record from Solr.

```text
The processor reads the changes GitHub reported in the queued requests
            |
            v
The processor pulls usep-data and copies the inscription folders
into one directory in this order
            |
            v
   bib_only --> metadata_only --> transcribed
   For matching filenames, the last copy wins
            |
            v
Check each changed XML filename once, even if several paths mention it
            |
            v
Does that filename exist in the new website copy?
            |
            +-- Yes --> Put the file on the list of records to update
            |
            +-- No ---> Put its ID on the list of records to delete

After checking all the filenames
            |
            v
Build and check all the records on the update list
            |
            v
Send each valid record to Solr in a separate request
            |
            v
Delete the IDs on the deletion list in groups
            |
            v
Report any individual inscription failures for the batch
```

## What happens if processing stops or fails?

**Overview**

The listener saves each request as a file in `pending/`. The processor moves the file to `processing/` when it starts work and to `completed/` when the update succeeds. If a run stops abruptly, the next run picks up the files left in `processing/` first.

When the processor records a failure, it counts one attempt for each valid request in the batch. By default, it returns a request to `pending/` after the first failure and moves it to `failed/` after the second. A retry uses the latest files from `usep-data`. For requests in `failed/`, correct the problem and request a new update.

**What can readers see while they wait for a retry?**

The website keeps the files already copied, and Solr keeps the updates it accepted. If the indexer couldn't build a new record for the inscription, its page can show the transcription while Solr still uses the earlier record. The indexer continues with the other inscriptions.

When processing individual changes, the indexer can still remove a record whose XML file is gone even if a different inscription failed. A [full rebuild](#how-does-a-full-rebuild-work) skips all deletions if any inscription fails. See the [README](README.md#retries-and-email-reports) for retry settings and details about which errors stop a run.

```text
Start process_spool and try to take the processor lock
            |
            +--> Busy --> Report "locked" and leave the queue alone
            |
            v
Start with unfinished requests in processing/
Fill the remaining space in the batch from pending/
            |
            v
Check each request file
            |
            +--> Invalid --> Move it to quarantine/ and check the rest
            |
            v
Are there any valid requests?
            |
            +-- No --> Finish without pulling data or contacting Solr
            |
            +-- Yes
                 |
                 v
Combine the valid requests and process them together
                 |
                 +--> Success --> Move the valid requests to completed/
                 |
                 +--> Interrupted --> Pick up unfinished work next time
                 |
                 +--> Processing error
                            |
                            v
                   Count one failed attempt for each valid request
                            |
                            v
                   Has this request reached its attempt limit?
                            |
                            +-- No ---> Return it to pending/
                            +-- Yes --> Move it to failed/
```

## Who gets email after a failure?

**Overview**

By default, the processor tries a failed request a second time before sending email. If the retry succeeds, no one gets an email. When any request runs out of attempts, the processor checks the whole batch to decide whom to notify.

The [data team](README.md#who-gets-email) receives reports about problems in the inscription files when those emails are enabled. For example, a report about an invalid date includes the inscription ID and a link to the XML when available. Administrators receive a separate alert for technical problems, such as a lost connection to Solr, or errors the indexer can't identify.

If a queue error prevents the processor from recording attempts, it can alert administrators immediately. If the process stops abruptly, it may have no chance to record an attempt or send email.

```text
The processor records a failed attempt for each valid request
            |
            v
Did at least one request reach its limit?
            |
            +-- No ---> No email this time
            |
            +-- Yes
                 |
                 v
Check the whole batch for both kinds of problems
                 |
                 +--> Recognized inscription problems
                 |            |
                 |            v
                 |    Email the data team if recipients are configured
                 |    Include affected IDs and source links when available
                 |
                 +--> Technical failures or errors the indexer
                      could not classify
                              |
                              v
                      Send an alert to administrators
```

## How do I review Solr records with no matching XML?

**Overview**

Open [`/list_orphans/`](README.md#review-records-with-no-matching-xml) to see which Solr records no longer have a matching XML file. USEP calls these records **orphans**. A successful [full rebuild](#how-does-a-full-rebuild-work) removes them automatically, but you can also review and remove them between rebuilds.

The application pulls the latest data, checks the XML and refreshes the website files. It compares the copied filenames with the IDs in Solr, then shows you the unmatched IDs and the version of `usep-data` it checked. Reviewing the list leaves Solr unchanged.

Choose **Yes** to ask Solr to delete every record on the list or **No** to keep them all. The application uses the list you reviewed without checking again, so reopen the page if the data changes while you're reviewing it.

```text
An administrator opens /list_orphans/
            |
            v
Clear any earlier list saved for this browser session
            |
            v
Try to take the processor lock
            |
            +--> Busy --> Return HTTP 409 with no list to confirm
            |
            v
Prepare the list, stopping if any step fails
  1. Pull the latest usep-data
  2. Check every source inscription for valid XML syntax
  3. Copy the resources and inscriptions and update the links
  4. Compare the copied filenames (without .xml) with Solr IDs
            |
            +--> Error --> Return HTTP 503 with no list to confirm
            |
            v
Save the IDs found only in Solr and the data revision
Release the lock when the list is ready for review
            |
            +--> No orphans found --> Finish
            |
            v
Review the listed IDs and choose Yes or No
            |
            v
/orphan_handler/ receives the choice
            |
            +-- No ---> Keep all the Solr records
            |
            +-- Yes --> Try to delete each saved ID, one at a time
                              |
                              v
                        Continue if a deletion fails
                        Report whether all deletions succeeded
```

## Where to find the code

| What you want to check | Files to read |
| --- | --- |
| Which requests the listener accepts and what it saves | [urls.py](config/urls.py), [views.py](usep_indexer_app/views.py), [auth.py](usep_indexer_app/lib/auth.py), [payloads.py](usep_indexer_app/lib/payloads.py) |
| How the processor selects requests, prevents overlapping updates and retries work | [spool.py](usep_indexer_app/lib/spool.py), [process_spool.py](usep_indexer_app/management/commands/process_spool.py) |
| How files get copied and which changes trigger a full rebuild | [processor.py](usep_indexer_app/lib/processor.py), [stylesheet_dependencies.py](usep_indexer_app/lib/stylesheet_dependencies.py) |
| How the indexer builds and checks each Solr record | [indexer.py](usep_indexer_app/lib/indexer.py), [bibliography.py](usep_indexer_app/lib/bibliography.py), [transcription.py](usep_indexer_app/lib/transcription.py) |
| How to rebuild the index or refresh one inscription | [reindex.py](usep_indexer_app/lib/reindex.py), [refresh_inscription.py](usep_indexer_app/management/commands/refresh_inscription.py) |
| What the indexer sends to Solr | [solr_client.py](usep_indexer_app/lib/solr_client.py) |
| How the processor decides whom to email | [process_spool.py](usep_indexer_app/management/commands/process_spool.py), [data_issue_email.py](usep_indexer_app/lib/data_issue_email.py) |
| How the review page checks for orphans and handles confirmation | [views.py](usep_indexer_app/views.py), [orphans.py](usep_indexer_app/lib/orphans.py), [orphan_list.html](usep_indexer_app/usep_indexer_app_templates/orphan_list.html) |
