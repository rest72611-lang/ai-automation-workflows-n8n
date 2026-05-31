# n8n Import Guide

## Import

1. Open n8n.
2. Go to **Workflows**.
3. Click **Import from File**.
4. Choose a workflow JSON file from the `workflows` folder.
5. Save the workflow.

## Configure Credentials

After importing, reconnect credentials where needed:

- Gmail
- Google Sheets
- Google Docs
- OpenAI
- HTTP API credentials if a workflow requires them

The workflow files may contain node structure, but not usable private credentials.

## Test Before Activation

Run each workflow manually first. For webhook or trigger-based workflows, use test mode in n8n before enabling production activation.

## Recommended Screenshots for GitHub

Add screenshots to the `screenshots` folder:

- Main workflow canvas
- Trigger node configuration without secrets
- Final output example
- Google Sheet or email result, with private data blurred
