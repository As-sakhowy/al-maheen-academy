# Al-Maheen Academy email notifications

## Free trial notifications

The notification emails use Al-Maheen Academy's green and gold visual identity, the Academy tree logo hosted on the public website, the Academy tagline, a clear free-trial details panel, and event-specific next steps. Both HTML and plain-text versions are sent for email-client compatibility.

The admin dashboard sends transactional emails through Resend after a free-trial status or proposed time has been successfully saved in Supabase.

Email events:
- Accept trial: sends an acceptance update. This does not mean the time is booked.
- Reject trial: sends a rejection update.
- Save a different suggested date/time: sends a rescheduling proposal and asks the parent to confirm it.
- Mark as booked: sends the booking confirmation after the administrator has confirmed the arrangement with the parent.

If an email cannot be sent, the database update remains saved. The dashboard reports that the email was not sent so the administrator can contact the parent manually using the email and WhatsApp links in the trial details.

The API does not send another status email when the administrator saves the same status again. It sends a rescheduling email only when the proposed date/time changes.

## 1. Verified sender and reply address

The Academy's Resend sending domain is `notify.almaheenacademy.com`. Its DKIM and sending CNAME records have been verified in Resend.

Use these settings:

```env
EMAIL_FROM="Al-Maheen Academy <notifications@notify.almaheenacademy.com>"
EMAIL_REPLY_TO=almaheenacademy@gmail.com
```

- `EMAIL_FROM` is the branded sender parents see.
- `EMAIL_REPLY_TO` directs replies from parents to the Academy's existing Gmail inbox.
- The Gmail address is a reply destination. It is not the sender address, and no additional mailbox subscription is required for this setup.

The API sends `EMAIL_REPLY_TO` to Resend as the `reply_to` field. This does not create an inbox at `notifications@notify.almaheenacademy.com`.

## 2. Configure server environment variables

The email API requires these three server-side variables:

```env
RESEND_API_KEY=re_your_actual_private_key
EMAIL_FROM="Al-Maheen Academy <notifications@notify.almaheenacademy.com>"
EMAIL_REPLY_TO=almaheenacademy@gmail.com
```

Keep the existing valid `RESEND_API_KEY`; do not regenerate it just for this change. Never put it in browser files, GitHub, or chat.

### Vercel Development

In Vercel → Project → Settings → Environment Variables, add or update all three variables for the `Development` environment. Then refresh the linked local settings from the project root:

```powershell
vercel pull --environment=development
```

Start the local server using:

```powershell
.\start-local.ps1
```

The launcher reads the three required settings from `.vercel/.env.development.local`, loads them into the process, and starts `vercel dev` without displaying secret values.

### Vercel Production

In Vercel → Project → Settings → Environment Variables, add or update all three variables for `Production` (and `Preview` too, only if you want emails enabled in Preview deployments). Keep the same verified sender and Academy reply address. After saving, redeploy the Production deployment so the new settings take effect.

Do not upload `.env.local` or `.vercel/.env.development.local`. They contain private credentials.

## 3. Create the notification log table

Open Supabase → SQL Editor and run the contents of `SUPABASE-NOTIFICATION-LOGS.sql`.

The table stores the recipient, event, provider message ID, send status, and any safe error summary. It does not store the full email body. The API writes logs using the server-side service-role key; no browser access policy is created.

## 4. Test before production use

Use test free-trial records and email addresses you control.

1. Accept a trial and confirm the record status changes and an email arrives.
2. Reject a separate test trial and check the rejection email.
3. Change the suggested date/time and confirm the email shows both the student's local time and the Academy's Africa/Lagos time.
4. Confirm the booking with the parent, then use Mark as booked and check the confirmation email.
5. Reply to a delivered test email and confirm the reply reaches `almaheenacademy@gmail.com`.

Check Resend Logs and `notification_logs` in Supabase to review sent, failed, and skipped attempts.

## Important

- The sending domain must remain verified in Resend for production email sending.
- Acceptance is not booking confirmation. The parent and Academy should agree on the time before using Mark as booked.
- Rescheduling updates the suggested time; it does not automatically confirm the booking.
- WhatsApp remains a manual contact option. This update does not send WhatsApp messages automatically.
