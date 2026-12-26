# AI Lead Automation with n8n

An AI-powered lead management and automation system built with **n8n, PostgreSQL, Docker, and LLM integration**.

The system automates the initial sales process, from capturing website leads to qualification, CRM management, and personalized email follow-ups.

## Overview

The workflow handles the typical tasks a sales team performs after receiving a new lead:

1. **Capture:** Receives website form submissions through a webhook, validates the input, and filters out bots.
2. **Qualify:** Uses an LLM to score and categorize leads as hot, warm, cold, or spam. A rule-based fallback handles cases where AI is unavailable or fails.
3. **Manage:** Stores leads, scores, owners, statuses, and activity history in PostgreSQL.
4. **Follow up:** Sends personalized emails, alerts sales representatives about hot leads, and schedules follow-ups.
5. **Monitor:** Provides a CRM dashboard to monitor leads, pipeline statistics, and lead statuses.

Everything runs locally using Docker Compose. Mailpit captures outgoing emails for testing, so no real emails are sent by default.

## Architecture

```mermaid
flowchart LR
    form[Website Form] --> intake[Lead Intake Webhook]

    subgraph n8n [n8n Automation]
        intake --> classify{AI Available?}
        classify -->|Yes| llm[LLM Classification]
        classify -->|No / Error| rules[Rule-Based Scoring]
        llm --> save[(Save Lead)]
        rules --> save

        save --> route{Lead Category}
        route -->|Hot| alert[Alert Sales Rep]
        route -->|Hot / Warm / Cold| reply[Send First Reply]
        route -->|Spam| stop[Stop Outreach]

        scheduler[Follow-up Scheduler] --> followup[Send Follow-up]
        actions[Book / Unsubscribe Actions]
        board[CRM Dashboard]
    end

    save --- db[(PostgreSQL CRM)]
    followup --- db
    actions --- db
    board --- db

    reply --> mail[Mailpit Inbox]
    alert --> mail
    followup --> mail
```

## Tech Stack

| Component | Technology |
|---|---|
| Workflow automation | n8n |
| Backend automation | n8n workflows and JavaScript |
| Database | PostgreSQL |
| AI integration | OpenAI-compatible LLM APIs |
| Local infrastructure | Docker Compose |
| Email testing | Mailpit |
| CRM interface | HTML, CSS, JavaScript |
| Version control | Git and GitHub |

## Features

### 1. Automated Lead Capture

- Receives leads through an HTTP webhook.
- Validates and normalizes submitted information.
- Filters bot submissions and invalid inputs.
- Detects duplicate leads.
- Supports optional webhook-secret authentication.

### 2. AI-Powered Lead Qualification

- Classifies leads into hot, warm, cold, or spam.
- Generates a lead score and short summary.
- Uses an OpenAI-compatible LLM endpoint.
- Falls back to rule-based scoring when AI is unavailable.
- Assigns sales representatives to qualified leads.

### 3. PostgreSQL CRM

- Stores lead information, scores, owners, and statuses.
- Maintains a lead activity log.
- Tracks follow-up schedules and email sequence progress.
- Prevents duplicate submissions from creating duplicate outreach.

### 4. Automated Email Follow-ups

- Sends a personalized first response.
- Alerts sales representatives about hot leads.
- Schedules follow-up emails based on lead category.
- Retries failed email deliveries.
- Stops follow-ups when a lead books a meeting or unsubscribes.

### 5. CRM Dashboard

A redesigned, responsive CRM interface for monitoring and managing the lead pipeline.

Dashboard functionality includes:

- Pipeline KPI cards and lead statistics.
- Lead information displayed in a structured table.
- Search functionality.
- Filtering by lead category and status.
- Sortable table columns.
- Refresh functionality.
- Empty-state handling when no leads or matching results are available.
- Responsive layout for desktop and mobile screens.

## Demo Scenarios

| Lead scenario | Expected result |
|---|---|
| Operations head requests a demo and pricing | Hot lead, sales alert, personalized reply, follow-ups |
| Small agency asks about integration | Warm lead, assigned representative, follow-ups |
| Student researching a thesis | Cold lead, gentle reply, slower follow-up sequence |
| Agency selling backlinks | Spam classification, no outreach |
| Bot submits a hidden honeypot field | Rejected as spam |
| Form submitted without an email | Rejected with HTTP 422 |
| Existing lead submits again | Duplicate detected and logged |

