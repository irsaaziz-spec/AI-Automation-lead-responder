# AI Lead Responder & Appointment Setter

**Every new lead gets a personal reply with real open appointment times in under 60 seconds, 24/7, and staff only call the leads that are ready to book.**

Built with n8n, Google Gemini and Google Workspace. Shown here for a US dental clinic, and it can be adapted to any appointment-based business.

![Workflow](screenshots/workflow.png)

---

## The problem

Small service businesses lose customers in the gap between "someone filled out the website form" and "someone called them back."

- Web inquiries arrive at night, on weekends and during busy hours, when nobody can answer.
- By the time the front desk replies, hours later, the prospect has often booked with a competitor.
- Staff spend time chasing people who were "just looking" while urgent, ready-to-book leads wait in the same queue.

## The solution

This automation answers every inquiry the moment it arrives:

1. **Instant personal reply.** The prospect gets a friendly email that mentions their specific need, written by AI in the business's voice.
2. **Real availability.** The email offers the next 3 open slots taken from the business's actual Google Calendar, plus a one-click booking link.
3. **Lead scoring.** AI scores each lead from 1 to 10 and labels it Hot, Warm or Cold, based on urgency, timeline, insurance and service value.
4. **Hot lead alerts.** Urgent, high-value leads trigger an instant email to staff with a one-line summary and a tap-to-call phone number.
5. **Full lead log.** Every lead is saved in Google Sheets with score, summary and response time in seconds.

### Business value

| Before | After |
| --- | --- |
| Replies take hours, or never happen after hours | Replies go out in seconds, 24/7 |
| Every lead is treated the same | Hot leads are flagged for an immediate call |
| No record of response times or lead quality | Every lead is logged and scored in a shared sheet |
| Staff copy calendar times into emails by hand | Open times are pulled from the live calendar |

**Who it's for:** dental and medical clinics, med spas, chiropractors, real estate agents, law firms, and home-service companies (HVAC, plumbing, roofing). Anyone who sells through booked appointments.

---

## How it works

```mermaid
flowchart LR
    A[Prospect submits<br/>web form] --> B[Load business<br/>settings]
    B --> C[Read Google Calendar<br/>next 10 days]
    C --> D[Find next 3 open<br/>30-min slots]
    D --> E[Gemini AI scores lead<br/>and writes reply]
    E --> F[Clean up and<br/>validate AI output]
    F --> G[Gmail: personal reply<br/>with slots + booking link]
    F --> H[Google Sheets:<br/>log the lead]
    F --> I{Hot lead?}
    I -- Yes --> J[Gmail: alert staff<br/>to call now]
    I -- No --> K[No alert]
```

## Features

- **Under-a-minute response time**, measured and logged for every lead
- **Calendar-aware scheduling:** skips booked times, weekends and after-hours, and never offers a slot less than 2 hours away
- **AI lead qualification** with a score, a Hot/Warm/Cold label and a one-sentence summary for staff
- **Guardrails in the AI prompt:** no medical advice, no prices, no mention of AI, short and human-sounding
- **Fail-safe:** if the AI returns something unexpected, a professional backup email is still sent, so no lead goes unanswered
- **One settings node** to rebrand for a new client (name, phone, hours, time zone, booking link)
- **Runs on free tools:** self-hosted n8n and the free tiers of Gemini and Google Workspace

## Tech stack

