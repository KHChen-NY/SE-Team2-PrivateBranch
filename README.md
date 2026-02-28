# team2-mon-spring26

Quick setup for local development and testing (including password-reset email).

Prereqs
- Python 3.8+ (project tested with Python 3.9+)

Clone and install

```bash
git clone <repo-url>
cd team2-mon-spring26/backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Environment
- Copy the example env file and edit values you need:

```bash
cp .env.example .env
# edit .env to set SECRET_KEY, DEBUG, and optional SMTP settings
```

Usage (run locally)

```bash
source .venv/bin/activate
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py createsuperuser
python3 manage.py runserver
```

Testing email delivery
- Default behavior (console): reset links and test emails are printed to the server console.
- To test real delivery using Gmail App Password (development): set the SMTP vars in `.env`:

```
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your@gmail.com
EMAIL_HOST_PASSWORD=<YOUR_APP_PASSWORD>
EMAIL_USE_TLS=True
DEFAULT_FROM_EMAIL='Your App <your@gmail.com>'
```

Then restart the server and either trigger a password reset via the UI or run the management command:

```bash
python3 manage.py send_test_email --to you@example.com
```

Notes for sharing with other developers
- Do not commit `.env` to git. Share provider-specific creds privately.
- For production, switch to a transactional provider (SendGrid/SES/Mailgun), set `DEBUG=False`, use a production DB (Postgres), and configure SPF/DKIM.
# Team Project repo
