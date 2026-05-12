# Gemini Content Generation Prompt

The Gemini prompt is dynamically built inside the `05B - Build Gemini Request Body` Code node.

## Prompt Purpose

The prompt asks Gemini to generate platform-specific social media content for GreenSip Coffee.

## Required Output Format

Gemini is instructed to return only valid JSON in the following structure:

```json
{
  "brand_name": "",
  "topic": "",
  "facebook": {
    "caption": "",
    "hashtags": [],
    "cta": ""
  },
  "instagram": {
    "caption": "",
    "hashtags": [],
    "cta": ""
  },
  "linkedin": {
    "caption": "",
    "hashtags": [],
    "cta": ""
  },
  "youtube": {
    "title": "",
    "description": "",
    "hashtags": [],
    "cta": ""
  },
  "image_prompt": "",
  "alt_text": ""
}
```

## Prompt Rules

- Return only valid JSON
- Do not use markdown
- Do not wrap response in code fences
- Keep Facebook caption under 80 words
- Keep Instagram caption under 70 words
- Keep LinkedIn caption under 90 words
- Keep YouTube description under 90 words
- Use 4 to 6 hashtags per platform
- Avoid unrealistic sustainability claims
- Make captions platform-specific
- Generate a realistic image prompt suitable for AI image generation
- Do not include text overlays, logos, or watermarks in the image prompt