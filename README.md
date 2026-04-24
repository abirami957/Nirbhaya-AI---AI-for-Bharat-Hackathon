# NIRBHAYA AI — Women's Safety Platform

## Quick Start (Local Testing)

```bash
# 1. Install backend dependencies
cd Backend
npm install

# 2. Set up AWS credentials
cd ..
cp .env.example .env
# Open .env and fill in your AWS keys

# 3. Start the backend server
node Backend/index.js

# 4. Open the frontend
# Open Frontend/index.html in your browser (or use Live Server in VS Code)
```

## How SMS Works

```
Frontend (index.html)
  → POST /send-sms to Backend/index.js (port 3001)
    → AWS SNS PublishCommand
      → 📱 Real SMS to trusted contact's phone
```

## Bug Fixes in This Version

| Bug | Description | Fix |
|-----|-------------|-----|
| `navigateTo` defined twice | First definition was shadowed by second. `_origNav` was assigned but never used. | Merged into one clean function |
| Monitoring loop not cleared | Loop kept firing after navigating away from monitoring screen | Cleanup added in `navigateTo` |
| Double SMS on escalate | SMS could be sent twice if both timer and "Alert Now" button fired | Guard flag properly reset |
| Phone normalisation | 10-digit numbers weren't auto-prefixed with +91 | Added in `addContact()` |

## Folder Structure

```
NIRBHAYA/
├── Backend/
│   ├── index.js          ← Express server + AWS SNS SMS sending
│   └── package.json
├── Frontend/
│   ├── index.html        ← App UI (screens: Home, Monitoring, Alert, Threat)
│   ├── script.js         ← All app logic (CORRECTED)
│   └── style.css         ← Dark-theme styling
└── .env.example          ← Copy to .env and fill in AWS keys
```

## AWS Services Used

| Service | Purpose |
|---------|---------|
| SNS | Send real SMS to trusted contact phone numbers |
| DynamoDB | Store alert history + contacts (optional) |
| S3 | Encrypted evidence storage (optional) |
| Lambda + API Gateway | Optional serverless deployment |

## SMS Demo Mode

If `.env` is not configured, the app runs in **demo mode**:
- Backend starts normally
- SMS is logged to console instead of being sent
- Everything else works the same
- The frontend shows "(demo)" in the escalation log

To switch to **real SMS mode**, fill in `.env` with your AWS credentials.
