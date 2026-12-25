# Day 6, part 1: Just enough networking

Every pattern in this folder (polling, SSE, WebSockets, webhooks) is built on the same few pieces: an address, a TCP connection, TLS on top, and HTTP messages on top of that. This file covers only those pieces. The full networking deep dive stays in the system design plan.

Back to the overview: [notes.md](notes.md). Next: [02-request-response-and-polling.md](02-request-response-and-polling.md).

## 1. Client and server

- A **server** is a program that waits for others to talk to it. A **client** is a program that starts the conversation.
- "Server" is a role, not a machine. Your FastAPI app is a server to Twilio, and a client to the LLM API in the same second.
- The core limit to remember for this whole day: **in plain HTTP only the client can start a conversation.** The server can only answer. Every pattern in this folder is a way to deal with that limit when the server has news first.

## 2. IP address and port

- An **IP address** says which machine. IPv4 looks like `142.250.183.14`; IPv6 is longer (`2404:6800:...`). `127.0.0.1` (localhost) means "this same machine".
- A **port** (0 to 65535) says which program on that machine. One machine runs many servers, each listening on its own port.
- Well-known ports: 80 HTTP, 443 HTTPS (and secure WebSockets), 22 SSH, 5432 Postgres, 6379 Redis. uvicorn defaults to 8000.
- A connection is identified by four things: **client IP, client port, server IP, server port**. The client's port is picked at random by the OS for each new connection (the "ephemeral" port). That's why one server port can hold thousands of connections at once.

## 3. DNS: names to addresses

- Humans use names (`api.openai.com`); the network needs IP addresses. **DNS** turns one into the other.
- The lookup chain: your machine's cache, then a **resolver** (your ISP's or 8.8.8.8), which asks the **root** servers, then the **TLD** servers (`.com`), then the domain's **authoritative** server, which has the answer.
- Each answer carries a **TTL** (time to live): how long anyone may cache it. That's why a DNS change can take a while to reach everyone: old answers are still cached until their TTL runs out.
- Record types worth knowing: **A** (name to IPv4), **AAAA** (IPv6), **CNAME** (alias to another name), **MX** (mail), **TXT** (verification strings).
- System design angle: DNS can return different IPs to different users, which is one simple way to spread load across regions (GeoDNS).

```python
import socket
# DNS: name -> IP address (the same call every HTTP client makes first)
for family, _, _, _, addr in socket.getaddrinfo("localhost", 8000, type=socket.SOCK_STREAM):
    print(family.name, addr)
# AF_INET ('127.0.0.1', 8000)
```

## 4. TCP: a reliable byte pipe

- **TCP** gives two programs a connection that behaves like a pipe of bytes: everything arrives, in order, with no duplicates.
- How it gets there:
  - **Handshake first** (SYN, SYN-ACK, ACK): one round trip before any data. That round trip is pure waiting, which is why reusing connections matters (section 7).
  - **Sequence numbers** on every byte, so the receiver can put them in order and spot gaps.
  - **ACKs and retransmission**: anything not acknowledged gets sent again.
  - **Flow control**: the receiver says how much it can take, so a fast sender can't drown a slow receiver.
  - **Congestion control**: the sender slows down when the network looks overloaded.
- The cost: when one packet is lost, everything behind it waits until it's resent. This is **head-of-line blocking**, and it comes back in section 8.
- TCP is a **stream**, not messages. If you send "hello" then "world", the other side may read "hellowor" then "ld". Protocols on top (HTTP, WebSocket frames) add their own message boundaries.
- A **socket** is the program's handle on one connection. Below: a server and a client talking HTTP over a raw TCP socket, written by hand, so you can see that HTTP is just text in an agreed format.

```python
import socket, threading

srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)    # SOCK_STREAM = TCP
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(("127.0.0.1", 8000))      # IP + port = where the server listens
srv.listen()

def serve_one():
    conn, client_addr = srv.accept()            # TCP handshake already done here
    request = conn.recv(4096).decode()
    print("server got:", request.splitlines()[0])
    body = "hello"
    conn.sendall(
        b"HTTP/1.1 200 OK\r\n"
        b"Content-Type: text/plain\r\n"
        + f"Content-Length: {len(body)}\r\n\r\n{body}".encode()
    )
    conn.close()

threading.Thread(target=serve_one).start()

# The client: open a TCP connection, write an HTTP request by hand
c = socket.create_connection(("127.0.0.1", 8000))
c.sendall(b"GET /hello HTTP/1.1\r\nHost: localhost\r\nAccept: text/plain\r\n\r\n")
print(c.recv(4096).decode())
c.close()
# server got: GET /hello HTTP/1.1
# HTTP/1.1 200 OK
# Content-Type: text/plain
# Content-Length: 5
#
# hello
```

