# Profiles and Operation

The Spring profile determines whether Gmail polling is active, which classifier is used, and which SQLite database is opened.

## Profile summary

| Profile | Gmail polling | Summarization | Classification | Database |
| --- | --- | --- | --- | --- |
| `dev` | Off | Ollama | Ollama | `data/job-search-dev.db` |
| `production` | On by default | Ollama | DeepInfra | `data/job-search.db` |
| `local-production` | On by default | Ollama | Ollama | `data/job-search.db` |
| `test` | Off | test configuration | test configuration | in-memory SQLite |

The default profile is `dev`.

## Development

```bash
./gradlew bootRun
```

Use this profile for local development when you do not want the application polling Gmail automatically.

## Production

```bash
SPRING_PROFILES_ACTIVE=production ./gradlew bootRun
```

Production requires a valid `DEEPINFRA_API_KEY`.

Processing flow:

```text
Gmail
  |
  v
HTML/text normalization
  |
  v
Ollama summarization
  |
  v
DeepInfra classification
  |
  +--> Gmail label
  |
  +--> Architect_Jobs -> SQLite
```

## Local production

```bash
SPRING_PROFILES_ACTIVE=local-production ./gradlew bootRun
```

This enables the real Gmail polling workflow while keeping both inference stages local.

## Polling behavior

On startup, the production workflow looks back over the configured initial window, which defaults to 14 days.

Messages already containing:

```text
Email_Management_Processed
```

are skipped.

After a message is successfully handled, that internal label is applied. This makes processing durable across application restarts.

If processing fails before the marker is written, the message remains eligible for a later retry.

Polling does not overlap. After a poll completes, the application waits for `GMAIL_POLL_INTERVAL` before beginning the next one.

To run the production application without polling Gmail:

```bash
GMAIL_POLLING_ENABLED=false SPRING_PROFILES_ACTIVE=production ./gradlew bootRun
```

That is useful when you only want the dashboard/web server.

## Architect-job persistence

Only messages labeled `Architect_Jobs` are stored in SQLite.

The application stores the source Gmail account and message ID, subject, sender, received time, classifier summary, and normalized visible email text.

The key:

```text
(source_account, source_message_id)
```

prevents duplicate persistence.

You can also manually apply `Architect_Jobs` in Gmail. The agent searches for matching messages that do not yet have `Architect_Jobs_Persisted`, stores them, and then applies the persistence marker.

Removing or changing Gmail labels later does not delete existing database records.

## Concurrency and retries

Inference uses Java 21 virtual threads.

Defaults:

- Ollama: 2 concurrent requests
- DeepInfra: 8 concurrent requests

DeepInfra HTTP 429 responses and transient server failures are retried with exponential backoff.

Gmail writes remain serialized even though inference can run concurrently.
