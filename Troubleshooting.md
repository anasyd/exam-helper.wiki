# Troubleshooting

Common errors and how to fix them.

---

## Deployment

**Server healthcheck fails / Connection refused**

The `server` container started but can't connect. Check Coolify logs. Most common causes:
- Invalid `MONGODB_URI` — double-check the connection string and password
- MongoDB Atlas IP allowlist doesn't include your server IP → Atlas → Network Access → Add IP

---

**`SSL routines: tlsv1 alert internal error` in server logs**

Your server's IP is not in the MongoDB Atlas Network Access allowlist.
Go to Atlas → Network Access → Add IP Address and add your Coolify server IP.

---

**Google OAuth returns `redirect_uri_mismatch`**

The redirect URI in Google Cloud Console must be exactly:
```
https://api.yourdomain.com/api/auth/callback/google
```
No trailing slash. Must match your actual domain.

---

**Emails not arriving**

1. Check the Resend dashboard for delivery status
2. Make sure your domain is verified (green checkmark in Resend → Domains)
3. Check spam folder
4. Confirm `RESEND_FROM_EMAIL` uses the verified domain

---

**`NEXT_PUBLIC_AUTH_URL is not set` in browser console**

The `web` service's environment variable wasn't applied. Check Coolify's env panel for the `web` service and redeploy.

---

**Coolify build fails with "Invalid env"**

One or more environment variables is missing or in the wrong format. Check the server logs — they print exactly which field failed validation.

---

## App

**PDF upload fails or hangs**

- File size limit is enforced per tier — check your plan limits
- Try a smaller PDF to rule out a size issue
- Check the server logs for the specific error

---

**Flashcards / study guide not generating**

- Confirm your API key is valid and has quota remaining in the provider's dashboard
- Check the server logs — the error from the AI provider is logged there
- Try switching to a different model in project settings

---

**Google OAuth works on examhelper.app but not self-hosted**

Make sure the authorized redirect URI in Google Cloud Console points to your self-hosted API domain, not `examhelper.app`.

---

## Still stuck?

Open a [self-hosting issue](https://github.com/anasyd/exam-helper/issues/new?template=self_hosting.md) or ask in [Discussions](https://github.com/anasyd/exam-helper/discussions).
