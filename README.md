# Two-step login with Django REST Framework and React

This local authentication demo separates password verification from token issuance. A successful password check creates a temporary challenge. The API issues JWTs only after the second check succeeds.

```mermaid
sequenceDiagram
    participant UI as React client
    participant API as Django API
    UI->>API: POST /api/login/ with username and password
    API-->>UI: pre_auth_token
    UI->>API: POST /api/verify-otp with pre_auth_token and otp
    API-->>UI: access_token and refresh_token on success
```

**Development only.** The [login view](backend/accounts/views.py) prints a time-based code to the server console. The response says “OTP sent”, but this flow has no independent delivery channel. Use disposable accounts and keep the console private.

## Local setup

Use Python 3.12 or newer with an activated virtual environment, plus Node.js and npm. The Python packages below are inferred from imports.

```sh
cd backend
python -m pip install "Django>=6.0,<6.1" djangorestframework django-cors-headers djangorestframework-simplejwt pyotp
python manage.py check
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 127.0.0.1:8000
```

In a second terminal from the repository root, run `cd frontend`, `npm ci` and `npm run dev`. The [Axios client](frontend/src/services/api.js) targets the local API.

## Verify the flow

| Test | Expected result from the view |
| --- | --- |
| Omit a login field | HTTP 400 |
| Submit invalid credentials | HTTP 401 |
| Use a valid local account | Challenge token and a console code |
| Submit the current code for that challenge | Access and refresh tokens |
| Reuse a completed challenge | Rejected because the lookup requires an unverified record |

**Known integration issue.** [OTP.jsx](frontend/src/pages/OTP.jsx) posts to `verify-otp/`, while [Django](backend/accounts/urls.py) registers `verify-otp` without the final slash. If the UI returns 404, test the exact API path shown above. Align the routes before relying on the browser flow.
