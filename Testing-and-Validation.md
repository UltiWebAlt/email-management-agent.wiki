# Testing and Validation

## Normal checks

Use Java 21 and the checked-in Gradle wrapper (currently Gradle 9.8.2):

```bash
./gradlew clean check --stacktrace
```

The GitHub Build workflow runs this check after setting up Temurin 21. Normal test execution disables real polling or uses mocks and in-memory SQLite. The Gradle version is set in `gradle/wrapper/gradle-wrapper.properties`.

## Live Gmail + DeepInfra integration tests

These tests are opt-in, use DeepInfra for summarization and classification, and do not modify Gmail labels.

Run the concise triage test:

```bash
RUN_GMAIL_DEEPINFRA_INTEGRATION_TEST=true ./gradlew integrationTest --tests com.ultiweb.jobs.svc.EmailTriageIntegrationTest --rerun-tasks
```

For bounded per-message logs to review summaries and recommended labels, run:

```bash
RUN_GMAIL_DEEPINFRA_INTEGRATION_TEST=true ./gradlew integrationTest --tests com.ultiweb.jobs.svc.DeepInfraEmailTriageIntegrationTest --rerun-tasks
```

Requirements:

- `GMAIL_CLIENT_ID`
- `GMAIL_CLIENT_SECRET`
- `DEEPINFRA_API_KEY`

`GMAIL_ACCOUNTS` optionally selects the accounts. The test disables background polling and analyzes up to 50 recent messages per account. The detailed test requires at least one message and a nonblank summary. It does not log full email bodies or modify messages or labels.

A running Ollama server is not required. DeepInfra is the default summarization and classification provider; Ollama remains available as an optional local summarization provider.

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

## Local SonarQube analysis from GitHub Actions

The `Local SonarQube` workflow runs on pushes to `develop` and can also be started manually from **Actions → Local SonarQube → Run workflow** on `develop`. It runs `clean check`, connects the GitHub-hosted runner to the tailnet, submits analysis to the local SonarQube server through Caddy, and waits for the quality gate. Community Build has one analysis slot per project; this workflow analyzes `develop` only, not `main` or pull requests.

Configure these under the GitHub repository **Settings → Secrets and variables → Actions**:

- Repository secrets: `SONAR_TOKEN` (project analysis token from the local SonarQube server), `TS_OAUTH_CLIENT_ID`, and `TS_OAUTH_SECRET` (the Tailscale OAuth client credentials).
- Repository variable: `SONAR_HOST_URL` = `https://sonar.ultiweb.com`.

The Tailscale OAuth client must have **Auth Keys → Write** access and be assigned the `tag:sonarqube-ci` tag. The tailnet access policy must allow that tag to reach the Caddy proxy on TCP port 443. This uses OAuth client credentials; no audience or GitHub federated identity is needed.

Start a run manually on `develop` after configuring the credentials, then confirm the analysis and quality gate on the local SonarQube server.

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