With `DEMO_FAST_FOLLOW_UPS=true` (the default), one sequence day is reduced to one minute for demonstration purposes. This lets you observe the email sequence in Mailpit without waiting several days.

## Quick Start

### Prerequisites

- Git
- Docker Desktop
- Docker Compose v2
- Windows users can use Git Bash or a compatible terminal.

### 1. Clone the repository

```bash
git clone https://github.com/Deepak-IITian07/ai-lead-automation-n8n.git
cd ai-lead-automation-n8n
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and configure the required settings.

At minimum, set `N8N_ENCRYPTION_KEY` to a long, random value. You can generate one using:

```bash
openssl rand -hex 24
```

Optionally configure an LLM API key to enable AI-based classification. Without one, the rule-based fallback remains available.

**Important:** Never commit your `.env` file or expose API keys and credentials publicly.

### 3. Start the application

```bash
docker compose up -d
```

On the first startup, the importer loads the n8n credentials and workflows.

Allow the containers a little time to initialize.

### 4. Access the application

| Service | URL |
|---|---|
| n8n Editor | [http://localhost:5678](http://localhost:5678) |
| Mailpit Inbox | [http://localhost:8025](http://localhost:8025) |
| CRM Dashboard | [http://localhost:5678/webhook/crm](http://localhost:5678/webhook/crm) |
| CRM Board Workflow Execution | [Open local execution](http://localhost:5678/workflow/crmBoardFlow0004/executions/175) |

The local execution link is an example execution from the development instance. It may not exist in a fresh installation.

The CRM database is available internally through the configured Docker services. The default host port is `5433`.

### 5. Send sample leads

Run the included script:

```bash
bash scripts/send-sample-leads.sh
```

The script submits sample leads covering different categories and scenarios.

Example response:

```json
{
  "ok": true,
  "leadId": "1",
  "category": "hot",
  "score": 100,
  "owner": "alex@northwind.test",
  "classifiedBy": "rules"
}
```

Check the results in the Mailpit inbox and CRM dashboard.

To inspect database records:

```bash
bash scripts/show-crm.sh
```

### 6. Submit a custom lead

You can also test the intake webhook using `curl`:

```bash
curl -X POST http://localhost:5678/webhook/lead \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Ana Silva",
    "email": "ana@acme-freight.com",
    "company": "Acme Freight",
    "message": "Can we see a demo next week?"
  }'
```

The webhook also supports standard HTML form submissions.

## Workflow Details

The project contains four main n8n workflows.

### 1. Lead Intake & Qualification

**Endpoint:** `POST /webhook/lead`

- Validates and normalizes submitted lead information.
- Checks for existing leads and handles resubmissions.
- Calls an OpenAI-compatible LLM for classification when configured.
- Validates the AI response before using it.
- Uses rule-based scoring as a fallback.
- Saves lead information and activity history in PostgreSQL.
- Routes qualified leads to personalized emails and sales alerts.
- Rejects spam leads from further outreach.

### 2. Follow-up Scheduler

**Schedule:** Every minute.

- Identifies leads whose next follow-up is due.
- Uses PostgreSQL row locking to prevent duplicate processing.
- Generates personalized follow-up emails.
- Tracks successful email deliveries.
- Retries failed deliveries.
- Updates lead status and schedules the next follow-up.

### 3. Lead Actions — Booking & Unsubscribe

**Endpoint:** `GET /webhook/lead-action`

Supports two actions:

- **Book a call:** Updates the lead status to `meeting_requested`, notifies the owner, and redirects to the configured booking URL.
- **Unsubscribe:** Stops future follow-up emails.

Confirmation pages prevent email security scanners from accidentally triggering these actions.

### 4. CRM Board

**Endpoint:** `GET /webhook/crm`

Provides a responsive CRM dashboard connected to PostgreSQL.

The dashboard displays lead information and pipeline statistics, with search, filtering, sorting, and refresh functionality.

An optional `CRM_BOARD_TOKEN` can be configured to protect access to the dashboard.

## Lead Lifecycle

```mermaid
stateDiagram-v2
    [*] --> new: Form received
    new --> disqualified: Spam
    new --> contacted: First email
    new --> nurturing: Cold lead email
    contacted --> contacted: Follow-up sent
    nurturing --> nurturing: Follow-up sent
    contacted --> meeting_requested: Books a call
    nurturing --> meeting_requested: Books a call
    contacted --> unsubscribed: Unsubscribes
    nurturing --> unsubscribed: Unsubscribes
    contacted --> no_response: Sequence finished
    nurturing --> no_response: Sequence finished
    new --> undeliverable: Failed deliveries
    contacted --> undeliverable: Failed deliveries
    nurturing --> undeliverable: Failed deliveries
    no_response --> meeting_requested: Books later
