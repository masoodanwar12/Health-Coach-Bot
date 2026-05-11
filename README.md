# 🏋️ AI Health Coach Bot — n8n Workflow

An automated personal health coaching system built with n8n. Every morning at **6AM PKT**, it checks Lahore's weather, reads your health history from Google Sheets, and delivers a fully personalized AI-powered workout + diet plan to Slack. Every **Sunday at 8PM**, it sends a weekly performance review with wins, areas to improve, and targets for next week.

---

## 🔄 Workflow Overview

### Daily Flow (6AM)
```
Schedule (6AM)
  → Fetch Lahore Weather (Open-Meteo)
  → Read Health History (Google Sheets)
  → Build AI Prompt (JS — weather + history combined)
  → Groq AI Health Plan (LLaMA 3.3 70B)
  → Build Slack Message (JS)
  → Send to Slack ──────────────────────┐
  → Prepare Log Row                     │
  → Log Today to Google Sheets          │
                                        ▼
Error Trigger ──────────────────→ Gmail Error Alert
```

### Weekly Flow (Sunday 8PM)
```
Schedule (Sunday 8PM)
  → Read Weekly Data (Google Sheets)
  → Build Weekly Report (JS — last 7 days stats)
  → Groq Weekly Analysis (LLaMA 3.3 70B)
  → Format Weekly Report (JS)
  → Send Weekly Report to Slack
```

---

## 🧩 Nodes

| Node | Type | Purpose |
|------|------|---------|
| Every Morning 6AM | Schedule Trigger | Fires daily at 06:00 PKT |
| Fetch Lahore Weather | HTTP Request | Gets today's forecast from Open-Meteo |
| Read Health History | Google Sheets | Reads all past health logs |
| Build Health Prompt | Code (JS) | Combines weather + history into AI prompt |
| Groq AI Health Plan | HTTP Request | Generates personalized plan via LLaMA 3.3 |
| Build Slack Message | Code (JS) | Assembles the full formatted Slack message |
| Send to Slack | Slack | Posts daily plan to `#masood` channel |
| Prepare Log Row | Code (JS) | Prepares today's row for Sheets |
| Log Today to Sheets | Google Sheets | Appends daily log entry |
| Every Sunday 8PM | Schedule Trigger | Fires weekly at 20:00 PKT |
| Read Weekly Data | Google Sheets | Reads last 7 days of health data |
| Build Weekly Report | Code (JS) | Calculates stats + builds review prompt |
| Groq Weekly Analysis | HTTP Request | AI-generated weekly performance review |
| Format Weekly Report | Code (JS) | Formats the weekly Slack message |
| Send Weekly Report | Slack | Posts weekly review to `#masood` |
| Error Trigger | Error Trigger | Catches any workflow failures |
| Email Error Alert | Gmail | Sends failure notification via email |

---

## 📊 Google Sheets Structure

Create a spreadsheet named **`health`** with a sheet called **`Sheet1`** and these columns:

| Column | Description | Who fills it |
|--------|-------------|--------------|
| `Date` | YYYY-MM-DD | Auto (bot) |
| `Workout_Done` | `Done` or `Skip` | You (manually) |
| `Water_Litres` | e.g. `2.5` | You (manually) |
| `Meals` | What you ate | You (manually) |
| `Weight_kg` | e.g. `78.5` | You (manually) |
| `Temp_C` | Today's max temp | Auto (bot) |
| `Weather` | Condition string | Auto (bot) |
| `AI_Plan_Sent` | `Yes` | Auto (bot) |

> The bot creates a new row every morning with weather data pre-filled. You fill in the health columns during the day. The next morning, the AI reads your previous entries to personalize your plan.

---

## 🌡️ Weather-Based Exercise Logic

| Temperature | Rain Chance | Recommendation |
|-------------|-------------|----------------|
| ≥ 42°C | Any | 🔥 DANGEROUS — indoor exercise only |
| ≥ 38°C | Any | ☀️ Too hot — early morning or indoors |
| Any | ≥ 60% | 🌧️ Rainy — indoor exercise recommended |
| Below thresholds | Below threshold | ✅ Good for outdoor exercise |

