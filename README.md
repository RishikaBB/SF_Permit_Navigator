# SF Permit & License Navigator

A prototype AI assistant for San Francisco small-business permitting, built with the Claude API. Created as a demo of how AI could help small business owners navigate a genuinely confusing process — figuring out which city departments and permits apply to their specific business.

## What it does

**Ask about your business** — a chatbot that answers questions about SF permitting (business registration, zoning, health permits, fire clearance, alcohol licensing, and more), with quick-start options for common business types like restaurants, retail stores, food trucks, and home-based businesses.

**Plain-language summarizer** — paste in dense ordinance or permit-requirement text, and it returns a plain-English summary, an actionable checklist, and a glossary of jargon terms.

## How it works

It's a single HTML file. When you ask a question or paste a document, the page sends your input — along with a written knowledge base describing SF's permitting structure (sourced from sf.gov and SF Department of Public Health) — to Claude via the Anthropic API. Claude answers grounded in that reference material rather than guessing.

The tool is deliberately built to avoid inventing specific fees or deadlines, since those change and vary by case — it points users to sf.gov and the SF Permit Center for anything time-sensitive or exact.

## Running it

This file calls the Anthropic API directly, so it needs an API key to actually respond. To run it yourself:

1. Get an API key from [console.anthropic.com](https://console.anthropic.com)
2. This demo currently expects the key to be handled by the environment it runs in — running it as a fully standalone public page would require a small backend to keep the key private (a direct client-side key is not secure for public deployment).

The easiest way to see it working live is via a Claude chat (claude.ai) — happy to demo on request.

## Notes

- The permitting knowledge base is representative and accurate at the "which department, what applies" level, but is not exhaustive and is not a substitute for the SF Permit Center or a professional advisor.
- Built as a portfolio/demo project, not an official City and County of San Francisco tool.
