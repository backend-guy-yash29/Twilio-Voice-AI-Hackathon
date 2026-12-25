# Day 7, part 5: Authentication basics: who are you, and what may you do?

Every API call raises two questions: **who is calling** and **are they allowed to do this**. This part covers the difference, the two ways to remember a logged-in user (sessions and tokens), and API keys, the simplest credential and the one your agent's backend will use most.

Back to the overview: [notes.md](notes.md). Previous: [04-designing-a-good-rest-api.md](04-designing-a-good-rest-api.md). Next: [06-jwt.md](06-jwt.md).

## 1. Authentication vs authorization

- **Authentication (authN)**: proving **who** you are. Password, API key, token, certificate, a signed webhook.
- **Authorization (authZ)**: deciding **what** you may do, now that we know who you are. "Can user 42 read call CA123? Can this key create calls?"
- AuthN comes first; authZ needs its answer. Failing each has its own status code:
  - No or invalid credentials → **401 Unauthorized** (badly named: it means unauthenticated). Include a `WWW-Authenticate` header saying which scheme to use.
  - Valid identity, not allowed → **403 Forbidden**. (Or 404 when you don't want to reveal the resource exists.)
- AuthZ models worth naming:
  - **RBAC** (role-based): users have roles (admin, agent-editor, viewer); roles have permissions.
  - **ABAC** (attribute-based): rules on attributes ("owner of the resource", "same tenant", "business hours").
  - **Scopes**: a credential carries a list of allowed actions (`calls:read`, `calls:write`); common for API keys and OAuth tokens.
  - **Tenant isolation**: in a multi-tenant SaaS, every query is filtered by the caller's tenant. Forgetting this is the classic data-leak bug (IDOR: changing `/calls/123` to `/calls/124` shows someone else's call).
- Rule: **check authorization on the server for every request and every object**, never only in the UI.

## 2. Remembering a user: sessions vs tokens

HTTP is stateless (part 2), so after login the client must prove who it is on every request. Two families of solutions:

### Session-based (stateful)

- On login the server creates a **session record** (user id, role, expiry) in its store (Redis, a DB) and gives the browser a random, meaningless **session id** in a cookie.
- Every request sends the cookie; the server **looks up** the session.
- Pros: **instant revocation** (delete the record: logout, "log out all devices", ban); small cookie; server controls everything.
- Cons: a lookup on every request; the session store must be shared by all servers (or sticky sessions); cookies bring **CSRF** risk (another site can make the browser send your cookie), handled with `SameSite` cookies and CSRF tokens.
- Cookie flags that matter: `HttpOnly` (JavaScript can't read it, so XSS can't steal it), `Secure` (HTTPS only), `SameSite=Lax` or `Strict` (not sent on most cross-site requests).

```python
import secrets
from fastapi import Cookie, FastAPI, HTTPException, Response
from fastapi.testclient import TestClient

app = FastAPI()
sessions: dict[str, dict] = {}         # production: Redis, with a TTL

@app.post("/login")
def login(response: Response):
    sid = secrets.token_urlsafe(32)     # random, meaningless id; the data stays on the server
    sessions[sid] = {"user": "yash", "role": "admin"}
    response.set_cookie("sid", sid, httponly=True, secure=True, samesite="lax", max_age=3600)
    return {"ok": True}

@app.get("/me")
def me(sid: str | None = Cookie(default=None)):
    if sid not in sessions:
        raise HTTPException(401, "not logged in")
    return sessions[sid]

@app.post("/logout")
def logout(response: Response, sid: str | None = Cookie(default=None)):
    sessions.pop(sid, None)             # instant revocation: delete the server-side record
    response.delete_cookie("sid")
    return {"ok": True}

c = TestClient(app, base_url="https://testserver")
c.post("/login")
print(c.get("/me").json())
# {'user': 'yash', 'role': 'admin'}
c.post("/logout")
print(c.get("/me").status_code)
# 401                 <- revoked the moment the record was deleted
```

### Token-based (stateless)

