# Setup Instructions

## Requirements

- n8n account or local n8n installation
- Google account
- Google Sheets
- Configured AI model credentials
- Email and messaging integration credentials

## Installation

1. Download the workflow JSON from the `workflow` folder.
2. Open your n8n editor.
3. Select Import from File.
4. Choose the downloaded JSON file.
5. Open the imported workflow.
6. Configure your own credentials for Google Sheets, AI, email, and messaging integrations.
7. Update the Google Sheets document and sheet references.
8. Configure the Form Trigger and Webhook.
9. Test the workflow with sample appointment data.
10. Activate the workflow when testing is complete.

## Important Configuration

- Set the timezone to `Asia/Karachi` where required.
- Verify appointment date and time formats.
- Use your own Google Sheets document.
- Configure your own notification credentials.
- Never use real patient data in public testing.

## Testing

Test both entry points separately:

- Form Trigger: Submit an appointment through the n8n form.
- Webhook: Send a POST request containing appointment information.

Verify that appointment data is processed correctly and notifications are scheduled as expected.

## Security

The repository is intended for educational and portfolio purposes. Never publish API keys, access tokens, passwords, private webhook URLs, or patient information.
