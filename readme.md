# NAM API Demo

A small Node.js/Express app that shows how to integrate Micro Focus/NetIQ Access Manager (NAM) as an OAuth 2.0 / OpenID Connect provider with an API gateway. It signs a user in through NAM, shows the decoded tokens, and calls gateway-protected APIs with the access token. Written in 2020; the included gateway sample is for MuleSoft.

## How it works

1. `GET /` serves `html/index.html`, replacing every `{{NAME}}` placeholder with the matching environment variable.
2. Each **authenticate** button sends the browser to NAM's `/authz` endpoint (authorization code flow, `response_mode=fragment`, `prompt=login`) with scopes `openid profile`. The "Basic" button adds `http://myapp.com/scp/silver`; the "Elevated" button adds that and `http://myapp.com/scp/gold`.
3. The page posts the returned code to `POST /getAccessToken`. The server exchanges it at `<ISSUER>/token` with the client secret, keeps the access token in the server-side session, verifies both tokens with `@pointblue/jwt-verifier`, and returns the tokens and their claims to the browser for display.
4. `POST /getData` calls `<GATEWAY_URI>/<endpoint>` with `Authorization: Bearer <access token>`. The demo endpoints are `authors` (basic) and `astronauts` (elevated), so the gateway can allow or deny each call by scope. A 401 or 403 is shown as "unauthorized" or "forbidden".
5. `POST /endSession` drops the server-side access token.

`gateways/mulesoft/mulesoft-DemoWS.raml` is the RAML for the two demo resources.

## Configuration

Copy `settings.env` to `.env` (the app loads `.env` through `dotenv`) and set:

| Variable | Purpose |
|---|---|
| `ISSUER` | NAM OAuth issuer, for example `https://<idp>/nidp/oauth/nam` |
| `CLIENT_ID` / `CLIENT_SECRET` | The OAuth client registered in NAM |
| `REDIRECT_URI` | Where NAM returns the code, for example `http://localhost:8080` |
| `GATEWAY` | Gateway type shown on the page (`MULESOFT`) |
| `GATEWAY_URI` | Base URL of the gateway proxy |
| `AUD`, `PROXY_URI` | Present in the template but not used by the code |
| `PORT` | Listen port |
| `SESSION_SECRET`, `SESSION_MAX_AGE` | Express session settings (max age in ms) |

## Running

```
npm install
node app.js
```

## Notes

- Access tokens, ID tokens and authorization codes are written to the console, and tokens are sent to the browser on purpose for the demo.
- The page template is filled from *all* environment variables, so any `{{NAME}}` added to `index.html` will expose that value, secrets included.
- Request errors are thrown inside callbacks and will crash the process.
- Uses the deprecated `request` package.
