# Day 6, part 7: WebRTC (the basics)

Every pattern so far runs over TCP and goes through a server. WebRTC is the odd one out: it sends **live audio and video directly between two devices**, mostly over **UDP**, with a server only for the setup. It matters less for this project (Twilio handles the phone audio), but it's the transport behind browser voice agents and video calls, so the foundation is worth having.

Back to the overview: [notes.md](notes.md). Previous: [06-queues-pubsub-and-delivery.md](06-queues-pubsub-and-delivery.md). Next: [08-choosing-a-pattern.md](08-choosing-a-pattern.md).

## 1. Why it exists

- Live media has a different rule from data: **late is as bad as lost**. A word of audio that arrives 500 ms late is useless; TCP would freeze everything behind it while it resends (head-of-line blocking, part 1).
- Routing every packet through a server adds delay and bandwidth cost. Sending device to device (**peer to peer**) is the shortest path.
- WebRTC is a set of standards built into every browser (and available as libraries) for exactly that: capture mic and camera, encode, send peer to peer over UDP, adapt to the network, encrypt everything.

## 2. The pieces

- **Media tracks**: audio (Opus codec) and video (VP8, VP9, H.264, AV1), sent over **SRTP** (encrypted RTP). Encryption keys are agreed with **DTLS**. Encryption is mandatory.
- **Data channels**: arbitrary messages peer to peer (SCTP over DTLS), reliable or unreliable, ordered or not. Used for chat, game state, file transfer.
- **Jitter buffer, packet loss concealment, congestion control**: the receiver smooths out uneven arrival, hides small losses, and the sender lowers bitrate when the network struggles. This is why calls degrade to blurry instead of freezing.

## 3. The hard part: finding each other (NAT, ICE, STUN, TURN)

- Most devices sit behind a router doing **NAT**: they have a private address (`192.168.x.x`) and share one public address. Nobody outside can start a connection to them directly.
- **ICE** (Interactive Connectivity Establishment) is the procedure for finding a path. Each peer gathers **candidates** (addresses it might be reachable at) and the two sides test pairs until one works:
  - **Host** candidates: its own local addresses (works on the same network).
  - **Server-reflexive** candidates from a **STUN** server: "what's my public IP and port as you see it?" Cheap; works for most home networks.
  - **Relay** candidates from a **TURN** server: when direct paths are blocked (strict corporate firewalls, symmetric NAT), all media is relayed through TURN. Always works, but costs bandwidth and adds delay. Roughly 10 to 20% of calls end up needing it.

## 4. Signaling: the part WebRTC leaves to you

- Before media can flow, the peers must exchange:
  - An **SDP offer** and **answer**: text describing codecs, formats, encryption fingerprints ("I can send Opus audio...").
  - **ICE candidates**, as they're discovered.
- WebRTC deliberately **doesn't define how** they're exchanged. You build a **signaling server**, almost always a **WebSocket** (part 4) that relays these messages between the two peers. It never touches the media.
- So a WebRTC app uses three of today's patterns at once: WebSocket for signaling, STUN/TURN servers for connectivity, UDP media peer to peer.

```python
import asyncio, json
import uvicorn, websockets
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()
rooms: dict[str, list[WebSocket]] = {}

@app.websocket("/signal/{room}")
async def signal(ws: WebSocket, room: str):
    await ws.accept()
    peers = rooms.setdefault(room, [])
    peers.append(ws)
    try:
        while True:
            msg = await ws.receive_text()          # offer, answer or ICE candidate
            for other in peers:
                if other is not ws:
                    await other.send_text(msg)     # just relay; never looks at media
    except WebSocketDisconnect:
        peers.remove(ws)

async def peer_a():
    async with websockets.connect("ws://127.0.0.1:8004/signal/room1") as ws:
        await asyncio.sleep(0.1)                   # let B join first
        await ws.send(json.dumps({"type": "offer", "sdp": "v=0 ... audio opus ..."}))
        print("A got:", json.loads(await ws.recv())["type"])

async def peer_b():
    async with websockets.connect("ws://127.0.0.1:8004/signal/room1") as ws:
        offer = json.loads(await ws.recv())
        print("B got:", offer["type"])
        await ws.send(json.dumps({"type": "answer", "sdp": "v=0 ... audio opus ..."}))
        await asyncio.sleep(0.1)

async def main():
    server = uvicorn.Server(uvicorn.Config(app, port=8004, log_level="warning"))
    task = asyncio.create_task(server.serve())
    await asyncio.sleep(0.5)
    await asyncio.gather(peer_b(), peer_a())
    server.should_exit = True
    await task

asyncio.run(main())
# B got: offer
# A got: answer
# (real peers would then exchange ICE candidates the same way, and media would start flowing directly)
```

## 5. Group calls: mesh, SFU, MCU

- **Mesh**: everyone sends to everyone. Fine for 2 to 4 people; upload grows with each participant.
- **SFU** (Selective Forwarding Unit): everyone sends one stream to a server, which forwards it to the others without decoding. The standard today (Zoom, Meet, Discord-style, LiveKit). Can forward a lower-quality layer to people on weak connections (simulcast).
- **MCU** (Multipoint Control Unit): the server decodes and mixes everyone into one stream. Least work for clients, most CPU for the server; mostly legacy.

## 6. WebRTC vs WebSocket for audio

| | WebSocket | WebRTC |
| --- | --- | --- |
| Transport | TCP (through a server) | UDP, peer to peer or via SFU / TURN |
| On loss | Waits and resends (stalls) | Skips and conceals (keeps going) |
| Latency on a bad network | Grows | Stays low, quality drops instead |
| Setup | One handshake | Signaling + ICE + DTLS |
| Built-in media handling | None | Codecs, jitter buffer, echo cancellation, congestion control |
| Good for | Text, events, server-side audio streams | Live calls between browsers / apps and a media server |

## 7. In the voice agent and in AI engineering

- In this project the phone audio travels caller ↔ Twilio over the telephone network and Twilio's own media infrastructure. Conversation Relay hands you **text** over a WebSocket. You never handle WebRTC.
- Where you'd meet it: **browser or mobile voice agents**. Realtime speech APIs offer a WebRTC connection so the browser sends mic audio straight to the model with low latency, while your server only creates a short-lived session token (signaling-style). Media servers like LiveKit use WebRTC to put an AI agent into a room as just another participant.
- System design angle: "design Zoom / a video call" means signaling over WebSocket, STUN/TURN, an SFU tier, and simulcast for weak connections.

## Quick revision

- WebRTC = real-time audio, video and data, peer to peer, mostly over UDP, always encrypted (SRTP / DTLS).
- Late media is useless, so skip-and-conceal beats resend.
- NAT blocks direct connections; ICE tries candidates: host, STUN (learn public address), TURN (relay, always works, costs money).
- Signaling (SDP offer/answer + ICE candidates) isn't standardised: usually a WebSocket server you write.
- Group calls: mesh (tiny), SFU (standard), MCU (mixing, legacy).
- Voice agent: Twilio handles media; you get text over WebSocket. Browser voice agents and realtime model APIs use WebRTC.
