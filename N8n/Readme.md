# GitHub Repository Email Workflow (n8n)
## Production URL:  https://jamesharoldanino.app.n8n.cloud/form/08a8c480-ac68-4cd0-8064-c4b468c75ebf
## Overview

This n8n workflow allows users to submit their email addresses via a form, fetches all GitHub repositories from a specific account, and sends an HTML email containing the repository list. The workflow includes:

- Email validation to accept only `@cloudstaff.com` addresses.
- Fetching all repositories of a GitHub user.
- Generating a nicely formatted HTML table for email content.
- Sending the repository list to the user’s email.

---

## Workflow Nodes

1. **On Form Submission**  
   - Collects the user's email via an n8n Form Trigger.
   - Validates required fields.

2. **Validate Email (Code Node)**  
   - Checks if the email ends with `@cloudstaff.com`.
   - Returns `valid: true` if valid, `valid: false` otherwise.
   - This ensures only authorized users can receive repository info.

3. **Get a User's Repositories (GitHub Node)**  
   - Uses OAuth2 authentication to access the GitHub account.
   - Fetches all repositories for the specified user.

4. **Merging Repositories (Code Node)**  
   - Builds an HTML table containing:
     - Repository number
     - Repository name (linked to GitHub)
     - Repository creation date (readable format)
   - Prepares JSON data for email sending.

5. **Send a Message (Gmail Node)**  
   - Sends an email to the validated user.
   - Includes the HTML table of repositories.
   - Only triggered if the email passes validation.

---

## Email Validation

The workflow ensures the email ends with `@cloudstaff.com` using a Code node:

```javascript
const email = $input.first().json["Email Addess "];

if (typeof email === 'string' && email.endsWith("@cloudstaff.com")) {
    return [{ json: { valid: true, email: email } }];
} else {
    return [{ json: { valid: false, email: email } }];
}
