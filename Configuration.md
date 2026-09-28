# Configuration

The application is primarily configured through environment variables. Spring configuration files provide defaults.

## Gmail

| Variable | Default | Purpose |
| --- | --- | --- |
| `GMAIL_ACCOUNTS` | configured project default | Comma-separated primary Gmail addresses |
| `GMAIL_CLIENT_ID` | none | Google OAuth client ID |
| `GMAIL_CLIENT_SECRET` | none | Google OAuth client secret |
| `GMAIL_OAUTH_CALLBACK_PORT` | `8888` | Local OAuth callback port |
| `GMAIL_POLLING_ENABLED` | profile-dependent | Enables/disables background Gmail polling |
| `GMAIL_POLL_INTERVAL` | `PT5M` | Delay after each completed poll |
| `GMAIL_INITIAL_LOOKBACK_DAYS` | `14` | Initial Gmail catch-up window; valid range 1–365 |

Example:

```bash
export GMAIL_ACCOUNTS='first@example.com,second@example.com'
export GMAIL_CLIENT_ID='...'
export GMAIL_CLIENT_SECRET='...'
export GMAIL_POLL_INTERVAL='PT5M'
export GMAIL_INITIAL_LOOKBACK_DAYS='14'
```

## Ollama

| Variable | Default | Purpose |
| --- | --- | --- |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server |
| `OLLAMA_MODEL` | `llama3.2:3b` | Local chat model |
| `OLLAMA_MAX_CONCURRENT_REQUESTS` | `2` | Maximum concurrent local inference requests |

Example:

```bash
export OLLAMA_MODEL='llama3.2:3b'
export OLLAMA_MAX_CONCURRENT_REQUESTS='2'
```

## DeepInfra

Used by the `production` profile for classification.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DEEPINFRA_API_KEY` | none | DeepInfra API key |
| `DEEPINFRA_BASE_URL` | `https://api.deepinfra.com/v1/openai` | OpenAI-compatible endpoint |
| `DEEPINFRA_MODEL` | `meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo` | Classification model |
| `DEEPINFRA_MAX_CONCURRENT_REQUESTS` | `8` | Maximum concurrent DeepInfra requests |

The original email body is **not** sent directly to DeepInfra. Ollama generates a summary first; only that summary is sent for classification.

## Database

| Variable | Default | Purpose |
| --- | --- | --- |
| `JOB_SEARCH_DATABASE_URL` | `jdbc:sqlite:data/job-search.db` in production | SQLite JDBC URL |

Example:

```bash
export JOB_SEARCH_DATABASE_URL='jdbc:sqlite:/absolute/path/job-search.db'
```

Only `Architect_Jobs` messages are persisted.

## HTTP server

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERVER_PORT` | `8080` | Embedded web server port |

## Classification prompt

The default prompt is:

```text
src/main/resources/prompts/email-tag-system-prompt.txt
```

To use an external prompt:

```bash
export EMAIL_TAG_SYSTEM_PROMPT_LOCATION='file:/absolute/path/email-tag-system-prompt.txt'
```

The custom prompt must retain:

```text
{{SUPPORTED_LABELS}}
```

The application expands that placeholder from the `EmailTag` enum at startup.

## Gmail labels

The classifier currently recognizes:

- `Dev_Jobs`
- `Architect_Jobs`
- `Management_Jobs`
- `Misc_Jobs`
- `Tech_News_Publications`
- `General_News_Publications`
- `Promotions_Commercial`
- `Receipts`
- `Delivery_Notification`
- `Security_Alert`
- `Personal`
- `Social_Media`

A result of `NONE` means no convenience label is applied.

Internal workflow labels include `Email_Management_Processed` and `Architect_Jobs_Persisted`.
