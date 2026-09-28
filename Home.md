# Email Management Agent Wiki

This wiki documents how to configure, run, test, and operate the Email Management Agent.

## What the application does

The application:

- Connects to one or more Gmail accounts.
- Summarizes email locally with Ollama.
- Classifies summaries into supported Gmail labels.
- Persists `Architect_Jobs` opportunities to SQLite.
- Provides a web dashboard for reviewing architect opportunities.
- Generates concise recruiter/job replies.
- Creates Gmail drafts in production, but never sends them automatically.
- Supports a safe `dev` profile for local development without background Gmail polling.

## Main documentation

- [[Getting Started|Getting-Started]]
- [[Configuration]]
- [[Profiles and Operation|Profiles-and-Operation]]
- [[Testing and Validation|Testing-and-Validation]]

## Dashboard

Start the application and open:

```text
http://localhost:8080/
```

The dashboard loads persisted architect opportunities. You can select opportunities and use **Save selections & prepare replies** to generate responses.

In production, generated replies are saved and corresponding Gmail drafts are created. In development, generated replies are stored only in the development SQLite database.

## Safety characteristics

- The application does not automatically send generated replies.
- Gmail processing uses durable marker labels to avoid repeat inference.
- The development profile disables polling by default.
- Credentials and OAuth tokens stay outside source control.