## 5. UDP: fire and forget

- **UDP** sends independent packets (datagrams). No handshake, no ordering, no retransmission. A lost packet is simply gone.
- Why anyone wants that: for live audio and video, a late packet is useless. Better to skip it than to freeze everything behind it waiting for a resend (TCP's head-of-line blocking).
- Uses: live voice and video (WebRTC, the phone network side of Twilio), online games, DNS queries, and QUIC (HTTP/3), which builds its own reliability on top of UDP.
- UDP keeps message boundaries: one `sendto` is one datagram on the other side.

```python
import socket
rx = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)    # SOCK_DGRAM = UDP
rx.bind(("127.0.0.1", 9999))
tx = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
tx.sendto(b"audio-chunk-1", ("127.0.0.1", 9999))         # no connect, no handshake
tx.sendto(b"audio-chunk-2", ("127.0.0.1", 9999))
print(rx.recvfrom(1024)[0])    # b'audio-chunk-1'
print(rx.recvfrom(1024)[0])    # b'audio-chunk-2'
# On localhost nothing is lost; over a real network either one might never arrive.
```

| | TCP | UDP |
| --- | --- | --- |
| Setup | Handshake (1 round trip) | None |
| Delivery | All bytes, in order | Best effort, may lose or reorder |
| Shape | Byte stream | Separate datagrams |
| Use when | Correctness matters: HTTP, WebSockets, DB connections | Freshness matters: live media, games, DNS |

## 6. TLS: privacy and proof of identity

- Plain TCP is readable by anyone on the path (same wifi, the ISP). **TLS** wraps the connection so it is:
  - **Encrypted**: nobody in between can read it.
  - **Authenticated**: the server proves it really is `api.twilio.com` with a **certificate** signed by a trusted **certificate authority (CA)**.
  - **Tamper-proof**: any change in transit is detected.
- **HTTPS** = HTTP inside TLS. **WSS** (`wss://`) = WebSocket inside TLS. Twilio only connects to `https://` webhooks and `wss://` WebSockets in production.
- The TLS 1.3 handshake in one breath: client says hello with the cipher suites it supports and a key share; server answers with its certificate and its key share; both compute the same secret key; the rest is encrypted with fast symmetric crypto. It costs **one extra round trip** on a new connection (on top of TCP's).
- Why two kinds of crypto: asymmetric (public/private keys) is slow but lets strangers agree on a secret safely; symmetric (one shared key) is fast for the actual data.
- **TLS termination**: in production, a load balancer often does the TLS work and forwards plain HTTP inside the private network. Your FastAPI app then sees `http://`, which matters for webhook signatures (part 5).

```python
# What every HTTPS client does under the hood (not run here: needs internet access)
import socket, ssl
ctx = ssl.create_default_context()                    # trusts the OS's CA list
with socket.create_connection(("api.twilio.com", 443)) as raw:
    with ctx.wrap_socket(raw, server_hostname="api.twilio.com") as tls:
        print(tls.version())                          # e.g. TLSv1.3
        print(tls.getpeercert()["subject"])           # who the certificate says this is
```

## 7. One HTTP request, start to finish

- What happens when your agent calls `https://api.openai.com/v1/chat/completions`:
  1. **DNS** lookup for the name (often cached).
  2. **TCP** handshake with that IP on port 443 (1 round trip).
  3. **TLS** handshake (1 more round trip on TLS 1.3).
  4. Client sends the **request**: a request line, headers, a blank line, an optional body.
  5. Server sends the **response**: a status line, headers, a blank line, a body.
  6. The connection is **kept open** for the next request, or closed.
- Request shape: `POST /v1/chat/completions HTTP/1.1`, then headers like `Host`, `Authorization: Bearer ...`, `Content-Type: application/json`, `Content-Length: 123`, then the JSON body.
- Response shape: `HTTP/1.1 200 OK`, then headers like `Content-Type`, `Content-Length` (or `Transfer-Encoding: chunked` when the size isn't known up front, as in streaming), then the body.
- **Headers** carry everything that isn't the payload: auth, content type, caching rules, cookies, rate-limit counters, request ids for tracing.
- **Statelessness**: HTTP itself remembers nothing between requests. Each one carries everything the server needs (the token, the ids). This is what lets any server behind a load balancer handle any request.

### Keep-alive: reusing the connection

- Steps 2 and 3 cost two round trips before a single byte of your request moves. On a 100 ms link that's 200 ms of nothing.
- **Keep-alive** (default in HTTP/1.1) keeps the TCP + TLS connection open so the next request skips both handshakes. HTTP clients do this with a **connection pool**.
- Practical rule for the agent: create one `httpx.AsyncClient` (or one SDK client) at startup and reuse it. Creating a client per request throws the pool away and pays the handshakes every time.

```python
import http.client, threading
from http.server import HTTPServer, BaseHTTPRequestHandler

class H(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"          # keep-alive on by default in 1.1
    def do_GET(self):
        body = f"you came from port {self.client_address[1]}".encode()
        self.send_response(200)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)
    def log_message(self, *a): pass

server = HTTPServer(("127.0.0.1", 8001), H)
threading.Thread(target=server.serve_forever, daemon=True).start()

conn = http.client.HTTPConnection("127.0.0.1", 8001)
for path in ["/a", "/b"]:
    conn.request("GET", path)          # same TCP connection both times
    print(conn.getresponse().read().decode())
conn.close()
# you came from port 55176
# you came from port 55176     <- same client port: the connection was reused

for path in ["/a", "/b"]:              # a new connection per request
    c = http.client.HTTPConnection("127.0.0.1", 8001)
    c.request("GET", path, headers={"Connection": "close"})
    print(c.getresponse().read().decode())
    c.close()
# you came from port 55184
# you came from port 55188     <- new port each time: a new handshake each time
# (the port numbers differ on every run; what matters is same vs different)
```

## 8. HTTP/1.1 vs HTTP/2 vs HTTP/3

- **HTTP/1.1** (1997): text format, keep-alive. One request at a time per connection; the next waits for the previous response. Browsers open about 6 connections per site to get around it.
- **HTTP/2** (2015): same methods, headers and status codes, but a **binary** format with **multiplexing**: many requests and responses share one connection as interleaved **streams**. Also **header compression** (HPACK). gRPC runs on HTTP/2.
  - Remaining problem: it still runs on TCP. One lost packet stalls **every** stream on that connection (TCP head-of-line blocking).
- **HTTP/3** (2022): HTTP over **QUIC**, which runs on **UDP**. QUIC does reliability per stream, so a lost packet only stalls its own stream. It merges the transport and TLS handshakes (1 round trip, 0 for repeat visits), and a connection survives a network change (wifi to mobile) because it's identified by an id, not by IP and port.
- What doesn't change across versions: the meaning of methods, status codes and headers. Your FastAPI code is the same; the server and proxies handle the version.

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
| --- | --- | --- | --- |
| Transport | TCP | TCP | QUIC over UDP |
| Format | Text | Binary frames | Binary frames |
| Requests per connection at once | 1 | Many (streams) | Many (streams) |
| Head-of-line blocking | Per connection | At the TCP level | Only within one stream |
| Handshake (new connection) | TCP + TLS (2 RTT) | TCP + TLS (2 RTT) | Combined (1 RTT, 0 on resume) |

## 9. Why this matters for the voice agent

- Twilio reaches your server by **DNS** name over **TCP + TLS**: that's why the URL must be public `https://` / `wss://` (ngrok in development).
- The incoming-call webhook is one **HTTP request/response**. The conversation is a **WebSocket**, which starts life as an HTTP request and then keeps the TCP connection open (part 4).
- The phone audio between the caller and Twilio travels over **UDP**-based media. Conversation Relay turns it into text, so your server only ever deals with TCP.
- Every millisecond counts in a voice agent: reuse connections to the LLM (keep-alive), keep the WebSocket open for the whole call, and put the server close to Twilio's region.

## Quick revision

- Client starts, server answers: the one limit every pattern works around.
- IP = which machine, port = which program; a connection = 4 values.
- DNS: name to IP, cached by TTL.
- TCP: reliable ordered byte stream, handshake first, head-of-line blocking on loss. UDP: no guarantees, no waiting, for live media.
- TLS: encryption + server identity via certificates; HTTPS and WSS.
- HTTP request = request line + headers + blank line + body. Stateless.
- Keep-alive / connection pools save the handshakes: reuse one client.
- HTTP/2 multiplexes on one TCP connection; HTTP/3 moves to QUIC/UDP to drop TCP head-of-line blocking.
