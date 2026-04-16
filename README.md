Modular Flask split preserving the current monolith's core behavior.

What is preserved intentionally:
- Same SQLite app.db default path
- Same SMTP defaults:
  - smtp.gmail.com:587
  - service@g-atai.com
  - SMTP password default preserved from source
- Same APP_BASE_URL default: http://127.0.0.1:8001
- Same invoice email flow, reset-password email flow, signup/login verification email flow
- Same Stripe integration import pattern via stripe_service.py
- Same upload roots and dashboard docs folder
- Same onboarding/account/profile/company/documents/data-source/dashboard route surface

Main files:
- run.py
- mp_app/config.py
- mp_app/db.py
- mp_app/schema.py
- mp_app/common.py
- mp_app/mail/service.py
- mp_app/mail/templates.py
- mp_app/services/*.py
- mp_app/blueprints/*.py

Notes:
- The original monolith contained duplicated admin logic. This split keeps one coherent admin flow:
  bootstrap password -> email OTP -> authenticator setup -> personal password -> admin session
  and later login uses personal password -> email OTP -> authenticator.
- Keep your existing templates and static files in the project root next to run.py.
