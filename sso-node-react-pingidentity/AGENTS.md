# AGENTS.md: Scalekit SSO with Ping Identity, Node and React (sso-node-react-pingidentity)

Express (TypeScript, run by Bun) and Create React App that signs users in with Scalekit SSO. The React page offers a social login and an enterprise SAML login aimed at Ping Identity. Entry point: `backend/index.ts`.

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
| Login request | `POST http://localhost:3001/login {"login_method":"saml"}` |
| Scopes | `openid profile email` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

The redirect URI is hard-coded in `backend/routes/index.ts`. It is not an env var. A real Ping Identity SAML app is [PingOne SSO](https://docs.pingidentity.com/pingone/getting_started_with_pingone/p1_p1sso_start.html). The safe first run is the simulator in a development environment, not that Ping Identity app. Leave `SCALEKIT_CONNECTION_ID` and `SCALEKIT_ORGANIZATION_ID` empty for the simulator.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |
| `SCALEKIT_CONNECTION_ID` | Optional Ping Identity connection id. Leave the empty sample in step 2 | no |
| `SCALEKIT_ORGANIZATION_ID` | Optional organization id. Leave the empty sample in step 2 | no |
| `PORT` | Listen port. Sample `3001`. The redirect URI does not follow it | yes |

## Setup and run (from this folder)
```bash
npm run install-all
npm start
```

## Expected output
`Server is running on port 3001` from the backend, and the React app on http://localhost:3000. `POST /login` with `{"login_method":"saml"}` returns `{"authorizationUrl":"https://<your-env>/oauth/authorize?…"}`. Opening http://localhost:3000 and choosing Enterprise SAML follows that URL. After the simulator login, `/callback` stores the profile and opens `/dashboard`.

## Scalekit calls
`new ScalekitClient(envUrl, clientId, clientSecret)` from `@scalekit-sdk/node` 2.x, built when `backend/routes/index.ts` loads. `getAuthorizationUrl(redirectUri, options)`, `authenticateWithCode(code, redirectUri)`. The code sets no scopes, so the SDK sends `openid profile email`. `login_method` `saml` sends `organizationId` and `connectionId`. Any other value is sent as `provider`.

## How to adapt
- Add a scope: pass `scopes` on the `getAuthorizationUrl` options in `backend/routes/index.ts`. Unset, the SDK sends `openid profile email`.
- Force a Ping Identity connection: set `SCALEKIT_CONNECTION_ID` and `SCALEKIT_ORGANIZATION_ID`, then post `{"login_method":"saml"}`.
- Social login: post `{"login_method":"google"}` (or another provider name). That sets `provider` and does not send the two ids.

## Gotchas
- `redirect_uri` mismatch: the Redirect URI in the dashboard must be exactly `http://localhost:3000/callback`, including the port and path.
- That URI is hard-coded. Changing `PORT` does not change it, and CORS allows only `http://localhost:3000`.
- The session secret is hard-coded to `keyboard cat` in `backend/index.ts` and `backend/routes/index.ts`. Leave it for this example.
- `npm start` in `backend/` runs `bun --env-file=../.env index.ts`. A plain `bun index.ts` from `backend/` does not read this folder's `.env`.
- Step 2 stays at 3 only when `SCALEKIT_CONNECTION_ID` and `SCALEKIT_ORGANIZATION_ID` stay at their empty samples. Empty values are left off the authorize URL.