```

## Email Sequences

Email content and timing are stored in the `sequence_steps` table in `db/init.sql`.

| Lead category | First email | Second email | Third email |
|---|---|---|---|
| Hot | Immediately | After 1 day | After 3 days |
| Warm | Immediately | After 3 days | After 7 days |
| Cold | Immediately | After 7 days | After 21 days |

For demonstration, `DEMO_FAST_FOLLOW_UPS=true` reduces one sequence day to one minute.

## Configuration

Application settings are managed through environment variables in `.env`.

| Variable | Purpose |
|---|---|
| `N8N_ENCRYPTION_KEY` | Required key for n8n credential encryption |
| `LLM_API_KEY` | Enables AI-based lead classification |
| `LLM_BASE_URL` | OpenAI-compatible API endpoint |
| `LLM_MODEL` | Model used for classification |
| `COMPANY_NAME` | Company name used in prompts and emails |
| `COMPANY_DESCRIPTION` | Company description |
| `SENDER_NAME` | Sender name in emails |
| `SENDER_EMAIL` | Sender email address |
| `SALES_REPS` | Comma-separated list of sales representatives |
| `BOOKING_URL` | Destination for booking links |
| `DEMO_FAST_FOLLOW_UPS` | Enables accelerated demo follow-ups |
| `PUBLIC_BASE_URL` | Base URL used in generated email links |
| `LEAD_WEBHOOK_SECRET` | Optional authentication for the intake webhook |
| `CRM_BOARD_TOKEN` | Optional CRM dashboard access token |
| `CRM_DB_PASSWORD` | PostgreSQL CRM password |

For local Ollama integration, configure the LLM endpoint and model in `.env` according to your installed Ollama model.

## Design Decisions

- **AI is optional:** The system remains functional with rule-based classification when an LLM is unavailable.
- **Database as the source of truth:** Lead statuses, activities, and follow-up schedules are stored in PostgreSQL.
- **Reliable follow-ups:** Database locking and retry handling help prevent duplicate processing and recover from failures.
- **Duplicate protection:** Existing leads are identified before additional outreach.
- **Safer email actions:** Booking and unsubscribe actions require confirmation.
- **Minimal data sent to AI:** The classification process avoids sending full email addresses and phone numbers to the model.
- **Local-first development:** Docker Compose provides a reproducible environment for running and testing the complete application.

## Project Structure

```text
.
├── db/
│   └── init.sql
├── docs/
│   └── architecture.md
├── n8n/
│   ├── workflows/
│   │   ├── 01-lead-intake.json
│   │   ├── 02-follow-up-scheduler.json
│   │   ├── 03-lead-actions.json
│   │   └── 04-crm-board.json
│   ├── credentials.template.json
│   └── import.sh
├── scripts/
│   ├── send-sample-leads.sh
│   └── show-crm.sh
├── .env.example
├── .gitattributes
├── .gitignore
├── docker-compose.yml
├── LICENSE
└── README.md
```

## Troubleshooting

| Problem | Possible solution |
|---|---|
| n8n importer exits with an error | Check logs using `docker compose logs n8n-import`. |
| Webhook returns 404 | Verify that the relevant workflows are imported and published. |
| Leads use rule-based classification | Check `LLM_API_KEY`, the model endpoint, and the fallback reason. |
| Scripts fail on Windows with line-ending errors | Check Git line-ending configuration and `.gitattributes`. |
| Environment changes are not reflected | Run `docker compose up -d` again. |

To inspect running containers:

```bash
docker compose ps
```

To inspect application logs:

```bash
docker compose logs -f n8n
```

To stop the application:

```bash
docker compose down
```

To remove containers and volumes, including demo database data:

```bash
docker compose down -v
```

**Warning:** The last command deletes the database volume and its stored demo data.

## Future Improvements

- Enrich leads with company information before classification.
- Integrate real CRM platforms such as HubSpot, Pipedrive, or Salesforce.
- Add Slack or Microsoft Teams notifications.
- Detect real email replies and stop follow-up sequences automatically.
- Experiment with different email templates and subject lines.

## Repository

**GitHub:** [Deepak-IITian07/ai-lead-automation-n8n](https://github.com/Deepak-IITian07/ai-lead-automation-n8n)


## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.