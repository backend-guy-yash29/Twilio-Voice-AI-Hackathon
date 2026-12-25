# Day 7, part 7: OAuth 2.0 and OpenID Connect (the essentials)

API keys (part 5) identify **your app**. But often an app needs to act **on behalf of a user** on another service: "let this scheduling agent read my Google Calendar". You must not hand it your Google password. OAuth 2.0 is the standard for granting that limited access; OpenID Connect adds "log in with Google" on top. This file covers the foundation and the flows you'll be asked about, not every corner of the specs.

Back to the overview: [notes.md](notes.md). Previous: [06-jwt.md](06-jwt.md). Next: [08-rate-limiting.md](08-rate-limiting.md).

## 1. The problem OAuth solves

- Before OAuth, apps asked for your password to another site and logged in as you: full access, no way to limit it, no way to revoke one app without changing your password.
- OAuth instead gives the app an **access token**: limited to certain **scopes** (read calendar, not delete email), limited in time, revocable per app, and the app **never sees your password**.
- OAuth 2.0 is about **authorization** (delegated access). It does not tell the app who you are; that's OpenID Connect (section 5).

## 2. The four roles

- **Resource owner**: the user who owns the data (you).
- **Client**: the app that wants access (the scheduling agent).
- **Authorization server**: issues tokens after the user agrees (Google's accounts server, Auth0, Okta, Cognito).
- **Resource server**: the API holding the data, which accepts the tokens (Google Calendar API).
- Plus **scopes** (what's being asked for: `calendar.readonly`), the **consent screen** (the user approves), the **redirect URI** (where the user is sent back, registered in advance), and the **client id** / **client secret** (identify the app).

## 3. Authorization code flow with PKCE (the one to know)

The standard flow for web apps, mobile apps and SPAs. Step by step:

1. The app sends the user's browser to the authorization server: `GET /authorize?response_type=code&client_id=...&redirect_uri=...&scope=calendar.readonly&state=<random>&code_challenge=<hash>&code_challenge_method=S256`.
2. The user logs in **on the authorization server's own page** (the app never sees the password) and approves the scopes.
3. The authorization server redirects back to `redirect_uri?code=<short-lived code>&state=<same random>`.
4. The app checks `state` matches what it sent (stops CSRF / login-swapping attacks), then **exchanges the code** for tokens with a back-channel request: `POST /token` with the code, redirect URI, client id, the **`code_verifier`**, and (for server apps) the client secret.
5. The authorization server returns an **access token** (often a JWT, part 6), a **refresh token**, and with OIDC an **ID token**.
6. The app calls the resource server with `Authorization: Bearer <access token>`.

- **Why a code, then a token?** The code travels through the browser (visible in URLs and history); the token is fetched directly server to server, so it never passes through the browser's address bar.
- **PKCE** (Proof Key for Code Exchange): the app makes a random `code_verifier`, sends only its SHA-256 hash (`code_challenge`) in step 1, and sends the verifier itself in step 4. Someone who steals the code can't exchange it without the verifier. Required for mobile apps and SPAs (they can't keep a client secret) and recommended for everyone.

```python
import base64, hashlib, secrets

code_verifier = secrets.token_urlsafe(64)[:64]        # random secret, stays in the app
code_challenge = base64.urlsafe_b64encode(
    hashlib.sha256(code_verifier.encode()).digest()).rstrip(b"=").decode()
print(len(code_verifier), code_challenge[:12] + "...")
# 64 4wRYz8DHyI28...      <- different on every run

# RFC 7636's own test vector, to check the method
v = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
print(base64.urlsafe_b64encode(hashlib.sha256(v.encode()).digest()).rstrip(b"=").decode())
# E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM   <- matches the spec's expected challenge
```

Step 4, the code exchange: raw HTTP, then the same with a client library (not run here: needs a registered app; the endpoint is an example):

```python
import httpx
r = httpx.post("https://auth.example.com/oauth/token", data={
    "grant_type": "authorization_code",
    "code": code_from_redirect,
    "redirect_uri": "https://agent.example.com/callback",
    "client_id": "agent-app",
    "code_verifier": code_verifier,
}, auth=("agent-app", CLIENT_SECRET))          # confidential clients also authenticate
tokens = r.json()   # {"access_token": "...", "token_type": "Bearer", "expires_in": 3600, "refresh_token": "...", "id_token": "..."}
```

```python
from authlib.integrations.httpx_client import OAuth2Client     # pip install authlib
client = OAuth2Client("agent-app", CLIENT_SECRET, code_challenge_method="S256",
                      redirect_uri="https://agent.example.com/callback", scope="calendar.readonly")
url, state = client.create_authorization_url("https://auth.example.com/authorize", code_verifier=code_verifier)
# ... send the user to url, receive the redirect ...
tokens = client.fetch_token("https://auth.example.com/oauth/token",
                            authorization_response=redirect_url, code_verifier=code_verifier)
```

## 4. The other grant types, briefly

- **Client credentials**: no user involved; a backend service gets a token for **itself** with its client id + secret (`grant_type=client_credentials`). The standard for service-to-service and machine APIs.
- **Refresh token grant**: trade a refresh token for a new access token (with rotation, part 6).
- **Device code**: for devices with no browser or keyboard (TVs, CLIs): the device shows a code, the user approves on their phone, the device polls for the token.
- **Deprecated, don't use**: **implicit** (tokens returned in the URL fragment; leaked easily, replaced by code + PKCE) and **password / ROPC** (the app collects the user's password, which defeats the point).

