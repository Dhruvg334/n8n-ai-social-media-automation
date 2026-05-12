# Workflow Architecture

## Business Logic Flow

The workflow automates social media content creation and scheduling preparation for GreenSip Coffee.

## High-Level Flow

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

## Final Workflow Structure

```text
01 - Manual Start
        ↓
02 - Campaign Input ───────────────┐
        ↓                           ↓
03 - Read Previous Posts            05 - Merge Campaign Input and Previous Context
        ↓                           ↑
04 - Prepare Previous Context ──────┘
        ↓
05B - Build Gemini Request Body
        ↓
06 - Gemini Generate Prompt
        ↓
07 - Parse and Validate Gemini JSON
        ↓
08 - Build Pollinations Image URL
        ↓
09 - Download Generated Image
        ↓
10 - Merge Content and Image Result
        ↓
11 - Log Generated Content to Sheet
        ├──────────────→ 12 - Schedule Facebook Post
        └──────────────→ 13 - Schedule LinkedIn Post
```

## Node-by-Node Explanation

| Node | Purpose | Input | Output | Failure Case |
|---|---|---|---|---|
| 01 - Manual Start | Starts workflow manually | User execution | Trigger event | None |
| 02 - Campaign Input | Stores campaign values | Manual trigger | Brand, topic, tone, audience, schedule date | Wrong or missing campaign values |
| 03 - Read Previous Posts | Reads previous campaign logs | Campaign input | Previous post rows | Google credential or sheet issue |
| 04 - Prepare Previous Context | Converts previous rows into compact context | Sheet rows | Previous post summary | Empty sheet handled safely |
| 05 - Merge Campaign Input and Previous Context | Combines campaign input and previous context | Campaign input + previous post summary | Single combined item | Incorrect merge mode |
| 05B - Build Gemini Request Body | Builds safe JSON payload for Gemini | Combined campaign data | Gemini request body | Broken prompt or missing input fields |
| 06 - Gemini Generate Prompt | Calls Gemini API | Gemini request body | Raw Gemini response | API key, quota, model, or request error |
| 07 - Parse and Validate Gemini JSON | Validates structured AI output | Gemini response | Clean platform-specific content JSON | Invalid JSON, missing fields, max token truncation |
| 08 - Build Pollinations Image URL | Creates image generation URL | Gemini image prompt | Image URL | Missing or weak image prompt |
| 09 - Download Generated Image | Downloads generated image | Image URL | Binary image data | Image service failure |
| 10 - Merge Content and Image Result | Combines content output and image result | Gemini content + generated image data | Complete campaign output | Incorrect merge configuration |
| 11 - Log Generated Content to Sheet | Logs master campaign output in the `Posts` tab | Complete campaign output | Logged Google Sheet row | Sheet mapping issue |
| 12 - Schedule Facebook Post | Creates Facebook scheduled publishing row | Output from Node 11 | Facebook row in `Scheduled_Posts` | Mapping issue |
| 13 - Schedule LinkedIn Post | Creates LinkedIn scheduled publishing row | Output from Node 11 | LinkedIn row in `Scheduled_Posts` | Mapping issue |

## Parallel Scheduling Design

After Node 11, the workflow branches into two parallel scheduling nodes:

```text
11 - Log Generated Content to Sheet
        ├── 12 - Schedule Facebook Post
        └── 13 - Schedule LinkedIn Post
```

This design was used because both Facebook and LinkedIn scheduling nodes need access to the same logged campaign output.

If Node 13 were connected after Node 12, it would receive the output of the Facebook scheduling node instead of the original logged campaign output. That can cause platform-specific fields such as LinkedIn caption, LinkedIn CTA, Instagram caption, or other content fields to be unavailable in the next node.

By connecting both Node 12 and Node 13 directly from Node 11, both scheduling nodes receive the same complete campaign record and can independently map the required platform-specific fields.

## Design Decisions

### Why Gemini was used

Gemini was used to generate structured, platform-specific campaign content in JSON format.

The workflow asks Gemini to generate:

- Facebook caption, hashtags, and CTA
- Instagram caption, hashtags, and CTA
- LinkedIn caption, hashtags, and CTA
- YouTube title, description, hashtags, and CTA
- Image prompt
- Alt text

### Why a Code node builds the Gemini request body

The Gemini request body includes dynamic values from previous Google Sheet rows. Building the request body directly inside the HTTP Request node created JSON escaping risks when previous content contained quotes, emojis, or line breaks.

A Code node was used to safely construct and serialize the Gemini request body before sending it to the Gemini API.

### Why JSON validation was added

LLM outputs can fail due to:

- Malformed JSON
- Missing fields
- Token truncation
- Markdown-wrapped responses
- Unexpected structure changes

The validation node checks required fields before the workflow proceeds to image generation and logging.

### Why Google Sheets was used

Google Sheets acts as a lightweight database for:

- Previous post memory
- Content logging
- Scheduling queue
- Demo visibility

The workflow uses two tabs:

```text
Posts
Scheduled_Posts
```

The `Posts` tab stores the master generated campaign record.

The `Scheduled_Posts` tab stores individual platform-specific scheduled publishing records.

### Why direct posting was not implemented

Facebook and LinkedIn direct publishing require OAuth permissions, page/admin access, approved scopes, and valid platform tokens.

For this assignment demo, the workflow creates platform-specific scheduled records instead of live publishing. This avoids unsafe use of personal accounts or fake accounts and keeps the publishing layer modular.

## Scheduling Logic

For every campaign execution, the workflow creates:

```text
1 row in Posts
2 rows in Scheduled_Posts
```

The two scheduled rows are:

| Platform | Status |
|---|---|
| Facebook | Scheduled |
| LinkedIn | Scheduled |

Each scheduled row contains:

- Timestamp
- Brand name
- Platform
- Scheduled date
- Caption
- Hashtags
- CTA
- Image URL
- Alt text
- Post status
- Execution ID

## Scalability Improvements

Future improvements can include:

- Replace Google Sheets with Supabase or PostgreSQL
- Add approval workflow before scheduling
- Add Facebook Pages API direct publishing
- Add LinkedIn UGC Posts API publishing
- Add retry logic for failed API calls
- Add centralized error logging workflow
- Add dashboard for campaign performance
- Add campaign approval status such as Draft, Approved, Scheduled, Posted, or Failed
- Add a second workflow that reads approved scheduled rows and publishes them automatically