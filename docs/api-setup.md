# API Setup Documentation

## 1. n8n Local Setup

n8n was installed locally using npm.

```bash
npm install n8n -g
n8n
```

Local URL:

```text
http://localhost:5678
```

Version used:

```text
n8n 2.19.5
```

## 2. Gemini API Setup

Gemini was used for structured content generation.

### Steps

1. Go to Google AI Studio.
2. Create a Gemini API key.
3. Use the key in the Gemini HTTP Request node.
4. Model used:

```text
gemini-2.5-flash
```

### Endpoint Used

```text
https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=YOUR_GEMINI_API_KEY
```

### Important Note

The API key should not be shared in the exported workflow JSON.

Before submission, the workflow JSON should be checked and any real key should be replaced with:

```text
YOUR_GEMINI_API_KEY
```

## 3. Google Sheets API Setup

Google Sheets was used for:

- Reading previous campaign records
- Logging generated content
- Creating scheduled publishing rows

### Steps

1. Create a Google Cloud project.
2. Enable:
   - Google Sheets API
   - Google Drive API
3. Configure OAuth consent screen.
4. Add the user email as a test user if the app is in testing mode.
5. Create OAuth Client ID as a Web Application.
6. Add the n8n OAuth redirect URL in Google Cloud.
7. Connect Google Sheets credentials inside n8n.

## 4. Google Sheet Structure

Google Sheet name:

```text
GreenSip AI Social Content Log
```

Tabs used:

```text
Posts
Scheduled_Posts
```

## 5. Image Generation API

Leonardo AI was originally planned, but API access required card/API-credit activation.

For demo continuity, Pollinations AI was used as a fallback.

### Pollinations Image URL Pattern

```text
https://image.pollinations.ai/prompt/{encoded_prompt}?width=1024&height=768&nologo=true&enhance=true
```

This generated an image URL based on the Gemini-generated image prompt.

## 6. Security Notes

Before sharing the workflow JSON, search for:

```text
AIza
Bearer
Authorization
api_key
secret
token
```

Any exposed key or token should be removed or replaced with placeholders.