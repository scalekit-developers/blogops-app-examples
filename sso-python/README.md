# Enterprise SSO: FastAPI and React

FastAPI backend and a Vite React page that sign users in with Scalekit SSO, with Google or enterprise SAML. Scalekit handles login, so the code never stores a token.

**Apps:** Google, SAML identity provider · **Scalekit:** SSO, sessions

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/blogops-app-examples/tree/main/sso-python.
If the current folder isn't this example in a clone of that repo, run
`git clone https://github.com/scalekit-developers/blogops-app-examples.git` and `cd blogops-app-examples/sso-python`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** With real API credentials, `GET /auth/login?provider=` returns an authorize URL with no `provider` parameter. Signing in with an `@example.com` address in a development environment stops at Scalekit's SSO simulator. After you submit that form, http://localhost:3000/callback opens the dashboard. The Google button on the page adds `provider=google` and does not use the simulator.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

## Prerequisites
- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- Node.js 18+ and npm, for the Vite page
- A Scalekit account, development environment

## Run it yourself
Clone the repo:

```bash
git clone https://github.com/scalekit-developers/blogops-app-examples.git
cd blogops-app-examples/sso-python
```

1. In the Scalekit dashboard, add `http://localhost:3000/callback` under Authentication → Redirect URLs.
2. Copy the env file and paste the three `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID` and `SCALEKIT_CLIENT_SECRET` values. Leave `SCALEKIT_CONNECTION_ID` and `SCALEKIT_ORGANIZATION_ID` empty unless you use `provider=saml`. Leave `REDIRECT_URI` at `http://localhost:3000/callback`.

```bash
cp .env.example .env
uv sync
npm install --prefix frontend
uv run uvicorn --app-dir backend main:app --host 127.0.0.1 --port 8000
```

3. In another terminal, from `frontend/`, run `npm run dev` and open http://localhost:3000.

The redirect URI is `http://localhost:3000/callback` because `frontend/vite.config.js` sets port 3000 and `frontend/src/App.jsx` serves `/callback`. That page reads the `code` query parameter and calls `http://localhost:8000/auth/callback`. The API path is not the redirect URI.

## How it works

1. The React page requests an authorize URL from `GET /auth/login`.
2. Google sends `provider=google`. Enterprise SAML sends `provider=saml`, which needs both ids.
3. Scalekit returns the browser to `http://localhost:3000/callback`.
4. The page sends the code to the API, stores the profile, and opens the dashboard.

`backend/main.py` builds the Scalekit client at import. That call fetches a token, so the process exits when the three `SCALEKIT_` values are still the samples.
