# 🎯 AI Lead Management System — n8n

An end-to-end lead management automation for an online training academy.
It captures leads, scores them with AI, routes them to the right sales rep, and follows up automatically — so no serious lead is ever forgotten.



---

## ✨ Features

| | Feature | What it does |
|---|---|---|
| 1 | **Clean intake** | Form submission → phone normalized to `+201XXXXXXXXX`, email validated, invalid data logged with the rejection reason |
| 2 | **AI scoring** | Google Gemini scores each lead 0–100 and labels it **Hot / Warm / Cold** with a one-line reason |
| 3 | **Fail-safe AI** | Retries 3 times; if the AI still fails, the lead is saved as *Warm – needs manual review*. No lead is lost |
| 4 | **Duplicate detection** | Matches by email **or** phone → updates the existing row, keeps history in Notes, boosts the score +10 |
| 5 | **Smart routing** | 🔥 Hot → round-robin sales rep + instant Telegram alert · 🌤 Warm → course-details email · ❄️ Cold → welcome email |
| 6 | **48h follow-up** | Hourly check: any Hot/Warm lead still `New` after 48h gets a follow-up email and the sales team gets a reminder (sent once) |
| 7 | **Daily report** | 9 AM Telegram summary: yesterday's leads by category & source, plus leads waiting 48h+ |
| 8 | **Error alerts** | Any failure in production → Telegram alert with the failing node and execution link |

## 🔄 How it works

```
Form ─► Clean & Validate ─► AI Scoring ─► Find Existing Lead ─┬─► New: Insert row ──────┐
            │                                                  └─► Returning: Update row ─┤
            └─► Invalid Leads sheet                                                        ▼
                                                              Route by Category ─► Hot / Warm / Cold

Every hour ─► Pending leads ─► 48h passed? ─► Follow-up email ─► Mark sent ─► Telegram
Every day 9 AM ─► All leads ─► Daily summary ─► Telegram
```

## 🛠 Stack
**n8n** · **Google Gemini** (via Basic LLM Chain + Structured Output Parser) · **Google Sheets** · **Gmail** · **Telegram**

## 📸 Screenshots


| ![](screenshots/Lead-Management-System.png) | ![](screenshots/Lead-Follow-up.png) | ![](screenshots/daily-report.png) |![](screenshots/Lead-Management-System-p1.png) |![](screenshots/Lead-Management-System-p2.png)

---

## 🚀 Setup

1. **Google Sheet** — create a sheet with 3 tabs using the headers in [`sheet-template/`](sheet-template):
   - `Lead Management`[📁](<sheet-template/Lead Management.xlsx>)
2. **Import** [`workflow/lead-management-system.json`](workflow/lead-management-system.json) into n8n.
3. **Credentials** — connect: Google Sheets, Gmail, Google Gemini API, Telegram bot.
4. **Replace placeholders**:
   - `YOUR_GOOGLE_SHEET_ID` → select your sheet in every Google Sheets node
   - `YOUR_TELEGRAM_CHAT_ID` → your sales team group ID (starts with `-`)
5. **Workflow Settings** → Timezone = `Africa/Cairo` (or your timezone).
6. **Activate** the workflow and use the **Production** form URL. Add `?source=facebook` to the link for ad traffic.

## ⚙️ Customization
| To change | Edit |
|---|---|
| Course prices, start dates, scoring rules | System prompt in **AI Lead Scoring** |
| Sales team names | `SALES_TEAM` array in **Assign Sales Rep** |
| Course details in emails | `Course Detail` tab in the sheet |
| Follow-up delay (48h) | `hours: 48` in **Find Due Follow-ups** |

## ⚠️ Notes
- **Google OAuth:** publish your Google Cloud OAuth app to **In production**, otherwise Google expires the connection every 7 days.
- Course names in the form must match the `course` column in `Course Detail` exactly.
- Round-robin assignment and error alerts only work when the workflow is **active** (not in manual test runs).

---

## 👤 About
Built by **YOUR NAME** — n8n & AI automation.
💼 [LinkedIn](https://www.linkedin.com/in/ahmed-mohamed-saeed-/) · 📧 ahmedmohamed16803@gmail.com


