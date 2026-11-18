# Email Management Agent Wiki

Email Management Agent reduces the work of managing a busy Gmail inbox, with a particular focus on finding and responding to IT architect job opportunities. It helps you spend less time sorting email, extracting job details, and writing initial responses, so you can focus on evaluating worthwhile opportunities.

The application summarizes and categorizes messages across multiple Gmail accounts, applies useful labels, and collects architect job opportunities into a local dashboard. General inbox organization supports this job-search workflow by separating recruitment messages from newsletters, promotions, receipts, and other mail.

## How it helps

1. Summarize incoming email and classify it into a supported category.
2. Apply Gmail labels and save architect opportunities with their source email and job details.
3. Review opportunities in the dashboard and select those worth pursuing.
4. Generate recruiter replies and prepare Gmail drafts for your review. The job-response workflow does not send messages automatically.

The pages below explain how to configure, run, test, and operate the application.

## What the application does

The application:

- Connects to one or more Gmail accounts.
- Summarizes and classifies email with DeepInfra by default; Ollama is available as an optional local summarization provider.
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