---

## 🤖 What the AI Generates

### Daily Plan includes:
1. **💪 Workout Plan** — 30–45 min, adapted to weather conditions
2. **🥗 Diet Plan** — 3 meals + 2 snacks using local Pakistani foods, with calories
3. **💧 Hydration Target** — based on today's temperature
4. **⚡ Energy Tip** — one specific tip for the day
5. **📊 Progress Note** — comment on your last 7 days if data exists

### Weekly Review includes:
1. **🏆 Wins This Week** — what went well
2. **⚠️ Areas to Improve** — honest but kind feedback
3. **🎯 Next Week Targets** — specific numbers (workouts, water, weight)
4. **💡 One Big Tip** — the most impactful advice for next week

---

## ⚙️ Setup

### 1. Prerequisites
- [n8n](https://n8n.io/) (self-hosted or cloud)
- Groq API key — [console.groq.com](https://console.groq.com)
- Google account with Sheets access
- Slack workspace with a channel to post to
- Gmail account for error alerts

### 2. Create the Google Sheet
1. Go to [sheets.google.com](https://sheets.google.com) and create a new spreadsheet
2. Name it `health`
3. In `Sheet1`, add headers in Row 1:
   ```
   Date | Workout_Done | Water_Litres | Meals | Weight_kg | Temp_C | Weather | AI_Plan_Sent
   ```
4. Copy the spreadsheet ID from the URL:
   `https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID_HERE/edit`

### 3. Import Workflow
1. Open your n8n instance
2. Go to **Workflows → Import**
3. Upload `workflow.json`

### 4. Configure Credentials

#### Groq API Key
In both **Groq AI Health Plan** and **Groq Weekly Analysis** nodes, replace the Authorization header value:
```
Bearer YOUR_GROQ_API_KEY
```

#### Google Sheets
- Connect your Google account via OAuth2 in n8n credentials
- Update the `documentId` in all 3 Google Sheets nodes with your sheet ID

#### Slack
- Connect your Slack workspace via OAuth2 in n8n credentials
- Update the `channel` field if needed (currently `masood`)

#### Gmail
- Connect your Gmail account via OAuth2 in n8n credentials
- Update `sendTo` in the **Email Error Alert** node with your email

### 5. Activate
Toggle the workflow to **Active** in n8n. It will run automatically at 6AM and every Sunday at 8PM PKT.

---

## 📍 Location
Currently configured for **Lahore, Pakistan**:
- Latitude: `31.5204`
- Longitude: `74.3587`
- Timezone: `Asia/Karachi`

To change city, update the coordinates in the **Fetch Lahore Weather** node and the timezone as needed.

---

## 📦 Tech Stack

| Tool | Purpose | Cost |
|------|---------|------|
| [n8n](https://n8n.io) | Workflow automation | Free (self-hosted) |
| [Open-Meteo](https://open-meteo.com) | Weather data | Free, no key needed |
| [Groq](https://groq.com) | LLaMA 3.3 70B inference | Free tier available |
| [Google Sheets](https://sheets.google.com) | Health data storage | Free |
| [Slack](https://slack.com) | Notification delivery | Free tier |
| [Gmail](https://gmail.com) | Error alerts | Free |

---

## 🔐 Security

> ⚠️ **Never commit real API keys to version control.**

Before pushing to GitHub:
- Replace your Groq API key with `YOUR_GROQ_API_KEY` in `workflow.json`
- Use n8n's built-in credentials manager for all OAuth tokens
- Add `workflow.json` to `.gitignore` if it contains sensitive credential IDs, or sanitize before committing

---

## 🗺️ Roadmap / Ideas

- [ ] Slack slash command to log workouts directly from Slack
- [ ] Monthly progress report with charts
- [ ] BMI and body fat tracking
- [ ] Meal photo logging via Slack image upload
- [ ] WhatsApp delivery option via Twilio
- [ ] Support for multiple users/family members

---

## 📄 License

MIT
