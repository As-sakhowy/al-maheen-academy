# Al-Maheen Academy local startup

This launcher loads the server-side Resend settings from Vercel's local Development environment file and starts the Vercel development server.

## Required email settings

The launcher expects these three variables in `.vercel/.env.development.local`:

- `RESEND_API_KEY`
- `EMAIL_FROM`
- `EMAIL_REPLY_TO`

Use these values for the current Academy setup:

```env
EMAIL_FROM="Al-Maheen Academy <notifications@notify.almaheenacademy.com>"
EMAIL_REPLY_TO=almaheenacademy@gmail.com
```

Keep the existing `RESEND_API_KEY` value. Never paste it into chat or commit it to Git.

## Refresh local Development settings

After adding or changing the variables in Vercel → Project → Settings → Environment Variables, make sure `Development` is selected, then run this from the project root:

```powershell
vercel pull --environment=development
```

This refreshes `.vercel/.env.development.local` for the linked project.

## Start the local server

Open PowerShell in the project root and run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
.\start-local.ps1
```

The script checks that all three email variables are present, loads them into the current PowerShell process without displaying their values, and starts `vercel dev`. Leave that terminal open while using the local website. Stop the server with `Ctrl + C`.

If PowerShell blocks direct script execution, use:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\start-local.ps1
```

## Re-enable diagnostics when needed

In `api/admin.js`, inside `sendTrialNotification`, the temporary environment diagnostic remains as commented code. It reports only whether each variable is loaded, never the secret values. Uncomment those lines only when troubleshooting, then comment them again.

## Important

- Do not upload `.env.local` or `.vercel/.env.development.local` to GitHub or share them. They contain private credentials.
- This launcher is for local development. Production environment variables are configured separately in Vercel.
