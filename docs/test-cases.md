# Test Cases

## Test Case 1: Product Launch Campaign

### Input

| Field | Value |
|---|---|
| brand_name | GreenSip Coffee |
| industry | Eco-friendly coffee brand |
| topic | Launch of GreenSip Organic Cold Brew Coffee for summer |
| target_audience | Urban professionals, college students, and sustainability-conscious coffee lovers |
| tone | Fresh, energetic, modern, optimistic, lightly premium |
| platform_1 | Facebook |
| platform_2 | LinkedIn |
| posting_mode | schedule |
| scheduled_date | 2026-06-07 10:00 |

### Expected Output

- Product launch captions generated
- Facebook and LinkedIn captions are different
- Image prompt relates to cold brew coffee
- One row added to Posts tab
- Two rows added to Scheduled_Posts tab

### Actual Result

Status: Passed

---

## Test Case 2: Promotional Offer Campaign

### Input

| Field | Value |
|---|---|
| brand_name | GreenSip Coffee |
| industry | Eco-friendly coffee brand |
| topic | Weekend discount campaign on reusable coffee cups |
| target_audience | Regular coffee buyers, office commuters, and young consumers who prefer reusable lifestyle products |
| tone | Friendly, persuasive, practical, community-focused |
| platform_1 | Facebook |
| platform_2 | LinkedIn |
| posting_mode | schedule |
| scheduled_date | 2026-06-08 11:30 |

### Expected Output

- Offer-focused captions generated
- CTA encourages users to explore the weekend offer
- Image prompt relates to reusable coffee cups
- One row added to Posts tab
- Two rows added to Scheduled_Posts tab

### Actual Result

Status: Passed

---

## Test Case 3: Brand Storytelling Campaign

### Input

| Field | Value |
|---|---|
| brand_name | GreenSip Coffee |
| industry | Eco-friendly coffee brand |
| topic | Behind-the-scenes story on ethically sourced coffee beans |
| target_audience | Conscious consumers, coffee enthusiasts, young professionals, and people interested in responsible sourcing |
| tone | Warm, authentic, storytelling-led, trustworthy |
| platform_1 | Facebook |
| platform_2 | LinkedIn |
| posting_mode | schedule |
| scheduled_date | 2026-06-09 09:00 |

### Expected Output

- Storytelling captions generated
- LinkedIn version focuses more on responsible sourcing and brand values
- Facebook version is more community-friendly
- Image prompt relates to coffee beans, sourcing, or farm environment
- One row added to Posts tab
- Two rows added to Scheduled_Posts tab

### Actual Result

Status: Passed

---

## Final Test Summary

| Test Case | Status |
|---|---|
| Product Launch Campaign | Passed |
| Promotional Offer Campaign | Passed |
| Brand Storytelling Campaign | Passed |

After three test runs:

- Posts tab contains 3 generated content records.
- Scheduled_Posts tab contains 6 scheduled publishing records.
- Each scheduled row contains platform, caption, hashtags, CTA, image URL, status, and execution ID.