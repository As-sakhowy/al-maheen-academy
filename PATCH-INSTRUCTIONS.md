# Al-Maheen Academy Reply-To update

This patch updates four existing project files. It does not include `.env.local`, `.vercel`, `.git`, or any API keys.

## Apply
1. Back up your current `api/admin.js` and `start-local.ps1`.
2. Extract this ZIP into the root of your existing Al-Maheen Academy project folder. Allow the four matching files to be replaced.
3. In Vercel Project Settings → Environment Variables, set the following for both Development and Production:

```env
EMAIL_FROM="Al-Maheen Academy <notifications@notify.almaheenacademy.com>"
EMAIL_REPLY_TO=almaheenacademy@gmail.com
```

Keep your existing `RESEND_API_KEY` unchanged.
4. Run `vercel pull --environment=development` from your project root.
5. Start locally with `powershell -NoProfile -ExecutionPolicy Bypass -File .\start-local.ps1`.
6. After verifying the local reply behavior, redeploy Production so the new environment variables take effect.

The API now includes Resend's `reply_to` field so parents' replies go to the Academy Gmail inbox. The startup script requires and loads all three email variables. The temporary diagnostic stays commented out.
