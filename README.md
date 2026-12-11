# Email Validation API 🚀

[![Live](https://img.shields.io/badge/Live-brightgreen)](https://verify-mail.rabahdj.workers.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-blue?logo=fastapi)](https://fastapi.tiangolo.com)
[![RapidAPI](https://img.shields.io/badge/RapidAPI-listed-0055DA)](https://rapidapi.com/rabahdjebbes6-VpFXFzqdF1R/api/email-validation-api32)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

![Email Validation API](docs/thumbnail.png)

**A production email validation API that checks syntax, MX records, SMTP deliverability and disposable domains, and returns a confidence score.**
Use it to block fake and throwaway sign-ups, clean mailing lists and reduce bounce rates.

## 🔗 Live

- 🌐 **Live API**: https://verify-mail.rabahdj.workers.dev (deployed on Cloudflare Workers — runs at the edge, 100k req/day)
- 🏪 **RapidAPI**: https://rapidapi.com/rabahdjebbes6-VpFXFzqdF1R/api/email-validation-api32

## ✨ Checks

| Check | What it does | Score |
|---|---|---|
| Syntax | Validates the address format | +0.4 |
| MX records | Confirms the domain can receive email (DNS lookup) | +0.4 |
| SMTP (`full` mode) | Asks the mail server whether the mailbox exists | +0.2 |
| Disposable | Flags 300+ known throwaway domains (Mailinator, YOPmail, …) | score set to 0 |

Extra flags returned on every check: `free` (Gmail, Outlook, Yahoo, …) and `role` (info@, admin@, support@, …). Typo suggestions for misspelled domains (`gmial.com` → `gmail.com`) come back in `suggestion`.

An address is `valid` when its score is **≥ 0.6**.

> Live deployment note: the edge build on Cloudflare Workers can't open SMTP connections (port 25 is blocked at the edge), so `full` mode returns `smtp: "550"` there. Self-host `main.py` for real SMTP probing.

## 📡 Usage

**`POST /validate`**

```bash
curl -X POST https://verify-mail.rabahdj.workers.dev/validate \
  -H "Content-Type: application/json" \
  -d '{"email": "john@example.com", "depth": "full"}'
```

`depth` is `basic` (syntax + MX + disposable, fast) or `full` (adds the SMTP check). A `GET /validate?email=john@example.com` shortcut is available for quick browser tests.

**`POST /validate/batch`** validates up to 50 emails in one call:

```bash
curl -X POST https://verify-mail.rabahdj.workers.dev/validate/batch \
  -H "Content-Type: application/json" \
  -d '{"emails": ["a@gmail.com", "b@yopmail.com"]}'
```

**Response**

```json
{
  "valid": true,
  "score": 1.0,
  "checks": {
    "syntax": true,
    "mx": ["mx1.example.com."],
    "smtp": "250",
    "disposable": false,
    "free": false,
    "role": false
  },
  "suggestion": null
}
```

**`GET /ping`** returns service status and version.

## 🛠️ Run locally

```bash
pip install -r requirements.txt
python main.py            # serves on http://localhost:8001
```

Open http://localhost:8001/docs for the interactive API docs.

## 🧱 Tech stack

Python · FastAPI · Pydantic · dnspython · smtplib · Uvicorn — live deployment: **Cloudflare Workers** (edge, DNS-over-HTTPS for MX, cache layer)

## 👨‍💻 Author

**Rabah Djebbes** – Software & Automation Engineer
[LinkedIn](https://www.linkedin.com/in/rabahdjebbes) · [GitHub](https://github.com/rabahdj2002) · Rabahwork@gmail.com

## 📄 License

MIT – see [LICENSE](LICENSE).
