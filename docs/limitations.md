# Issues, Limitations, and Future Improvements

## 1. Leonardo AI Limitation

Leonardo AI was the originally planned image generation provider as per the assignment requirement.

During implementation, Leonardo API access required card/API-credit activation, which was not feasible for this demo. To keep the workflow functional and demonstrate the same image-generation integration pattern, Pollinations AI was used as a no-card fallback image generation API.

The image generation step is modular and can be replaced with Leonardo AI by swapping the HTTP Request node and response parser.

## 2. Direct Social Media Posting Limitation

Direct publishing to Facebook and LinkedIn was not implemented in the demo because social platform APIs require OAuth permissions, page/admin access, and approved publishing tokens.

For the assignment demo, the workflow creates platform-specific scheduled publishing records for Facebook and LinkedIn in Google Sheets.

This provides an approval-ready scheduling queue and avoids unsafe use of personal or fake accounts.

## 3. Local n8n Limitation

The workflow was built on a local n8n instance.

This means:

- Scheduled workflows only run while the local n8n server is active.
- Webhooks are not publicly accessible unless a tunnel or hosted deployment is used.
- Credentials are stored locally.

For production, the workflow should be deployed on n8n Cloud, Docker, VPS, or another always-on server.

## 4. AI Output Reliability

Gemini output is validated using a Code node. This is necessary because LLMs may sometimes:

- Return incomplete JSON
- Miss required fields
- Generate overly long responses
- Hit token limits

The workflow includes validation checks before proceeding to image generation and logging.

## 5. Current Workflow Does Not Include Approval UI

The current version logs scheduled posts directly into Google Sheets.

A future version can add:

- Email approval
- Slack or Telegram approval
- Human review step
- Status-based publishing workflow

## 6. Future Improvements

Possible improvements:

- Replace Pollinations fallback with Leonardo AI once API access is available
- Add Facebook Pages API direct posting
- Add LinkedIn UGC Posts API direct posting
- Add image upload support instead of URL-only image references
- Add retry logic for failed API calls
- Add dedicated error logging workflow using n8n Error Trigger
- Add approval flow before scheduling
- Add Supabase or PostgreSQL for stronger data persistence
- Add campaign performance tracking