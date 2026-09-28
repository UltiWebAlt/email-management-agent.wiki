# Testing and Validation

Normal verification does not require Gmail, Ollama, or DeepInfra credentials unless an opt-in live integration test is explicitly enabled.

## Standard verification

Run:

```bash
./gradlew check
```

The Gradle `check` lifecycle includes the project's unit tests, integration-test task, JaCoCo reporting, and configured static analysis.

This is the command used by normal CI.

## Gmail + Ollama live test

This test reads real Gmail messages and performs local Ollama analysis. It does not apply Gmail labels.

```bash
RUN_GMAIL_OLLAMA_INTEGRATION_TEST=true ./gradlew integrationTest   --tests com.ultiweb.jobs.svc.EmailTriageIntegrationTest
```

Requirements:

- Gmail OAuth configuration
- configured `GMAIL_ACCOUNTS`
- local Ollama
- configured Ollama model

## Gmail + DeepInfra live test

```bash
RUN_GMAIL_DEEPINFRA_INTEGRATION_TEST=true ./gradlew integrationTest   --tests com.ultiweb.jobs.svc.DeepInfraEmailTriageIntegrationTest   --rerun-tasks
```

Requirements:

- Gmail OAuth configuration
- local Ollama
- `DEEPINFRA_API_KEY`
- configured Gmail accounts

This test can analyze up to 50 recent emails per account. It logs bounded diagnostic information rather than complete email bodies.

## DeepInfra classification regression test

This test exercises the classifier against synthetic examples and does not require Gmail or Ollama.

```bash
RUN_DEEPINFRA_CLASSIFICATION_INTEGRATION_TEST=true ./gradlew integrationTest   --tests com.ultiweb.jobs.svc.ai.DeepInfraClassificationIntegrationTest   --rerun-tasks
```

It requires:

```bash
export DEEPINFRA_API_KEY='...'
```

The test checks the expected labels for the synthetic regression set. It does not measure real-world mailbox accuracy.

## OAuth during integration tests

Integration tests print an OAuth URL instead of opening a browser automatically.

1. Open the printed URL.
2. Sign in as the account named by the test.
3. Complete Google consent.
4. The localhost callback resumes the test automatically.

Cached credentials normally avoid repeating this process.

## Recommended use

Use `./gradlew check` for normal development and CI.

Run the live integration tests only when validating actual Gmail/model behavior because they depend on external services, local model availability, credentials, and potentially billable API calls.
