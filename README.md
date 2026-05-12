# AI Social Media Automation Workflow using n8n and Gemini

## Project Status

**Version:** V1  
**Status:** Assignment-grade workflow completed  
**Stage 2 Planned:** Approval queue, error logging, Supabase storage, workflow metrics, and dashboard

This project is an AI-powered social media automation workflow built using **n8n**, **Gemini API**, **Google Sheets**, and an image-generation fallback API.

The workflow takes a campaign brief as input, generates platform-specific social media content, creates an AI-generated image, logs all outputs in Google Sheets, and creates scheduled publishing records for Facebook and LinkedIn.

The demo brand used for this project is **GreenSip Coffee**, an eco-friendly coffee brand.

---

## Problem Solved

Marketing teams often need to convert one campaign idea into multiple platform-specific content formats.

This usually involves:

- Writing separate captions for different platforms
- Creating hashtags and CTAs
- Preparing image prompts or creative briefs
- Maintaining campaign logs
- Preparing posts for scheduling
- Avoiding repeated campaign angles

This workflow automates the first-draft generation and scheduling preparation layer.

---

## What the Workflow Does

The workflow performs the following steps:

1. Takes campaign input manually inside n8n
2. Reads previous campaign records from Google Sheets
3. Prepares previous post context to reduce repetitive campaign angles
4. Uses Gemini to generate structured platform-specific content
5. Validates Gemini JSON output before moving ahead
6. Builds an image generation prompt
7. Generates an image URL using a no-card image generation fallback
8. Downloads the generated image inside n8n
9. Logs the complete campaign output in Google Sheets
10. Creates scheduled publishing records for Facebook and LinkedIn

---

## Tech Stack

| Area | Tool |
|---|---|
| Workflow Automation | n8n |
| LLM | Gemini 2.5 Flash |
| Storage / Logging | Google Sheets |
| Image Generation | Pollinations AI fallback |
| Scripting | JavaScript Code nodes |
| Documentation | Markdown |
| Version Control | GitHub |

---

## Workflow Architecture

```text
Manual Trigger
↓
Campaign Input
↓
Read Previous Posts from Google Sheets
↓
Prepare Previous Context
↓
Merge Campaign Input + Previous Context
↓
Build Gemini Request Body
↓
Gemini Content Generation
↓
Parse and Validate Gemini JSON
↓
Build Image Generation URL
↓
Download Generated Image
↓
Merge Content + Image Result
↓
Log Master Content Row in Google Sheets
↓
├── Schedule Facebook Post
└── Schedule LinkedIn Post
```

The final scheduling layer uses a parallel branch:

```text
11 - Log Generated Content to Sheet
        ├── 12 - Schedule Facebook Post
        └── 13 - Schedule LinkedIn Post
```

This lets both scheduling nodes use the same completed campaign record.

---

## Generated Output

For each campaign, the workflow generates:

- Facebook caption, hashtags, and CTA
- Instagram caption, hashtags, and CTA
- LinkedIn caption, hashtags, and CTA
- YouTube title, description, hashtags, and CTA
- AI image prompt
- Alt text
- Image URL
- Master campaign log row
- Facebook scheduled post row
- LinkedIn scheduled post row

---

## Google Sheet Tabs

The workflow uses two Google Sheet tabs.

### `Posts`

Stores the complete generated campaign record.

### `Scheduled_Posts`

Stores platform-wise scheduled publishing records.

For each workflow execution:

```text
1 row is added to Posts
2 rows are added to Scheduled_Posts
```

The scheduled rows are created for:

- Facebook
- LinkedIn

---

## Test Cases

Three campaign tests were executed.

| Test Case | Campaign Topic | Status |
|---|---|---|
| Test 1 | Launch of GreenSip Organic Cold Brew Coffee for summer | Passed |
| Test 2 | Weekend discount campaign on reusable coffee cups | Passed |
| Test 3 | Behind-the-scenes story on ethically sourced coffee beans | Passed |

After testing:

```text
Posts tab: 3 generated campaign records
Scheduled_Posts tab: 6 scheduled publishing records
```

---

## Screenshots

The `screenshots` folder contains proof of setup, workflow execution, image generation, and Google Sheets logging.

| File | Purpose |
|---|---|
| `n8n-version.png` | Shows the local n8n version used |
| `Campaign_Node_Input.png` | Shows campaign input configuration |
| `Final_Workflow_Screenshot.png` | Shows the complete workflow structure |
| `Working_Workflow_Final.png` | Shows successful execution for test case 1 |
| `Working_Workflow_Final_Test2.png` | Shows successful execution for test case 2 |
| `Working_Workflow_Final_Test3.png` | Shows successful execution for test case 3 |
| `Image_Downloaded_in_Binary_inside_n8n.png` | Shows generated image downloaded inside n8n |
| `Image_Generation_Result.jpg` | Generated image output for test case 1 |
| `Image_Generation_Result_Test2.jpg` | Generated image output for test case 2 |
| `Image_Generation_Result_Test3.jpg` | Generated image output for test case 3 |
| `Final_Posts_Sheet.png` | Shows final master content log in Google Sheets |
| `Final_Scheduled_Posts_Sheet.png` | Shows Facebook and LinkedIn scheduled post rows |

