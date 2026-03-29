# 🕷️ FOFA Hacking Queries - API Key Hunter

A curated collection of FOFA search queries designed to help security researchers, penetration testers, and bug bounty hunters discover exposed API keys, credentials, and sensitive information across a wide range of popular services and platforms.

> **🚨 Important:** Use these queries responsibly and only on systems you are authorized to test. Unauthorized scanning is illegal. The goal of this list is to promote security awareness and encourage responsible vulnerability disclosure.

<img width="919" height="592" alt="image" src="https://github.com/user-attachments/assets/92ae4e68-da79-4cb7-9f06-21f8e5371e2d" />

## 🛠️ Usage

Simply copy and paste any of the following queries into the FOFA search bar. These queries leverage various FOFA syntaxes, including:

- `body`: Searches for specific text within the content of indexed pages.
- `filename`: Searches within files of a specific name.
- `directory`: Searches within a specific directory path.
- `||`: OR operator
- `&&`: AND operator
- `country`, `org`: Filters by geographical location or organization.

## 🎯 This list includes queries for:

- **Google APIs:** Gemini, GCP Service Accounts
- **OpenAI:** GPT, DALL-E API Keys
- **AWS:** Access Key IDs and Credentials Files
- **Stripe:** Live and Test API Keys
- **GitHub:** Personal Access Tokens and App Tokens
- **Slack:** Bot and User Tokens
- **Twilio:** Account SIDs and Auth Tokens
- **Generic:** Patterns for finding various key formats, authorization headers, and private keys.

---

## 📜 Queries

Copy the queries you need directly from the list below.

### Google APIs

#### Gemini API
```fofa
body="AIzaSy"
```
```fofa
body="GOOGLE_AI_API_KEY" || body="GEMINI_API_KEY" || body="GOOGLE_API_KEY"
```
```fofa
body=".env" && body="AIzaSy"
```

#### Google Cloud Platform (GCP)
```fofa
body="\"type\": \"service_account\"" && body="\"project_id\":"
```
```fofa
body="AIzaSy" || body="GOOG" || body="ya29"
```

---

### OpenAI (GPT, DALL-E)
```fofa
body="sk-" && body="proj_"
```
```fofa
body="OPENAI_API_KEY" || body="CHATGPT_API_KEY"
```
```fofa
body=".env" && body="OPENAI_API_KEY"
```

---

### AWS (Amazon Web Services)
```fofa
body="AKIA" && body="[A-Z0-9]{16}"
```
```fofa
body="AWS_ACCESS_KEY_ID" || body="AWS_SECRET_ACCESS_KEY"
```
```fofa
(body="credentials" || body="~/.aws/credentials") && body="aws_access_key_id"
```

---

### Stripe (Payment Processing)
```fofa
body="sk_live_" || body="rk_live_"
```
```fofa
body="STRIPE_SECRET_KEY" || body="STRIPE_API_KEY"
```
```fofa
body=".env" && body="STRIPE"
```

---

### GitHub / GitHub Apps
```fofa
body="ghp_" || body="github_pat_" || body="ghs_"
```
```fofa
body="GITHUB_TOKEN" || body="GH_TOKEN"
```

---

### Slack (Bot/User Tokens)
```fofa
body="xoxb-" || body="xoxp-"
```
```fofa
body="SLACK_BOT_TOKEN" || body="SLACK_TOKEN"
```

---

### Twilio (SMS/Voice)
```fofa
body="AC" && body="[a-f0-9]{32}" && body="twilio"
```
```fofa
body="TWILIO_ACCOUNT_SID" || body="TWILIO_AUTH_TOKEN"
```

---

### Generic / Provider-Agnostic Strategies
```fofa
filename="config.json" && body="\"api_key\""
```
```fofa
filename="main.js" && body="apiKey"
```
```fofa
body="Authorization: Bearer sk-"
```
```fofa
body="X-Api-Key:"
```
```fofa
body="-----BEGIN PRIVATE KEY-----" || body="-----BEGIN RSA PRIVATE KEY-----" || body="-----BEGIN OPENSSH PRIVATE KEY-----"
```

---

### Advanced FOFA Querying
```fofa
body="sk_live_" && country="US"
```
```fofa
body="AIzaSy" && org="Amazon.com, Inc."
```
```fofa
directory=".git" && body="AIzaSy"
```
```fofa
directory="backup" && body="OPENAI_API_KEY"
```

---

## ⚠️ Disclaimer

This repository is for educational and authorized security testing purposes only. [The contributor](https://github.com/ifconfig-me) and/or https://x.com/nav1n0x are not responsible for any misuse of these queries. Users are expected to adhere to all applicable laws and regulations. Always obtain explicit permission before scanning any systems that you do not own.
