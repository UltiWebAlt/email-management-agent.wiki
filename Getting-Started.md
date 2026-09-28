# Getting Started

This page covers the shortest path from a fresh checkout to a running application.

## Prerequisites

You need:

- Java 21
- the repository's Gradle wrapper
- Ollama
- Gmail OAuth client credentials
- DeepInfra API access if using the `production` profile

The Gradle build is configured to use a Java 21 toolchain.

## 1. Prepare Ollama

The default local model is:

```text
llama3.2:3b
```

Pull it before starting the application:

```bash
ollama pull llama3.2:3b
```

Ollama is expected at:

```text
http://localhost:11434
```

Override that with `OLLAMA_BASE_URL` if needed.

## 2. Configure Gmail OAuth

Set the OAuth client ID and secret:

```bash
export GMAIL_CLIENT_ID='your-client-id'
export GMAIL_CLIENT_SECRET='your-client-secret'
```

Configure one or more Gmail accounts:

```bash
export GMAIL_ACCOUNTS='first@example.com,second@example.com'
```

Use the **primary Google email address** for each account, not a sending alias.

On first access to an account, the application requests OAuth consent. Sign in as the exact account identified by the console.

OAuth credentials are cached beneath:

```text
tokens/
```

Each configured email address has separate stored credentials. The `tokens/` directory is ignored by Git and must remain private.

## 3. Start in development mode

The default Spring profile is `dev`, so this is sufficient:

```bash
./gradlew bootRun
```

Development mode is intentionally safe:

- Gmail polling is disabled.
- Inference uses Ollama.
- Data is stored in `data/job-search-dev.db`.

## 4. Start production

Production enables Gmail polling and uses DeepInfra for classification.

Set the DeepInfra API key:

```bash
export DEEPINFRA_API_KEY='your-api-key'
```

Then run:

```bash
SPRING_PROFILES_ACTIVE=production ./gradlew bootRun
```

Production stores architect-job data in:

```text
data/job-search.db
```

## 5. Run production fully locally

To enable production Gmail polling while keeping classification local:

```bash
SPRING_PROFILES_ACTIVE=local-production ./gradlew bootRun
```

This profile uses Ollama rather than DeepInfra for classification.

## 6. Open the dashboard

After startup:

```text
http://localhost:8080/
```

Stop the application with **Ctrl+C**.

## Next

See [Configuration](Configuration) for the complete set of commonly used environment variables.
