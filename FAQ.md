# FAQ

## General

**Is exam-helper free?**

The hosted version at [examhelper.app](https://examhelper.app) has a free tier with limits, plus paid Student and Pro plans. Self-hosting is free — you only pay for your server and AI API usage.

---

**Do you store my API keys?**

No. API keys are RSA-encrypted in transit and deleted immediately after the generation job finishes. They are never written to the database.

---

**Which AI providers are supported?**

Gemini, OpenAI, Claude (Anthropic), and any OpenRouter-compatible model. You configure your own API key — we never proxy through our own keys.

---

**What file types are supported?**

PDFs. Flagship vision models (GPT-4o, Gemini 1.5 Pro, Claude 3.5) read them natively, so diagrams, equations, and scanned pages stay intact.

---

## Self-Hosting

**What are the minimum server requirements?**

1 vCPU and 1 GB RAM is enough to run the stack. MongoDB is bundled in the Docker Compose setup, but for production use MongoDB Atlas (free M0 tier) is recommended to avoid RAM pressure.

---

**Can I disable public registration?**

Yes. Set `REGISTRATION_MODE=invite-only` in your server environment variables. You can then create accounts manually via the admin panel.

---

**Can I use a local MongoDB instead of Atlas?**

Yes — MongoDB is included in `docker-compose.coolify.yml`. For a personal instance this works fine. For a multi-user deployment, Atlas is more reliable.

---

**How do I update to the latest version?**

Pull the latest images in Coolify and redeploy. The server runs database migrations automatically on startup.

---

**Can I run it without Coolify?**

Yes — it's standard Docker Compose. Any server that can run `docker compose up` works. Coolify is recommended because it handles SSL, env vars, and rolling deploys automatically.

---

## Licensing

**Can I use exam-helper for free for personal projects?**

Yes — personal and self-hosted use is fully permitted under the license.

**Can I sell exam-helper or offer it as a paid service?**

No. The project is licensed under AGPL-3.0 + Commons Clause, which prohibits selling or monetizing the software. See the [LICENSE](https://github.com/anasyd/exam-helper/blob/main/LICENSE) for full terms.

**Can I rebrand and redistribute it?**

No. Rebranding or white-labeling without written permission from the maintainer is not permitted.
