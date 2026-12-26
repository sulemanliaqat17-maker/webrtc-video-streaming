# WebRTC Video Streaming

<img src="assets/banner.svg" alt="WebRTC Video Streaming" width="100%">

[![checks](https://github.com/sulemanliaqat17-maker/webrtc-video-streaming/actions/workflows/checks.yml/badge.svg)](https://github.com/sulemanliaqat17-maker/webrtc-video-streaming/actions/workflows/checks.yml)

Live camera and microphone streaming from one device straight to another. The server only introduces the two sides. After that, the video travels directly between them.

I wrote the connection logic by hand, without PeerJS, simple-peer or any other streaming library.

```mermaid
sequenceDiagram
  participant C as Capture device
  participant S as Signalling server
  participant V as Viewer
  C->>S: Offer
  S->>V: Offer
  V->>S: Answer
  S->>C: Answer
  C-->>V: ICE candidates, through the server
  C->>V: Live video and audio, peer to peer
```

## Run it

```bash
npm install
npm start
```

1. Open `http://localhost:3000/capture.html` on the device with the camera.
2. Open `http://<your-local-ip>:3000/viewer.html` on a second device on the same Wi-Fi. The server prints the address.
3. Press **Start Capture** and allow the camera.

There is also a [`Dockerfile`](Dockerfile).

## The camera is never hidden

The browser always asks for permission first, even on localhost. While the camera is on, the operating system, the browser tab and the camera light all show it. I tested this in Safari on macOS, and nothing here tries to get around it.

## Files

| File | Job |
|---|---|
| [`server.js`](server.js) | Passes connection messages between the two devices with Socket.IO |
| [`public/capture.html`](public/capture.html) | Opens the camera and sends the stream |
| [`public/viewer.html`](public/viewer.html) | Receives and plays the stream |

## Limits

There is no TURN server, so it can fail between networks that block direct connections.

---

Built by [Muhammad Suleman](https://github.com/sulemanliaqat17-maker). [Read the case study](https://muhammad-suleman-ai.vercel.app/projects/webrtc-video-streaming).
