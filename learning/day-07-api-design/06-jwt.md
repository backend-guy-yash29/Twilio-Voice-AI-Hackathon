# Day 7, part 6: JWT (JSON Web Tokens)

Part 5 said token-based auth puts the user's claims inside a signed token. JWT is the standard format for that token. You'll see JWTs from every identity provider, in OAuth access tokens and OpenID Connect ID tokens, and in interviews ("how does a JWT work, and how do you revoke one?").

Back to the overview: [notes.md](notes.md). Previous: [05-authentication-basics.md](05-authentication-basics.md). Next: [07-oauth2.md](07-oauth2.md).

## 1. The idea

- A JWT is a compact string with three parts separated by dots: **`header.payload.signature`**, each **base64url**-encoded.
  - **Header**: which algorithm signed it (`"alg": "HS256"`) and the type; often a key id (`kid`).
  - **Payload**: the **claims**, a JSON object of facts about the subject.
  - **Signature**: computed over `header.payload` with a key. Change one character of the header or payload and the signature no longer matches.
- **Signed, not encrypted**: anyone can base64-decode the payload and read it. Never put secrets or sensitive personal data in it. (Encrypted JWTs, JWE, exist but are rare.)
- So a JWT proves **"the issuer said this, and nobody changed it"**, and the server can check that with only a key, no database lookup.

## 2. Standard claims

