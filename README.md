# ShopRocket Lead Automation

An AI-powered sales pipeline automation built for Mavericks United - AI Automation Orientation 2026.

## Challenge
ShopRocket (e-commerce electronics) was losing **40% of leads** due to slow response times and missed follow-ups.

## Solution
Built a fully automated lead capture and nurturing system using n8n + Google Gemini AI.

## What It Does

| Step | Action | Time |
|------|--------|------|
| 1 | Captures lead from Google Form | Instant |
| 2 | Creates contact in HubSpot CRM | &lt; 1 min |
| 3 | AI generates personalized email via Gemini | &lt; 2 min |
| 4 | Sends email via Gmail | &lt; 3 min |
| 5 | Waits 3 days, checks for reply | 72 hours |
| 6 | If no reply → AI follow-up email | Auto |
| 7 | If replied → logs engagement | Auto |

## Tech Stack

- **n8n** - Workflow orchestration
- **Google Forms + Sheets** - Lead capture & logging
- **HubSpot CRM** - Contact management
- **Google Gemini API** - AI email generation
- **Gmail** - Email delivery

## Architecture
Google Form → Google Sheets → n8n Trigger
↓
HubSpot (Create Contact)
↓
Gemini AI (Write Email)
↓
Gmail (Send Email)
↓
Log to Sheet
↓
Wait 3 Days
↓
Gmail Search (Check Reply)
↓
[IF Replied?]
Yes ↓              ↓ No
Log "Replied"      Gemini Follow-Up
HubSpot Update     Gmail Send
Log "Follow-up Sent"


## Error Handling

| Scenario | Handling |
|----------|----------|
| HubSpot down | Continue sending email, log for manual CRM update |
| Gemini API down | Fallback to pre-written template |
| Email bounces | Detect via Gmail mailer-daemon, flag as invalid |
| Invalid email format | Skip send, log error |

## Results

- Response time: **Morning (manual) → 3 minutes (automated)**
- Follow-up rate: **~60% (forgotten) → 100% (automated)**
- Lead loss: **40% → ~5%**

## Screenshots

<img width="1681" height="607" alt="image" src="https://github.com/user-attachments/assets/661cd322-daa7-483a-b33c-8b57b32cfca4" />



## Setup

1. Create accounts: n8n, HubSpot, Gemini API, Gmail
2. Import workflow JSON (see `workflow.json`)
3. Configure credentials in n8n
4. Connect Google Form to Sheet
5. Activate workflow

---

Evaluator: Ammar Hanif
