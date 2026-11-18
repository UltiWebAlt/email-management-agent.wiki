# Configuration

## Gmail accounts

```bash
export GMAIL_ACCOUNTS='first@example.com,second@example.com'
export GMAIL_CLIENT_ID='...'
export GMAIL_CLIENT_SECRET='...'
```

Whitespace and duplicate account entries are normalized.

## Polling

```bash
export GMAIL_POLL_INTERVAL=PT5M
export GMAIL_POLLING_ENABLED=true
export GMAIL_INITIAL_LOOKBACK_DAYS=14
```

`GMAIL_INITIAL_LOOKBACK_DAYS` accepts 1 through 365.

Set:

```bash
export GMAIL_POLLING_ENABLED=false
```

to run only the web server.

## Optional Ollama summaries

```bash
export OLLAMA_BASE_URL='http://localhost:11434'
export OLLAMA_MODEL='llama3.2:3b'
export OLLAMA_MAX_CONCURRENT_REQUESTS=2
```

Ollama is an optional local provider for email summarization and is not required by the default profiles or tests. DeepInfra is the default for summaries and classification. HTML mail is converted to bounded plain text while preserving useful visible structure such as links, lists, image alternative text, and table relationships.

Scripts, styles, hidden elements, tracking query strings, attachments, and raw markup are excluded from summarization input.

## DeepInfra

```bash
export DEEPINFRA_API_KEY='...'
export DEEPINFRA_MODEL='meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo'
export DEEPINFRA_MAX_CONCURRENT_REQUESTS=8
```

Optional endpoint override:

```bash
export DEEPINFRA_BASE_URL='...'
```

With the default DeepInfra providers, the email content is sent to DeepInfra for summarization and only the resulting summary is sent to the classifier. When Ollama is selected for summaries, only its resulting summary is sent to DeepInfra for classification; the original body and metadata are not included in that classification request.

Dashboard reply generation uses the original stored email to produce a concise response.

## Web server

Default:

```text
8080
```

Override with:

```bash
export SERVER_PORT=8081
```

## SQLite

Production:

```text
data/job-search.db
```

Development:

```text
data/job-search-dev.db
```

Production can be overridden with:

```bash
export JOB_SEARCH_DATABASE_URL='jdbc:sqlite:/absolute/path/job-search.db'
```

SQLite uses WAL mode and a busy timeout.

## Classification prompt

Default prompt:

```text
src/main/resources/prompts/email-tag-system-prompt.txt
```

Override it with a Spring resource location:

```bash
export EMAIL_TAG_SYSTEM_PROMPT_LOCATION='file:/path/to/email-tag-prompt.txt'
```

The prompt must retain:

```text
{{SUPPORTED_LABELS}}
```

That placeholder is expanded from the `EmailTag` enum at startup.

## Supported labels

The exact supported Gmail labels are:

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

`NONE` means the message should not receive one of the supported convenience labels.
