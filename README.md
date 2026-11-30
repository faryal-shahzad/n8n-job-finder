[README.md](https://github.com/user-attachments/files/35625406/README.md)

# AI Job Finder · n8n Automation

**An n8n workflow that pulls remote AI job listings, filters them by where I'm eligible to work, and uses Google Gemini to score each job against my profile.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![API](https://img.shields.io/badge/Remotive_API-3B3535?style=flat-square)
![Status](https://img.shields.io/badge/status-working_prototype-8B3A3A?style=flat-square)

![Job Finder workflow in n8n](./screenshots/workflow.png)

---

## The problem

Most remote job boards list hundreds of roles, but many aren't open to candidates in Pakistan, and many more don't match my skills. Reading every listing to find the few worth applying to takes hours.

## What it does

The workflow does the first round of screening for me:

1. **Fetch:** calls the [Remotive](https://remotive.com) public API for remote jobs matching "AI".
2. **Split:** turns the API response into one item per job.
3. **Filter:** keeps only jobs whose location allows **Worldwide, Pakistan, APAC or Asia**.
4. **Analyze:** sends each remaining job to **Google Gemini** with a prompt describing my experience, target roles and roles that are *not* a fit.
5. **Structure:** a structured output parser forces every answer into the same format:

```json
{ "score": 7, "reason": "Matches her AI evaluation experience", "apply": true }
```

## Results from a test run

| Step | Items |
|---|---|
| Jobs fetched from Remotive | 18 |
| Kept after location filter | 10 |
| Scored by Gemini | 10 |

The AI correctly rejected roles like *Senior Shopify Developer* (score 1, "specialized software engineering role outside the candidate's focus"), so I only need to read the jobs it recommends.

| Location filter: 10 kept, 8 discarded | AI scoring output |
|---|---|
| ![Filter results](./screenshots/filter-results.png) | ![AI scoring output](./screenshots/ai-scoring-output.png) |

## Demo

<!-- Drag job-finder-demo.mp4 into this spot while editing on GitHub; it will turn into a playable video link. -->

## Prompt design

The prompt gives the model a clear candidate profile and explicit exclusions, then asks for JSON only. Key choices:

- **Hard constraints first:** location eligibility is stated before skills, so the model rejects ineligible jobs.
- **Negative examples:** a "Not a fit" list (software/ML engineering, sales, degree or PhD requirements) cuts false positives.
- **Bounded input:** the job description is trimmed to 3,000 characters to control token use.
- **Structured output:** a JSON schema example plus an output parser keeps results consistent and machine-readable.

## Problem I solved along the way

Gemini's free tier returned **"too many requests"** errors when all jobs were sent at once. I fixed it by:

- processing jobs in **batches of 4** with a **65-second pause** between batches, and
- turning on **retry on fail** with a 5-second wait.

After that, all 10 jobs were scored in one run.

## Tech stack

- **n8n:** Manual Trigger, HTTP Request, Split Out, Filter, Basic LLM Chain, Structured Output Parser
- **Google Gemini** (Flash-Lite) as the language model
- **Remotive public API** as the job source

## How to use it

1. In n8n, go to **Workflows → Import from file** and choose `job-finder.workflow.json`.
2. Add your own **Google Gemini API** credential to the *Google Gemini Chat Model* node.
3. Edit the candidate profile in the *Basic LLM Chain* prompt to match yours.
4. Click **Execute workflow**.

> No API keys are included in this repository.

## Next steps

- [ ] Run on a daily schedule instead of manually
- [ ] Send jobs with `apply: true` to Google Sheets or email
- [ ] Remove duplicate listings between runs
- [ ] Add more job sources

## Credits

Job data from the [Remotive](https://remotive.com) public API. Listings link back to Remotive, as its API terms request.

---

Built by **[Faryal Shahzad](https://github.com/faryal-shahzad)** · [LinkedIn](https://www.linkedin.com/in/faryalshahzad)