- On login the server issues a **signed token** that itself contains the claims (user id, role, expiry). The client sends it on every request, usually as `Authorization: Bearer <token>`.
- The server **verifies the signature** and reads the claims. **No lookup**, no shared store: any server, or another service, can check it with just the key. The common format is **JWT** (part 6).
- Pros: scales easily; works across services and domains; good for mobile apps and service-to-service calls.
- Cons: **hard to revoke** before it expires (it's valid until `exp` wherever it goes); bigger than a session id; if stored in browser JavaScript storage, XSS can steal it.
- The usual compromise: **short-lived access tokens** (5 to 15 minutes) plus a long-lived **refresh token** that the server *does* track and can revoke (part 6).

| | Sessions | Tokens (JWT) |
| --- | --- | --- |
| State lives | On the server (store) | In the token (client holds it) |
| Per-request cost | Store lookup | Signature check (CPU only) |
| Revocation | Instant | Hard: wait for expiry, or keep a deny-list |
| Scaling across servers | Needs a shared store | Nothing shared but the key |
| Typical client | Browser web app (cookie) | Mobile apps, SPAs, service-to-service |
| Main risk | CSRF (cookie sent automatically) | Theft + can't revoke quickly |

## 3. API keys

- An **API key** is a long random secret that identifies a **project or account**, not a logged-in person. The standard credential for server-to-server APIs: Twilio (Account SID + auth token), OpenAI, Anthropic, Stripe.
- How to do them properly:
  - **Generate** with a secure random source (`secrets.token_urlsafe`), with a readable prefix (`sk_live_`, `sk_test_`) so leaked keys are easy to spot by secret scanners.
  - **Show once, store only a hash** (SHA-256 is fine for high-entropy keys). A database leak then doesn't leak usable keys.
  - Send in a **header** (`X-API-Key` or `Authorization: Bearer ...`), never in the URL (URLs end up in logs and browser history).
  - Attach **scopes** and a tenant to each key; support **multiple keys** per account so they can be **rotated** without downtime, plus **revocation** and **expiry**.
  - Use them for **rate limiting and usage metering** (part 8): the key is the identity you count against.
  - **Never ship a secret key to a browser or mobile app.** Anyone can extract it. The client talks to your backend; your backend holds the key (this is exactly why the voice agent's LLM key lives on your server).
- Limits: a key is a bearer secret (whoever has it is "you"), has no user identity, and usually doesn't expire by itself. For acting on behalf of a user, use OAuth (part 7).

```python
import hashlib, hmac, secrets
from fastapi import Depends, FastAPI, HTTPException, Security
from fastapi.security import APIKeyHeader
from fastapi.testclient import TestClient

# Issuing a key: show it to the customer ONCE, store only its hash
raw_key = "sk_live_" + secrets.token_urlsafe(24)
API_KEYS = {  # sha256(key) -> who owns it and what it may do
    hashlib.sha256(raw_key.encode()).hexdigest(): {"tenant": "acme", "scopes": {"calls:read"}},
}

api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)

def authenticate(key: str | None = Security(api_key_header)) -> dict:     # WHO are you?
    if key is None:
        raise HTTPException(401, "missing API key", headers={"WWW-Authenticate": "ApiKey"})
    digest = hashlib.sha256(key.encode()).hexdigest()
    for stored, principal in API_KEYS.items():
        if hmac.compare_digest(stored, digest):
            return principal
    raise HTTPException(401, "invalid API key", headers={"WWW-Authenticate": "ApiKey"})

def require(scope: str):                                                  # WHAT may you do?
    def check(principal: dict = Depends(authenticate)) -> dict:
        if scope not in principal["scopes"]:
            raise HTTPException(403, f"key lacks scope {scope}")
        return principal
    return check

app = FastAPI()

@app.get("/calls")
def list_calls(p: dict = Depends(require("calls:read"))):
    return {"tenant": p["tenant"], "calls": []}       # only this tenant's data

@app.post("/calls")
def create_call(p: dict = Depends(require("calls:write"))):
    return {"ok": True}

c = TestClient(app)
print(c.get("/calls").status_code)                                    # no key
# 401
print(c.get("/calls", headers={"X-API-Key": "sk_live_wrong"}).status_code)
# 401
print(c.get("/calls", headers={"X-API-Key": raw_key}).json())
# {'tenant': 'acme', 'calls': []}
print(c.post("/calls", headers={"X-API-Key": raw_key}).status_code)   # known, but not allowed
# 403
```

Sending a key, raw HTTP and with a client library (Twilio uses HTTP Basic auth: the Account SID as username, the auth token or an API key secret as password; not run here, needs an account):

```bash
curl -u "$TWILIO_ACCOUNT_SID:$TWILIO_AUTH_TOKEN" \
  "https://api.twilio.com/2010-04-01/Accounts/$TWILIO_ACCOUNT_SID/Calls.json?PageSize=5"
# Basic auth = header "Authorization: Basic base64(sid:token)"
```

```python
import os
from twilio.rest import Client
client = Client(os.environ["TWILIO_ACCOUNT_SID"], os.environ["TWILIO_AUTH_TOKEN"])   # builds the same header
for call in client.calls.list(limit=5):
    print(call.sid, call.status)
```

## 4. Other credentials you should recognise

- **HTTP Basic auth**: `Authorization: Basic base64(user:password)`. Only safe over HTTPS; fine for server-to-server with API secrets (Twilio).
- **HMAC request signing**: the client signs each request with a secret (AWS SigV4, webhook signatures from Day 6 part 5). The secret never travels, and a captured request can't be altered.
- **mTLS** (mutual TLS): both sides present certificates. Used between internal services and in banking.
- **OAuth 2.0 access tokens** and **OpenID Connect ID tokens**: part 7.
- **Service-to-service**: short-lived tokens from an identity provider (workload identity, OAuth client credentials) or mTLS rather than long-lived shared keys.

## 5. In the voice agent

- **Inbound from Twilio**: authenticated by signature (Day 6 part 5), not an API key.
- **Outbound to Twilio and the LLM**: API keys from environment variables, held only on the server, never logged.
- **Your own tool or admin endpoints**: an API key per client with scopes, hashed at rest; a dashboard for humans would use sessions or OAuth sign-in.
- **AuthZ inside tools**: the agent acts for a specific caller, so a tool like `get_booking(id)` must check the booking belongs to that caller's phone number or account, or the model can be talked into reading someone else's data.

## Quick revision

- AuthN = who you are (401 when missing / invalid). AuthZ = what you may do (403). Check authZ on every request and object; tenant isolation; RBAC, ABAC, scopes.
- Sessions: server-side record + random cookie id; instant revocation; needs a shared store; CSRF (SameSite, HttpOnly, Secure).
- Tokens: signed, self-contained, stateless, scale easily, hard to revoke; short access tokens + revocable refresh tokens.
- API keys: random, prefixed, shown once, stored hashed, sent in headers, scoped, rotatable, revocable; never in browsers or apps; the identity for rate limits.
- Also: Basic auth, HMAC signing, mTLS, OAuth / OIDC.
