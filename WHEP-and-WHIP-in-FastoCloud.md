# WHIP and WHEP in FastoCloud

WHIP and WHEP are two IETF specifications that wrap WebRTC negotiation in a simple HTTP POST. They give you sub-second latency without writing any signalling code — the SDP offer/answer happens over a single HTTP request.

| | Direction | Use when |
|---|---|---|
| **WHIP** (WebRTC-HTTP Ingestion Protocol, RFC 9725) | **input** (a publisher pushes media into FastoCloud) | OBS Studio, browser contribution, mobile apps publish to a stream |
| **WHEP** (WebRTC-HTTP Egress Protocol, draft) | **output** (a viewer pulls media out of FastoCloud) | Browser playback, mobile players, sub-second-latency dashboards |

Both run over plain HTTPS. The signalling exchange is a single `POST <endpoint>` carrying an SDP offer; the response carries the SDP answer. After that, media flows over standard ICE/DTLS/SRTP.

## WHIP output (FastoCloud → external WebRTC viewer/SFU)

The stream's output URL has scheme `whip://` (or `whips://` for TLS). FastoCloud uses GStreamer's `whipsink` element which is part of the default Rust plugins build (`gst-plugin-webrtchttp`).

![WHIP output](https://github.com/fastogt/fastocloud_docs/assets/4686379/fabc8d37-33b7-43a2-8327-3ac590dd643e)

In the screenshot, **test332** is the channel id appended to the WHIP endpoint path. The actual endpoint is whatever the receiving SFU exposes — e.g. `https://whip.example.com/api/streams/test332/whip`.

## WHEP input (external WebRTC source → FastoCloud)

The stream's input URL has scheme `whep://` (or `wheps://`). FastoCloud uses GStreamer's `whepsrc` element from the same plugin.

![WHEP input](https://github.com/fastogt/fastocloud_docs/assets/4686379/8a519fe0-e9d4-4646-8951-dee2ad5a9d8c)

## Codecs

WHIP/WHEP are WebRTC under the hood, so the negotiated codecs are constrained by what WebRTC supports:

| Type | Codecs |
|---|---|
| Video | H.264, VP8, VP9, AV1 (modern browsers) |
| Audio | Opus (default), G.711 |

For AV1 over WHEP/WHIP your players need recent versions: Chrome 90+, Safari 17+, Firefox 113+, ExoPlayer 2.18+.

## Authentication

WHIP/WHEP support a Bearer auth token sent as `Authorization: Bearer <token>` on the POST. Set the token in the stream's WHIP/WHEP settings (admin UI) or via the API; it's passed to `whipsink`/`whepsrc` as the `auth-token` property.

## Why pick WHIP/WHEP over plain WebRTC

* **No custom signalling** — single HTTP POST replaces the bespoke websocket dance most WebRTC stacks need.
* **CDN-friendly** — the negotiation is just one short HTTPS POST, easy to put behind nginx/cloudflare.
* **Wider tool support** — OBS Studio (29+), Larix Broadcaster, browser SDKs all speak WHIP natively.
* **Compared to RTMP**: ~20× lower latency (~100 ms vs ~2 s), modern codecs (RTMP is essentially H.264-only on the wire), built-in encryption.

## Required plugins

The daemon needs the GStreamer Rust plugins package built and installed. As of the current `fastocloud_env` release this is **on by default**; if you're on an older env build, add `--with-gst-rs-plugins` to your build invocation. See [fastocloud_env wiki — Build from sources](https://github.com/fastogt/fastocloud_env/wiki/Build-service-from-sources).