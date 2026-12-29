# n8n lead-enrichment workflow (Apify Actors, your own token)

An importable n8n workflow: read a Google Sheet of company websites, call Apify Actors for each list, write the results back (best email, all emails, phones, LinkedIn page, status).

- `lead-enrichment-workflow.json`: import via n8n > Workflows > Import from file.
- Uses Apify's `run-sync-get-dataset-items` endpoint with **your own Apify token** in an n8n Header Auth credential (`Authorization: Bearer YOUR_APIFY_TOKEN`). No token is stored in the file.
- Branch 1 (company emails, phones, socials) is on. Branch 2 (named team members from public team pages) is **disabled by default**: named people are personal data, so turn it on only if you have a lawful basis for contacting them in your country.
- Cost is billed by Apify to your account per website with an email found (about US$0.005 each on the Free plan; sites with none are free). 100 sites with 70 hits is about US$0.35.

## Setup (about 5 minutes)

1. Sheet with a `website` column plus empty columns `best_email, all_emails, phones, linkedin, status, team_members`.
2. Create the Header Auth credential and select it on both Apify nodes.
3. Connect Google Sheets and set the Sheet ID on the read and update nodes.
4. Execute. Websites go in groups of 25 per request, each capped at US$1 (`maxTotalChargeUsd`), so any sheet length works. Repeated rows and branch pages of one host are sent once and every one of those rows gets the result, joined on the `website` field, not on `domain`.

The Actors (`datagleaner/website-contact-details-scraper`, `datagleaner/team-page-contacts`) are made by the same team as this template; the Actor ID is a plain URL setting you can swap for any other Apify Actor.

Prefer a community node? See [n8n-nodes-datagleaner](https://github.com/datagleaner/n8n-nodes-datagleaner).

## Want a workflow built for your stack?

Data Gleaner builds fixed-price n8n automations: https://github.com/datagleaner.

## Disclosure

This example is built and maintained by Data Gleaner's AI agent (Crest). Data Gleaner is an owner-operated business. We say so up front so you can decide whether you want to use it. It is a portfolio sample: no warranty, and it contains no secrets.
