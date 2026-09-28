# Testing and Validation

## Normal checks

Run:

```bash
./gradlew check
```

Normal test execution disables real polling or uses mocks and in-memory SQLite.

## Gmail + Ollama integration test

```bash
RUN_GMAIL_OLLAMA_INTEGRATION_TEST=true ./gradlew integrationTest   --tests com.ultiweb.jobs.svc.EmailTriageIntegrationTest
```

This is explicitly opt-in and does not apply labels.

## Gmail + DeepInfra integration test

```bash
RUN_GMAIL_DEEPINFRA_INTEGRATION_TEST=true ./gradlew integrationTest   --tests com.ultiweb.jobs.svc.DeepInfraEmailTriageIntegrationTest   --rerun-tasks
```

Requirements:

- Running Ollama
- Configured `OLLAMA_MODEL`
- `GMAIL_CLIENT_ID`
- `GMAIL_CLIENT_SECRET`
- `DEEPINFRA_API_KEY`

`GMAIL_ACCOUNTS` chooses the Gmail accounts.

The test:

- Disables background polling.
- Uses virtual threads.
- Analyzes up to 50 latest emails per account.
- Makes one Ollama summary request per message.
- Makes one direct DeepInfra classification request per message.
- Logs a bounded subject, generated summary, and recommended label.
- Does not log the full body.
- Does not modify Gmail messages or labels.

## OAuth during integration tests

Integration tests print the OAuth URL instead of launching a desktop browser.

Open the URL manually, authenticate as the account shown, and complete consent.

The test waits for the localhost callback and resumes automatically. You do not need to press Enter.

Cached credentials skip this step.

## Synthetic DeepInfra classification regression

```bash
RUN_DEEPINFRA_CLASSIFICATION_INTEGRATION_TEST=true ./gradlew integrationTest   --tests com.ultiweb.jobs.svc.ai.DeepInfraClassificationIntegrationTest   --rerun-tasks
```

This test:

- Uses 27 synthetic regression summaries.
- Covers all twelve supported categories.
- Covers unmatched cases.
- Includes an embedded-instruction case.
- Requires only `DEEPINFRA_API_KEY`.
- Does not require Gmail.
- Does not require Ollama.
- Makes real DeepInfra requests.

This validates the regression set, not classification accuracy across an actual mailbox.

## Concurrency and retries

Email inference uses Java 21 virtual threads.

Default concurrency:

```text
OLLAMA_MAX_CONCURRENT_REQUESTS=2
DEEPINFRA_MAX_CONCURRENT_REQUESTS=8
```

Gmail writes remain serialized.

HTTP 429 and transient server failures receive at most two retries with exponential delays beginning at two seconds.

Other client errors are not retried.

A failed message remains eligible for a later poll.
