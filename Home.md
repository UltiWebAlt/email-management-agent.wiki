# Email Management Agent

The Email Management Agent monitors configured Gmail accounts, summarizes email locally with Ollama, classifies messages, applies Gmail labels, and stores architect-job opportunities in SQLite for viewing in the local dashboard.

## Recommended starting point

If this is your first run:

1. Read [Getting Started](Getting-Started).
2. Configure the required environment variables in [Configuration](Configuration).
3. Choose the runtime mode in [Profiles and Operation](Profiles-and-Operation).
4. Use [Testing and Validation](Testing-and-Validation) when changing the application or model configuration.

## What the application does

For each configured Gmail account, the production workflow:

1. Finds messages that have not already been processed.
2. Converts HTML email into normalized visible text.
3. Sends the email content to local Ollama for summarization.
4. Sends only the generated summary to the configured classifier.
5. Applies the matching Gmail label.
6. Applies the internal `Email_Management_Processed` label so the message is not repeatedly analyzed.
7. Persists messages classified as `Architect_Jobs` to SQLite.
8. Makes persisted architect-job data available through the local dashboard.

Production uses **Ollama for summarization** and **DeepInfra for classification**. The `local-production` profile keeps both stages local with Ollama.

## Dashboard

When the application is running, open:

```text
http://localhost:8080/
```

The dashboard provides persisted architect-job metrics, searchable opportunities, recent ingestion activity, and on-demand email details.

Set `SERVER_PORT` to use a different HTTP port.

## Documentation

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Profiles and Operation](Profiles-and-Operation)
- [Testing and Validation](Testing-and-Validation)

> Credentials and OAuth tokens must not be committed to Git.
