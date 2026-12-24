# MrSa Solutions – Lead Tracking Setup

## 1. Enquiry capture
The website contact form sends submissions to the existing Formspree endpoint configured in index.html. It includes service, contact details, UTM source/medium/campaign, landing page, referrer and submission timestamp.

## 2. Configure Formspree notifications
1. Sign in to the Formspree account that owns the existing form endpoint.
2. Open the form settings and confirm the notification email is mrsasolutions2@gmail.com.
3. Enable spam protection and review the allowed-domain / form settings.
4. After deployment, submit one test enquiry yourself and confirm it appears in Formspree and reaches the notification inbox.

Do not replace the form endpoint unless you have confirmed the new endpoint in your Formspree account.

## 3. Start a Google Sheets lead tracker
1. Upload lead-tracker-template.csv to Google Drive and open it with Google Sheets.
2. For each genuine enquiry, add one row. Copy campaign fields from the Formspree submission.
3. Use Lead Status values: New, Contacted, Qualified, Quotation Sent, Won, Lost, Follow-up.
4. Set a Next Follow-up Date for every lead needing another contact.
5. Review New and Follow-up leads every working day.

## 4. Suggested daily process
- Morning: review new enquiries and reply to each genuine lead.
- After contact: update status, requirement and next follow-up date.
- After quotation: record the amount and follow-up date.
- Weekly: review enquiries by service and UTM campaign.

## 5. Automation boundary
This repository cannot access your Google account or Formspree dashboard. The template is ready to use, but automatic Formspree-to-Sheets syncing still requires connecting an approved integration or deploying a Google Apps Script endpoint and testing it with your own accounts. Do not publish a spreadsheet containing customer details publicly.
