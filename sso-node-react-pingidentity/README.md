# Node.js with React: SSO with Ping Identity

React login page and an Express backend that sign users in with Scalekit SSO, with Ping Identity as the enterprise identity provider. Scalekit handles login, so the code never stores a token.

**Apps:** Ping Identity · **Scalekit:** SSO, sessions

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/blogops-app-examples/tree/main/sso-node-react-pingidentity.
If the current folder isn't this example in a clone of that repo, run
`git clone https://github.com/scalekit-developers/blogops-app-examples.git` and `cd blogops-app-examples/sso-node-react-pingidentity`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** `POST /login` returns an authorize URL. Opening http://localhost:3000 and choosing Enterprise SAML stops at Scalekit's SSO simulator when you sign in with an `@example.com` address in a development environment. After you submit that form, the app opens `/dashboard`. A live Ping Identity app is a later step, not this first run.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

## Prerequisites
- Node.js and npm ([nodejs.org](https://nodejs.org/))
- A Scalekit account, development environment
- Ping Identity, only when you leave the simulator: [PingOne SSO](https://docs.pingidentity.com/pingone/getting_started_with_pingone/p1_p1sso_start.html)

## Run it yourself
Clone the repo:

```bash
git clone https://github.com/scalekit-developers/blogops-app-examples.git
cd blogops-app-examples/sso-node-react-pingidentity
```

1. In the Scalekit dashboard, add `http://localhost:3000/callback` under Authentication → Redirect URLs. The backend hard-codes that URI.
2. Copy the env file and paste the three `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID` and `SCALEKIT_CLIENT_SECRET` values. Leave `SCALEKIT_CONNECTION_ID` and `SCALEKIT_ORGANIZATION_ID` empty for the simulator.

```bash
cp .env.example .env
npm run install-all
npm start
```

3. Open http://localhost:3000. Enterprise SAML posts `{"login_method":"saml"}` to http://localhost:3001/login. Sign in with any `@example.com` address. The Test Organization sends you to the SSO simulator, then the app opens `/dashboard`.

## How it works

![user login flow](docs/assets/user-login-flow.png)

1. The React page on port 3000 offers social login or enterprise SAML.
2. The Express backend on port 3001 asks Scalekit for an authorize URL.
3. For a real Ping Identity app, Ping Identity verifies the user and can prompt for MFA. The simulator form replaces that on a development environment.
4. Scalekit returns to `http://localhost:3000/callback`. The backend exchanges the code and the page opens the dashboard.

The backend is Express in TypeScript, started with Bun. The session secret in the sample is the hard-coded string `keyboard cat`.
