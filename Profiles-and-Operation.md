# Profiles and Operation

## Profile overview

| Profile | Polling | Summarization | Classification | Database | Gmail drafts |
|---|---|---|---|---|---|
| `dev` | Disabled | DeepInfra | DeepInfra | `data/job-search-dev.db` | No |
| `production` | Enabled | DeepInfra | DeepInfra | `data/job-search.db` | Yes |
| `local-production` | Production workflow | DeepInfra | DeepInfra | Production DB behavior | Production workflow |
| `test` | Disabled | Test/in-memory behavior | Test behavior | In-memory SQLite | No |

The lower-level provider profiles can select inference providers without enabling production behavior. DeepInfra is the default for summaries and classification; the explicit `ollama` profile is available for local summary comparisons.

## Production polling lifecycle

On startup, the background job checks inbox messages from the last 14 days by default that do not have the internal:

```text
Email_Management_Processed
```

label.

For each eligible message, the application:

1. Extracts normalized visible email text.
2. Summarizes the message with DeepInfra by default (or with an explicitly selected summary provider).
3. Classifies the summary with DeepInfra by default.
4. Applies a supported Gmail label when appropriate.
5. Applies `Email_Management_Processed`.

If processing fails before the processed marker is applied, the message remains eligible for retry.

The polling job starts immediately and then waits five minutes after each completed poll before starting another. Polls do not overlap.

## Architect job persistence

Only `Architect_Jobs` messages are persisted to SQLite.

Stored records retain:

- Source Gmail account
- Gmail message ID
- Subject
- Sender
- Received time
- Classifier summary
- Complete normalized visible email text

The composite key:

```text
(source_account, source_message_id)
```

prevents duplicates.

## Manually labeled architect jobs

If you manually apply:

```text
Architect_Jobs
```

in Gmail, the application also considers the message for persistence regardless of age or an earlier AI classification.

Messages without the internal:

```text
Architect_Jobs_Persisted
```

marker are summarized and persisted if necessary, after which persistence and processed markers are applied.

## Dashboard workflow

Open:

```text
http://localhost:8080/
```

The dashboard:

- Loads persisted architect opportunities.
- Defaults to newest-first ordering.
- Supports sorting by oldest first or title/company.
- Shows inferred job information.
- Renders stored email HTML inside a sandboxed frame.

When you select opportunities and choose **Save selections & prepare replies**, all unsaved selection changes from visited pages are submitted together.

Generated response text is saved to the `responses` table.

### Production

The application creates a Gmail draft and records its Gmail draft ID and status.

It does **not** send the message.

### Development

The response is stored in:

```text
data/job-search-dev.db
```

No Gmail draft is created.

## Development import

The development dashboard includes an explicit import action that:

- Scans recent inbox messages.
- Includes messages already labeled `Architect_Jobs`.
- Summarizes and classifies them.
- Adds or enriches up to 10 architect opportunities per import.
- Imports only architect opportunities.
- Does not change Gmail labels.
- Leaves polling disabled.
