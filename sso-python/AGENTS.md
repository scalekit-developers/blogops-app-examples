# AGENTS.md: Scalekit SSO, Python and React (sso-python)

FastAPI and Vite React app that signs users in with Scalekit SSO. The page offers Google and enterprise SAML. Entry point: `backend/main.py`.

## How to run this example
1. Install Scalekit's setup skill: `npx skills add scalekit-inc/authstack --skill setup-saaskit`, then read `.agents/skills/setup-saaskit/SKILL.md`. This example's code is complete, so the skill's part is the dashboard: where the API credentials live, and how to set up the redirect URI below. Step 2 is how the credentials reach `.env`.
   Done when: `.agents/skills/setup-saaskit/SKILL.md` exists.
2. Run `cp .env.example .env`. The developer pastes the three `SCALEKIT_` values into `.env` themselves. Ask them for the other values in the env table, and write those in.
   Done when: `diff <(grep '^SCALEKIT_' .env.example) <(grep '^SCALEKIT_' .env) | grep -c '^>'` prints 3 (all three changed from the samples) and every required variable has a value. These commands print counts only; values stay in `.env`.
3. The developer adds the Redirect URI below under Authentication → Redirect URLs in the Scalekit dashboard.
   Done when: they confirm it is saved.
4. Run the "Setup and run" commands, then open the login page.
   Done when: the output matches "Expected output". Give the developer the test login below.

When a run fails, give the developer the printed message and its next step. Fixes belong in their dashboard or `.env`; the code stays as cloned.

## Scalekit setup
| Setting | Value |
|---|---|
| Redirect URI | `http://localhost:3000/callback` |
| Login request | `GET http://localhost:8000/auth/login?provider=` |
| Scopes | `openid profile email` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

`GET /auth/login?provider=` is the request that reaches a plain authorize URL. The code sets `provider` on every other value, and `provider=saml` returns 400 unless both ids are set. The React buttons send `provider=google` and `provider=saml`, so they do not hit the simulator on an empty pair of ids. The safe first run is the simulator in a development environment: open the Login request URL, then sign in with an `@example.com` address.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |
| `SCALEKIT_CONNECTION_ID` | Optional. SAML connection id. Leave the empty sample in step 2 | no |
| `SCALEKIT_ORGANIZATION_ID` | Optional. Leave the empty sample in step 2 | no |
| `REDIRECT_URI` | Must match the Redirect URI above. The sample is already that URL; leave it | yes |

## Setup and run (from this folder)
```bash
uv sync
npm install --prefix frontend
uv run uvicorn --app-dir backend main:app --host 127.0.0.1 --port 8000
```

## Expected output
`Uvicorn running on http://127.0.0.1:8000`. For the browser login, also start the page in a second terminal with `npm run dev --prefix frontend` (Vite on http://localhost:3000). `GET /auth/login?provider=` returns `{"authorization_url":"https://<your-env>/oauth/authorize?…"}` with `response_type`, `client_id`, `redirect_uri` and `scope`, and without `provider`. Opening http://localhost:3000 and completing that URL lands on `/callback`, which calls `GET /auth/callback` and opens the dashboard. `ScalekitClient` fetches a token at import, so placeholder credentials fail before the server listens.

## Scalekit calls
`ScalekitClient(env_url, client_id, client_secret)` from `scalekit-sdk-python` 2.x, built at import. `get_authorization_url(redirect_uri, options)`, `authenticate_with_code(code, redirect_uri, options)`. Unset scopes, so the SDK sends `openid profile email`.

## How to adapt
- Add a scope: set `options.scopes` in `login` before `get_authorization_url`. Unset, the SDK sends `openid profile email`.
- Force a SAML connection: set both ids, then `GET /auth/login?provider=saml`.
- Social login: `GET /auth/login?provider=google` adds `provider=google` and skips the simulator.

## Gotchas
- `redirect_uri` mismatch: `REDIRECT_URI` must match the dashboard entry exactly, including the port and path.
- The browser lands on the Vite page (`frontend/vite.config.js` port 3000, route `/callback`). `http://localhost:8000/auth/callback` is the API the page calls after that, not the redirect URI. Vite's own default of port 5173 is not what this config uses.
- `provider=saml` answers 400 until both ids are set. The Google button does not reach the simulator.
- Step 2 stays at 3 only when `SCALEKIT_CONNECTION_ID` and `SCALEKIT_ORGANIZATION_ID` stay at their empty samples.
- The client is built at import and requests a client-credentials token. A placeholder environment URL fails that request.