---

## Repository Structure

```text
n8n-ai-social-media-automation/
│
├── README.md
│
├── workflow/
│   └── GreenSip_Workflow.json
│
├── docs/
│   ├── api-setup.md
│   ├── architecture.md
│   ├── test-cases.md
│   └── limitations.md
│
├── prompts/
│   └── gemini-content-generation-prompt.md
│
├── screenshots/
│   ├── n8n-version.png
│   ├── Campaign_Node_Input.png
│   ├── Final_Workflow_Screenshot.png
│   ├── Working_Workflow_Final.png
│   ├── Working_Workflow_Final_Test2.png
│   ├── Working_Workflow_Final_Test3.png
│   ├── Image_Downloaded_in_Binary_inside_n8n.png
│   ├── Image_Generation_Result.jpg
│   ├── Image_Generation_Result_Test2.jpg
│   ├── Image_Generation_Result_Test3.jpg
│   ├── Final_Posts_Sheet.png
│   └── Final_Scheduled_Posts_Sheet.png
│
└── sample-output/
    ├── sample-posts.csv
    └── sample-scheduled-posts.csv
```

---

## Setup Instructions

### 1. Install n8n locally

```bash
npm install n8n -g
n8n
```

Open n8n at:

```text
http://localhost:5678
```

### 2. Import the workflow

Import the sanitized workflow JSON from:

```text
workflow/GreenSip_Workflow.json
```

### 3. Configure credentials

Reconnect the following credentials inside n8n:

- Google Sheets OAuth credential
- Gemini API key

The public workflow JSON does not include real credentials.

### 4. Create Google Sheet

Create a Google Sheet with two tabs:

```text
Posts
Scheduled_Posts
```

Column headers are described in the documentation files.

### 5. Update campaign input

Open the node:

```text
02 - Campaign Input
```

Update fields such as:

- Brand name
- Industry
- Topic
- Target audience
- Tone
- Platform 1
- Platform 2
- Scheduled date

### 6. Run the workflow

Execute from:

```text
01 - Manual Start
```

Check the generated rows in:

```text
Posts
Scheduled_Posts
```

---

## Important Implementation Notes

### Leonardo AI Limitation

Leonardo AI was originally planned as the image generation provider because it was mentioned in the assignment.

During implementation, Leonardo API access required card/API-credit activation. As a student, I had personal constraints around adding card details and paying for API credits only for an assignment demo.

To keep the workflow functional and still demonstrate the image-generation integration pattern, I used Pollinations AI as a no-card fallback.

The image generation step is modular and can be replaced with Leonardo AI by changing the image generation HTTP Request node and response parser.

### Direct Posting Limitation

Direct live publishing to Facebook and LinkedIn was not implemented in this version.

Reason:

- Facebook and LinkedIn publishing APIs require OAuth permissions
- Page/admin access is needed
- Approved publishing tokens may be required
- Using fake or personal social accounts for a demo is not a good practice

Instead, this workflow creates an approval-ready scheduling queue in Google Sheets for Facebook and LinkedIn.

---

## Security Notes

The public workflow JSON is sanitized.

Before uploading or reusing the workflow, check that no secrets are committed:

```text
AIza
Bearer
Authorization
client_secret
access_token
refresh_token
api_key
token
secret
```

Do not commit:

- Real API keys
- Google OAuth client secrets
- Access tokens
- Refresh tokens
- Editable Google Sheet links
- Private credential files

---

## Current Limitations

- Uses local n8n setup
- Scheduled workflows only run while n8n is active locally
- Uses Google Sheets instead of a production database
- Uses image generation fallback instead of Leonardo AI
- Does not directly publish to social platforms
- Does not include a separate approval UI yet
- Does not include a metrics dashboard yet

---

## Planned Stage 2 Improvements

The next version can upgrade this workflow into a stronger portfolio project by adding:

- Human approval queue
- Error logging workflow
- Supabase or PostgreSQL storage
- Workflow execution metrics
- JSON validation success tracking
- Image generation success tracking
- Campaign duplicate-angle detection
- Dashboard for campaign and workflow metrics
- Optional Facebook Pages API adapter
- Optional LinkedIn publishing adapter
- Docker or cloud deployment

---

## What I Learned

This project helped me practice:

- n8n workflow architecture
- API request body construction
- Gemini structured output generation
- JSON parsing and validation
- Workflow debugging
- Google Sheets integration
- Image generation integration
- Scheduling queue design
- Credential sanitization for GitHub
- Practical automation documentation

---

## Status

This is Version 1 of the project.

It is intentionally scoped as a clean, assignment-grade automation workflow. The next stage will focus on making it more production-style through better storage, approval logic, error handling, deployment, and metrics.