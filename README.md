# Cleaning Quote Responder

**For commercial cleaning companies.** A prospect fills a short form about their space and gets a priced reply by email in under a minute. You get an alert with the lead and exactly what they were sent.

The price comes from **your rate card**, not from the AI. The AI only writes the wording, and is told never to change a number.

## Example (test run, 12 Dec 2026)

Form: Bright Dental, Orlando, 3,200 sq ft medical/dental, 5 cleanings a week, "two restrooms, one small lab, carpet in the waiting room".

Reply sent:

> Hi Dana,
>
> Thanks for reaching out. Based on 3200 sq ft with two restrooms, a small lab, and carpet in the waiting room, your monthly range is $2175 to $2800 for 5 cleanings a week. This firms up after a 15-minute walkthrough. Here's the link to schedule: (your booking link)
>
> Sparkle Commercial Cleaning

## How it works

```
Form ─► Rate Card ─► Price the job (code) ─► AI writes the reply ─┬─► Email the prospect
                                                                 └─► Alert the owner
```

**Pricing:** square feet × your rate per sq ft per visit for that building type (with a per-visit minimum) × visits per week × 4.33, shown as a range of -10% / +15%. Jobs under your minimum size are flagged "small job" in your alert.

## Set up

1. In n8n: **Import from file** → `workflow.json`.
2. Open **Rate Card**: company name, your email, booking link, rates per building type (`rate_per_sqft_per_visit`), minimum per visit, minimum sq ft. The defaults are placeholders, put your own numbers in.
3. Connect Gmail on both email nodes and an OpenAI key on **LLM**.
4. Activate and share the form link (`/form/cleaning-quote`) on your site, Google Business Profile and ads.

---

Built by [Vibhor Naryani](https://github.com/vibhornaryani), GTM Engineer. [Book 15 minutes](https://cal.com/vibhornaryani/15min) to have it set up for you.
