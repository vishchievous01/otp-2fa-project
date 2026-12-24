# Two-step login • React client

Start the Django API using the [project guide](../README.md). From this folder, run `npm ci` and `npm run dev` and open the Vite URL.

## Follow a login

1. [Login](src/pages/Login.jsx) submits the credentials for a disposable account.
2. [OTP](src/pages/OTP.jsx) submits the challenge token and current code.
3. [Dashboard](src/pages/Dashboard.jsx) is the page to inspect after successful verification.

The [Axios client](src/services/api.js) uses `http://127.0.0.1:8000/api/`. If the second request returns 404, compare the trailing slash in the OTP component with the [backend routes](../backend/accounts/urls.py). A routing error is distinct from an invalid code.

Keep tokens and codes out of issue reports. Record the request path, status and screen state instead.
