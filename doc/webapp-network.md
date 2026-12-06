# Webapp network

[← Documentation](./README.md)

`js/webapp/net/` connects devices peer to peer over WebRTC, without a game server. One main invites, each sub answers, and the codes travel as QR codes read by the camera (`js/webapp/qr/`). The showcase examples `networkBenchExample.js` and `networkGameExample.js` show the low-level use.

## Links and sessions

- A session builds one link per peer from a factory. `() => new NetPeerLink()` gives one RTCPeerConnection with one reliable, ordered data channel. `() => new NetLoopbackLink()` links two tabs over a BroadcastChannel, for tests without a camera.
- Main: `new NetHostSession(appBootstrap.getVersion(), linkFactory)` with the callbacks `setOnPeerOpen((peer) => …)`, `setOnPeerControl((peer, message) => …)`, `setOnPeerBinary((peer, buffer) => …)` and `setOnPeerLost((peer, reason, error) => …)`. Then `getPeers()`, `broadcastControl(message)`, `broadcastBinary(buffer)`, `remove(peer)`, `close()`.
- Sub: `new NetGuestSession(version, linkFactory)` with the callbacks `setOnOpen(() => …)`, `setOnControl((message) => …)`, `setOnBinary((buffer) => …)` and `setOnLost((reason, error) => …)`. Then `sendControl(message)`, `sendBinary(buffer)`, `getHost()`, `close()`.
- `NetPeer`: `getId()`, `getPayload()`, `isOpen()`, `whenOpen()` (a promise), `getPing()` (average in ms, null before the first answer), `getLink()`, `reportInvalid(error)`, `setLivenessSuspended(bool)`.
- A control message is a JSON object with a `type`. A binary message is an ArrayBuffer whose first byte is its type (never `0xFF`, kept for chunks). It is split above 16 KiB and rebuilt on arrival. A ping runs every second. After 5 s without receiving anything, the link counts as lost. Lost reasons: `closed`, `failed`, `timeout`, `invalid`. Calling `close()` or `remove()` yourself sends no lost event.

## Pairing

- Call `QrModule.prepare(appBootstrap.buildUrl('/lib/zxing-wasm/zxing_full.wasm'))` once before any QR use. The view is `new QrPairingView(new QrScanner(), {qr, camera, qrCaption, cameraCaption, status}, {show, read, connecting(payload)}, codeChannel = null)`. A `NetLoopbackCodeChannel` as code channel passes codes between two tabs, without a camera.
- `new NetHostPairing(host, view).addPeer(payload)` resolves with the peer once its link is open, at most 5 s after the answer is read. Call it again for each sub.
- `new NetGuestPairing(guest, view).join((invitePayload) => answerPayload)` resolves once linked, at most 30 s after the answer is shown. `cancel()` ends either flow with `NetError.CANCELLED`.
- Every code carries the app version: another version ends the pairing with `NetError.VERSION_MISMATCH`. With no route between the two sides, it fails at once with `NetError.UNREACHABLE`.

```js
const host = new NetHostSession(appBootstrap.getVersion(), () => new NetPeerLink())
    .setOnPeerBinary((peer, buffer) => onCommand(peer, new NetByteReader(buffer)));
const view = new QrPairingView(new QrScanner(), elements, captions).enableZoom();
const peer = await new NetHostPairing(host, view).addPeer(new Uint8Array(0));
host.broadcastBinary(new NetByteWriter().u8(1).u32(turn).f32(x).toBytes().buffer);
```

## Bytes, errors, reachability

- `NetByteWriter`: `u8`, `u16`, `u32`, `f32` (little-endian), `bytes(source)`, `ascii(text)` (ASCII only, 255 characters max), `toBytes()` (a `Uint8Array` copy). `NetByteReader(buffer)` has the same reads plus `rest()`, `remaining()`, `isAtEnd()`. Reading past the end throws.
- If bytes are left over, call `peer.reportInvalid(new NetError(NetError.INVALID_MESSAGE, '…'))`. `NetError` has `getCode()` (compare with `NetError.LINK_LOST`, `NetError.CONNECT_TIMEOUT`, `NetError.UNREACHABLE`, `NetError.CANCELLED`…) and `getDetail()`, the network verdict when a link could not open.
- `NetReachability.verdict(link.getLocalCandidates(), link.getRemoteCandidates())` returns `same-network`, `internet`, `unreachable` or `unknown`.

## Game sessions and turn cycle

- `new NetGameMainSession({links: new NetGameLinks(), nickname, capacity, mode, options, colors})` keeps a `NetLobby`: `addPlayer(view)`, `start()`, `setMode(mode, options)`, `remove(peerId, reason = END_REMOVED)`, `stop(reason = END_STOPPED)`. `new NetGameSubSession(links, nickname)`: `join(view)`, `leave()`, `dispose()`, `setOnEnd(cb)`.
- `NetGameProtocol` lists the message types and `END_*` reasons. `new NetGameAvailability(links, canRender).unavailableReason()` resolves to `webgl`, `camera` or null. Menus: `AppMenuPairingModal` (`openForMain(session)`, `openForSub(session, onPaired, onFailed)`) and `AppMenuLobbyModal` (`openMain(session, actions)`, `openSub(session, actions)`).
- Turn cycle: `mainSession.setCycle(new NetTurnCycle(mainSession, codec))`, then `levelStarted(level, states)` on the cycle. Each frame, once `isTurnReady(now)` is true: `commands()` (a Map by player id), simulate the turn, then `sendState(now)`. `END_TIMEOUT` removes an awaited sub whose command is missing for 5 s, a sub away for over 60 s, and one that holds the level start (`setHoldsLevelStart(true)`) for over 60 s.

## Files

| File | Role |
|------|------|
| `website/js/webapp/net/netHostSession.js` | Session of the main |
| `website/js/webapp/net/netGuestSession.js` | Session of a sub |
| `website/js/webapp/net/netTurnCycle.js` | Main side of the turn cycle |
| `website/js/webapp/qr/qrPairingView.js` | QR code and camera view |
| `website/js/showcase/example/networkGameExample.js` | Reference usage |
