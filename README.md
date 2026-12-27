# Gym Membership Automation

An n8n workflow for gym sign-ups, renewals, payments and WhatsApp reminders. The gym owner manages members and plans in Google Sheets.

![Workflow diagram](/workflow.png)

## Features

- QR-based sign-up and renewal forms
- Razorpay payment links, with each payment verified before membership is extended
- Daily 10 AM reminders: paid members 7 and 3 days before expiry, on expiry day and 3 days after; pending members daily during their plan period
- Owner summary and payment alerts on WhatsApp
- Gemini-powered replies to member questions, and `STOP` opt-out
- Members returning after more than 60 days get a new record

## Tech stack

n8n, Google Sheets, WhatsApp Business Cloud API, Razorpay, Google Gemini, JavaScript

## Setup

1. Create a Google Sheet with these tabs and headers:

| Tab        | Headers                                                                                           |
| ---------- | ------------------------------------------------------------------------------------------------- |
| `Members`  | Name, WhatsApp Number, Plan, Start Date, Expiry Date, Payment Status, Last Reminder Sent, Opt Out |
| `Plans`    | Plan, Months, Price, Active                                                                       |
| `Payments` | Date, Name, WhatsApp Number, Plan, Amount, Link ID, Start Date, Expiry Date                       |

2. Import `workflow.json` into n8n.
3. Add credentials: Google Sheets, Gemini, WhatsApp (send and trigger), and Basic Auth with Razorpay Key ID and Secret.
4. Replace `PASTE_SHEET_ID` and `PASTE_PHONE_NUMBER_ID`. Fill in **Gym Settings** and **Payment Settings**.
5. Create these WhatsApp templates (language `en`) and get them approved:

| Template               | Body                                                                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `gym_renewal_reminder` | Hi {{1}}, your {{2}} gym plan expiry date is {{3}}. Renewal amount: Rs {{4}}. Renew here: {{5}} . {{6}} Reply STOP to opt out. |
| `gym_payment_pending`  | Hi {{1}}, payment for your {{2}} gym plan is pending. Amount: Rs {{3}}. Pay here: {{4}} . Reply STOP to opt out.               |
| `gym_owner_summary`    | Today's membership summary: {{1}}. Please check your sheet.                                                                    |
| `gym_payment_received` | Hi {{1}}, we received your payment for the {{2}} plan. Your membership is valid until {{3}}. Thank you!                        |
| `gym_owner_payment`    | Payment received: {{1}} paid Rs {{2}} for the {{3}} plan. Valid until {{4}}.                                                   |

6. Add a Razorpay webhook for `payment_link.paid` using the **Razorpay Webhook** URL.
7. Activate the workflow and make QR codes for the sign-up and renewal form URLs.

## Limitations

- Google Sheets is not built for heavy simultaneous writes.
- Do not sort the `Members` tab: the lowest row for a number is treated as the latest.
- Missed daily runs are not caught up.
- Cash payments are recorded manually and send no alert.
