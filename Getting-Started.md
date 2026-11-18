# Getting Started

## Prerequisites

You need:

- Java 21
- The repository Gradle wrapper (currently Gradle 9.8.2; run `./gradlew`, not a system Gradle install)
- A Gmail OAuth client
- DeepInfra API access for the default summarization, classification, and dashboard reply generation

## 1. Configure Gmail accounts

Configure one or more Gmail accounts with:

```yaml
gmail:
  oauth:
    accounts: first@example.com,second@example.com
```

or:

```bash
export GMAIL_ACCOUNTS='first@example.com,second@example.com'
```

Use the account's primary Google email address, not a sending alias.

Also configure:

```bash
export GMAIL_CLIENT_ID='...'
export GMAIL_CLIENT_SECRET='...'
```

Each account is authorized separately. On first access, the application identifies which Gmail account needs consent.

OAuth credentials are stored under `tokens/` separately for each account and permission set.

## 2. Configure the default AI provider

Development and production use DeepInfra for summarization and classification. Set the API key before starting the application:

```bash
export DEEPINFRA_API_KEY=...
```

Ollama is optional and remains available for local summary comparisons; it is not required to run the application or its normal tests.

## 3. Run the development profile

The default profile is `dev`:

```bash
./gradlew bootRun
```

Development behavior:

- Background Gmail polling is disabled.
- Summarization and classification use DeepInfra.
- SQLite data is written to `data/job-search-dev.db`.
- Gmail labels are not modified by the development import action.
- Generated replies are stored locally instead of creating Gmail drafts.

Open:

```text
http://localhost:8080/
```

## 4. Import architect opportunities in development

The development dashboard has an explicit import action.

It:

- Examines recent inbox mail.
- Includes messages already labeled `Architect_Jobs`.
- Summarizes and classifies messages.
- Adds or enriches up to 10 architect opportunities per import.
- Copies only architect opportunities into the development database.
- Does not change Gmail labels.
- Does not enable background polling.

## 5. Run production

Production must be selected explicitly:

```bash
SPRING_PROFILES_ACTIVE=production ./gradlew bootRun
```

Production:

- Enables Gmail polling.
- Uses DeepInfra for summarization and classification.
- Persists to `data/job-search.db`.
- Creates Gmail drafts for generated replies.
- Never sends the drafts automatically.

For the production workflow with the same DeepInfra providers:

```bash
SPRING_PROFILES_ACTIVE=local-production ./gradlew bootRun
```