- `iss` (issuer: who made it), `sub` (subject: usually the user id), `aud` (audience: which API it's meant for), `exp` (expiry, a Unix timestamp), `iat` (issued at), `nbf` (not valid before), `jti` (a unique token id, useful for revocation lists).
- Custom claims: `role`, `scope`, `tenant_id`. Keep the token small: it travels on every request.

## 3. Signing algorithms

- **HS256** (HMAC + SHA-256, symmetric): one shared secret both signs and verifies. Simple and fast, but **every service that verifies can also mint tokens**. Fine inside one service.
- **RS256 / ES256** (RSA / elliptic curve, asymmetric): the auth server signs with a **private key**; everyone else verifies with the **public key**, which can't create tokens. The standard for identity providers and microservices.
- Public keys are published as a **JWKS** (JSON Web Key Set) at a URL (`/.well-known/jwks.json`); the `kid` in the header says which key to use, which makes **key rotation** possible (publish the new key, start signing with it, retire the old one later).

## 4. Verifying a JWT properly

A server must check all of these before trusting a single claim:

1. **Signature**, with the expected key.
2. **Algorithm pinned** to what you expect (`algorithms=["RS256"]`). Never accept whatever the header says: the classic attacks are `"alg": "none"` (no signature at all) and switching RS256 to HS256 so the public key is used as an HMAC secret.
3. **`exp`** not passed (allow a few seconds of clock skew), and `nbf` reached.
4. **`iss`** is the issuer you trust, **`aud`** is your API (so a token issued for another app can't be replayed against you).
5. Then authorization: the claims (role, scope, tenant) permit this action.

- **Decoding is not verifying**: `jwt.decode(..., options={"verify_signature": False})` or base64-decoding the middle part reads claims anyone could have written.

By hand (to see that it's just base64 and an HMAC), then with PyJWT, then the checks failing as they should:

```python
import base64, hashlib, hmac, json, time
import jwt   # PyJWT

SECRET = b"change-me-to-32+-random-bytes-in-prod"

def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()

# --- By hand: header.payload.signature ---
header = {"alg": "HS256", "typ": "JWT"}
now = 1_766_640_000                               # fixed time so the output is stable
payload = {"sub": "user_42", "role": "admin", "iss": "auth.example.com",
           "aud": "voice-agent-api", "iat": now, "exp": now + 900}
signing_input = b64url(json.dumps(header, separators=(",", ":")).encode()) + "." + \
                b64url(json.dumps(payload, separators=(",", ":")).encode())
signature = b64url(hmac.new(SECRET, signing_input.encode(), hashlib.sha256).digest())
token_by_hand = signing_input + "." + signature
print(token_by_hand[:60] + "...")
# eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyXzQyIiw...

# --- With the library: same bytes ---
token_lib = jwt.encode(payload, SECRET, algorithm="HS256")
print(token_lib == token_by_hand)
# True

# Anyone can READ the payload: it's encoded, not encrypted
middle = token_by_hand.split(".")[1]
print(json.loads(base64.urlsafe_b64decode(middle + "==")))
# {'sub': 'user_42', 'role': 'admin', 'iss': 'auth.example.com', 'aud': 'voice-agent-api', 'iat': 1766640000, 'exp': 1766640900}

# Verifying = checking signature + claims (pin the algorithm!)
opts = dict(algorithms=["HS256"], audience="voice-agent-api", issuer="auth.example.com")
print(jwt.decode(token_lib, SECRET, options={"verify_exp": False}, **opts)["sub"])
# user_42

try:                                               # it was issued in 2025, so it's expired now
    jwt.decode(token_lib, SECRET, **opts)
except jwt.ExpiredSignatureError as e:
    print("rejected:", e)
# rejected: Signature has expired

forged_payload = b64url(json.dumps({**payload, "role": "superadmin"}, separators=(",", ":")).encode())
forged = token_by_hand.split(".")[0] + "." + forged_payload + "." + signature
try:
    jwt.decode(forged, SECRET, options={"verify_exp": False}, **opts)
except jwt.InvalidSignatureError as e:
    print("rejected:", e)
# rejected: Signature verification failed     <- payload edited to superadmin

none_token = b64url(b'{"alg":"none","typ":"JWT"}') + "." + middle + "."
try:                                               # the classic "alg: none" attack
    jwt.decode(none_token, SECRET, options={"verify_exp": False}, **opts)
except jwt.InvalidTokenError as e:
    print("rejected:", type(e).__name__)
# rejected: InvalidAlgorithmError            <- "none" is not in algorithms=["HS256"]
```

Asymmetric signing: the auth server holds the private key, every API server needs only the public one.

```python
import time
import jwt                    # RS256 needs: pip install "pyjwt[crypto]"
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization

# The auth server keeps the PRIVATE key; every API server only needs the PUBLIC key
private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_pem = private_key.public_key().public_bytes(
    serialization.Encoding.PEM, serialization.PublicFormat.SubjectPublicKeyInfo)

token = jwt.encode({"sub": "user_42", "exp": int(time.time()) + 900}, private_key,
                   algorithm="RS256", headers={"kid": "key-2026-12"})   # kid: which key signed it
print(jwt.get_unverified_header(token))
print(jwt.decode(token, public_pem, algorithms=["RS256"])["sub"])       # verify with public key only
# {'alg': 'RS256', 'kid': 'key-2026-12', 'typ': 'JWT'}
# user_42
```

## 5. Access tokens and refresh tokens

- A stolen JWT works until it expires, and you can't easily take it back. So keep **access tokens short** (5 to 15 minutes).
- To avoid logging in every 15 minutes, issue a **refresh token** too: long-lived (days to weeks), sent **only** to the auth server's `/token` endpoint, and **stored server-side** so it can be revoked.
- **Refresh token rotation**: every refresh returns a new refresh token and invalidates the old one. If an old one is ever used again, it was stolen: revoke the whole family and force a login.
- Flow: login → access + refresh token → call APIs with the access token → on 401 "expired", call `/token` with the refresh token → new pair → retry.

## 6. Revoking JWTs (the favourite follow-up)

"A user changed their password / was fired / reports a stolen phone. How do you kill their JWTs now?"

- **Short expiry** limits the damage window (the baseline answer).
- **Revoke refresh tokens** so no new access tokens are issued.
- **Deny-list** by `jti` (or by user) in Redis until the token's `exp`: checked on every request. This reintroduces a lookup, but only for a small, short-lived set.
- **Token version / "valid after"** per user: store `tokens_valid_after` on the user; reject tokens with `iat` before it. One lookup per request, often cached.
- **Introspection / opaque tokens**: for high-security systems, use random tokens the API checks with the auth server each time (or every few seconds), giving instant revocation at the cost of a lookup. That's essentially sessions again: the trade-off from part 5.

## 7. Where to store tokens on the client

- **Browser**:
  - `localStorage` / `sessionStorage`: easy, but any XSS script can read and steal the token.
  - **`HttpOnly`, `Secure`, `SameSite` cookie**: JavaScript can't read it (safe from XSS theft) but the browser sends it automatically (handle CSRF with SameSite + a CSRF token).
  - In memory only (lost on refresh), with the refresh token in an HttpOnly cookie: a common SPA pattern.
  - Many teams now prefer a **backend-for-frontend**: the browser holds only a session cookie; the backend keeps the tokens.
- **Mobile**: the OS secure store (Keychain on iOS, Keystore on Android).
- **Servers**: environment variables or a secret manager; never in code or logs.

## 8. When not to use JWTs

- A single web app with one backend: plain server sessions are simpler and revoke instantly.
- When you need instant revocation on every request anyway.
- When the claims change often (roles updated every minute): the token goes stale until it expires.
- JWTs shine for **stateless verification across many services**, mobile clients, and **federated identity** (OAuth / OIDC providers issuing tokens your API trusts).

## 9. In the voice agent

- The hackathon build doesn't need user logins: Twilio is verified by signature, your outbound calls use API keys.
- Where JWTs would appear: a web dashboard where users sign in with Google (an OIDC **ID token** is a JWT), or short-lived tokens your server issues to a browser client for a voice session.
- One real pattern from Day 6: realtime speech APIs have the backend mint a **short-lived client token** so the browser can connect directly without ever seeing the long-lived API key. Same idea as an access token.

## Quick revision

- JWT = base64url `header.payload.signature`; signed, not encrypted; anyone can read the payload.
- Claims: `iss`, `sub`, `aud`, `exp`, `iat`, `nbf`, `jti` + small custom ones.
- HS256 = shared secret (anyone who verifies can mint); RS256 / ES256 = private signs, public verifies; JWKS + `kid` for rotation.
- Verify: signature, pinned algorithm (no `none`, no RS→HS switch), `exp` / `nbf`, `iss`, `aud`; then authZ. Decoding ≠ verifying.
- Short access tokens + server-tracked refresh tokens with rotation and reuse detection.
- Revocation: short expiry, revoke refresh tokens, `jti` deny-list, per-user valid-after, or opaque tokens + introspection.
- Browser storage: HttpOnly cookie (CSRF care) vs localStorage (XSS risk); BFF pattern; mobile secure storage.