| Part | Tool |
| --- | --- |
| Automation platform | [n8n](https://n8n.io) (self-hosted with Docker) |
| AI model | Google Gemini (Flash, free tier) |
| Web form | n8n Form Trigger |
| Calendar | Google Calendar API |
| Email | Gmail API |
| Lead log | Google Sheets API |
| Booking page | [Cal.com](https://cal.com) |
| Public URL for demos | Cloudflare Tunnel |

## Screenshots

| Appointment form | Reply the prospect receives |
| --- | --- |
| ![Form](screenshots/form.png) | ![Reply email](screenshots/email.png) |

| Hot lead alert to staff | Lead log in Google Sheets |
| --- | --- |
| ![Hot lead alert](screenshots/hot-lead-alert.png) | ![Lead log](screenshots/sheet.png) |

**Demo video:** [Watch the 2-minute walkthrough](https://www.loom.com/share/YOUR-VIDEO-ID)

---

## Setup

### 1. Run n8n

```bash
docker volume create n8n_data

docker run -it --rm --name n8n -p 5678:5678 \
  -e GENERIC_TIMEZONE="America/Chicago" -e TZ="America/Chicago" \
  -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true \
  -v n8n_data:/home/node/.n8n n8nio/n8n
```

Open http://localhost:5678 and create the owner account.

To make the form reachable from the internet, start a free Cloudflare quick tunnel and pass its address to n8n:

```bash
cloudflared tunnel --url http://localhost:5678
# then restart n8n with:  -e WEBHOOK_URL="https://<your-tunnel>.trycloudflare.com/"
```

### 2. Create the Google Sheet

Create a sheet with a tab named exactly **`Leads`** and these headers in row 1:

```
Submitted At | Name | Email | Phone | Service | Timeline | Insurance | Score | Category | AI Summary | Response Time (sec) | Status
```

### 3. Import the workflow

In n8n, go to **⋯ > Import from File** and choose [`workflow/ai-lead-responder-dental.json`](workflow/ai-lead-responder-dental.json). Then:

- Open **Clinic Settings** and set `bookingLink`, `ownerEmail`, business details and `timezone`.
- Open **Log Lead to Sheet** and paste your Google Sheet URL in place of `YOUR-SHEET-ID`.

### 4. Connect credentials

- **Gemini:** create a free API key in [Google AI Studio](https://aistudio.google.com) and add it to the **Gemini** node.
- **Google (Calendar, Gmail, Sheets):** in [Google Cloud Console](https://console.cloud.google.com), create a project, enable the Gmail, Google Calendar, Google Sheets and Google Drive APIs, set up the OAuth consent screen, and create a **Web application** OAuth client. Paste its Client ID and Secret into each Google credential in n8n.

### 5. Test, then publish

Click **Execute workflow**, submit the form, and check the inbox, the alert and the sheet. When it all works, click **Publish** and share the form's Production URL.

### Google OAuth gotchas (and fixes)

| Error / symptom | Cause | Fix |
| --- | --- | --- |
| `redirect_uri_mismatch` | The redirect URI in Google Cloud doesn't exactly match what n8n shows. When n8n runs behind a tunnel, n8n shows the tunnel address, not localhost. | Copy the **OAuth Redirect URL** from the n8n credential screen and add it, character for character, under **Authorized redirect URIs**. Quick-tunnel addresses change on every restart, so add the new one each time (or set `N8N_EDITOR_BASE_URL=http://localhost:5678` to keep it on localhost). |
| `Access blocked` / `not a test user` | The app is in **Testing** mode and your Google account isn't on the list. | In **Google Auth Platform > Audience**, add your Gmail under **Test users**, or click **Publish app**. |
| Google nodes stop working after about a week | Testing-mode apps get sign-ins that expire after 7 days. | Click **Publish app** in **Audience**, then reconnect each Google credential in n8n. |
| Sheets: `Sheet with name Leads not found` | The tab is still called `Sheet1`. | Rename the tab to exactly `Leads`. |
| Gemini: `model not found` | The model name has changed. | Pick the newest **Flash** model from the node's Model dropdown. |

---

## Customize it for your business

The same workflow fits any appointment-based business. To adapt it, change the **Clinic Settings** node, the form questions, and the scoring rules in the AI prompt (for example "pre-approved buyer" for real estate, or "no heat in winter" for HVAC). I can set up and customize this for your business, usually within a week.

## About me

I build AI automations that help US service businesses respond faster, book more appointments and spend less time on admin.

- Email: irsaaz2016@gmail.com
- LinkedIn: https://www.linkedin.com/in/irsa-aziz-266923249/


*Bright Smile Dental is a fictional business used for this demo.*