## 5. OpenID Connect (OIDC): logging in

- **OIDC** is a thin layer on OAuth 2.0 for **authentication**: add the `openid` scope and the authorization server also returns an **ID token**, a JWT saying **who the user is** (`sub`, `email`, `name`, `iss`, `aud` = your client id, `exp`, `nonce`).
- **ID token vs access token**:
  - ID token: for **your app**, to know who logged in. Verify it (signature against the provider's JWKS, `iss`, `aud`, `exp`, `nonce`) and never send it to APIs.
  - Access token: for the **API**, to authorize calls. Your app shouldn't need to read it.
- "Log in with Google / GitHub / Microsoft" is OIDC. Enterprise single sign-on uses OIDC or the older XML-based SAML.
- Discovery: providers publish their endpoints and keys at `/.well-known/openid-configuration`.

## 6. Common mistakes (interview follow-ups)

- Not checking `state` (CSRF), not using PKCE, loose redirect URI matching (open redirects that leak codes).
- Using an access token as proof of login, or accepting ID tokens issued to another client (`aud` not checked).
- Asking for broad scopes "just in case"; storing tokens unencrypted; long-lived access tokens with no refresh rotation.
- Building your own authorization server instead of using a provider.

## 7. In the voice agent and AI engineering

- Not needed for the hackathon's core loop.
- **Agents acting for users** is where it matters: an agent that books into the caller's Google Calendar or files a ticket in their Jira needs an OAuth access token for that user with narrow scopes, stored securely and refreshed. Connectors in AI products (and MCP servers' remote auth) use the authorization code flow with PKCE for exactly this.
- **Machine-to-machine**: your services calling each other can use client credentials instead of shared long-lived keys.

## Quick revision

- OAuth 2.0 = delegated, scoped, time-limited, revocable access without sharing passwords. Authorization, not authentication.
- Roles: resource owner, client, authorization server, resource server; scopes; redirect URI; consent.
- Authorization code + PKCE: redirect to authorize → user consents → code back with `state` → back-channel exchange with `code_verifier` → access (+ refresh, + ID) token.
- Client credentials for service-to-service; refresh grant; device code; implicit and password grants are deprecated.
- OIDC adds the ID token (a JWT about the user) for login; ID token for your app, access token for APIs.
- Mistakes: no state, no PKCE, loose redirect URIs, wrong token for the job, broad scopes.
