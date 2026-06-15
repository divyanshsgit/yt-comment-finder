# YT Comment Finder – AI Mode

AI-assisted Chrome extension that helps creators explore YouTube comment sections faster. Scan thousands of comments, surface the most relevant feedback, and generate conversational answers powered by OpenRouter models.

## What it does

- Connects to your Supabase backend for auth and entitlement management.
- Sends comment batches through a Supabase Edge Function (`ai-search`) to:
  - Generate keyword plans and rankings.
  - Produce direct-answer summaries using OpenRouter models.
- Integrates Lemon Squeezy for paid access with a `create-checkout` experience and webhook entitlements.

## Tech stack

- Chrome extension (Manifest V3) with Supabase Auth
- Supabase Edge Functions (Deno)
- OpenRouter (GPT / Claude families) for AI inference
- Lemon Squeezy for subscription billing

## Status

Currently in active development. Pricing, UI flows, and model choices may change as we collect feedback.

## Links

- Supabase setup guide and migrations live in the private workspace.
- Interested in early access? Reach out via Issues.
