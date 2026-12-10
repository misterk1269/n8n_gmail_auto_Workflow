# AI-Powered Gmail Code Assistant & Automation

An n8n workflow that uses Google Gemini to process incoming code-related emails, explain and summarize the code, and prepare an AI-generated reply in the original Gmail conversation thread.

## Workflow overview

1. **Gmail Trigger** detects an incoming email.
2. **Basic LLM Chain** processes the email content.
3. **Google Gemini Chat Model** powers the first AI-processing step.
4. **Basic LLM Chain 1** prepares the next response-processing step.
5. **Google Gemini Chat Model 1** generates the response.
6. **Gmail – Reply to a message** sends the response in the existing conversation thread.

## Workflow diagram

See [`workflow.png`](workflow.png).

## Tech stack

- n8n – workflow automation
- Google Gemini – language model
- Gmail – email trigger and threaded replies
- Basic LLM Chain – LLM orchestration inside n8n

## Setup

1. Export the workflow from your n8n instance as a JSON file.
2. Save the exported file in this repository as `workflow.json`.
3. In n8n, import the JSON workflow.
4. Configure your own Gmail OAuth credentials.
5. Configure your own Google Gemini API credentials.
6. Review the prompts, Gmail thread/reply settings, and test with a non-sensitive email before activating the workflow.

## Important: credentials and privacy

- Never commit API keys, OAuth tokens, client secrets, or personal email data.
- Do not export credentials with the workflow.
- Use your own credentials when importing this workflow.
- Review the workflow JSON before publishing it publicly.

## Current repository contents

- `README.md` – project overview and setup instructions
- `workflow.png` – screenshot of the n8n workflow
- `.gitignore` – excludes local secrets and environment files

**Note:** The screenshot shows the workflow structure, but it is not an importable n8n workflow. Export the actual workflow JSON from n8n and add it as `workflow.json` before claiming that the repository contains an importable workflow.
