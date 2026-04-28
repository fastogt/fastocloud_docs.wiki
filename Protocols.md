# Most used protocols in FastoCloud

## Latency & use case overview

| Protocol | Latency | Direction | Codecs (in/out) | Best for |
|---|---|---|---|---|
| **HLS (MPEG-TS)** | ≥ 1 chunk (default 5–10 s) | output | H.264, H.265, MPEG2 audio/video, AAC, AC-3 | Wide CDN compatibility, all HLS players |
| **HLS (CMAF / fMP4)** | ≥ 1 chunk | output | H.264, H.265, **AV1**, AAC, Opus | Modern players (Safari 17+, Chrome/Edge/Firefox via MSE, ExoPlayer 2.18+); **required for AV1** |
| **HTTP (MPEGTS)** | 2–5 s | output | H.264, H.265, MPEG2 | Simple TS-over-HTTP feeds, set-top boxes |
| **RTMP / RTMPS** | 2–5 s | input + output | H.264, AAC | Encoder ingest (OBS, Wirecast), social-media restreams |
| **SRT** | real-time (~200 ms) | input + output | H.264, H.265, MPEG2 | Contribution feeds over the public internet, replaces RTMP for low-latency |
| **WebRTC (WHIP)** | real-time (~100 ms) | **input** (ingest) | H.264, VP8, VP9, AV1, Opus | Browser/mobile contribution, conferencing in-feeds |
| **WebRTC (WHEP)** | real-time (~100 ms) | **output** (playback) | H.264, VP8, VP9, AV1, Opus | Sub-second playback in browser, interactive streams |
| **RTSP / RTP** | real-time | input + output | H.264, H.265 | IP cameras, NVR ingest, on-prem distribution |
| **UDP / multicast** | real-time | input + output | MPEG-TS payload (H.264, H.265, MPEG2) | LAN distribution, IPTV multicast networks |
| **NDI** | real-time (~50 ms) | input + output | H.264 + audio (NDI-HX), or uncompressed | Studio production, video over LAN |

## Picking a protocol

* **Latency-sensitive interactive** (sub-second): WebRTC (WHIP/WHEP).
* **Live streaming with broad reach**: HLS-CMAF for new players, HLS-TS for everything else.
* **Live event contribution from anywhere**: SRT (replaces RTMP for new builds).
* **Encoder ingest from OBS / Wirecast / phone apps**: RTMP/RTMPS still wins on tooling support; SRT and WHIP are catching up.
* **Camera ingest**: RTSP/RTP for IP cameras, NDI for studio.
* **AV1 livestreaming**: HLS-CMAF or WebRTC. **MPEG-TS HLS cannot carry AV1** — pick CMAF in the admin UI's HLS sink-type dropdown.

## Ports used by default

| Service | Default port | Notes |
|---|---|---|
| HLS HTTP | 8000 | Configurable via `hls_host` in service config |
| VOD HTTP | 7000 | `vods_host` |
| COD HTTP | 6000 | `cods_host` |
| Daemon control | 6317 | TCP, used by the panel/backend |
| Proxy | 5000 | |

For RTMP/SRT/RTSP/WebRTC the port is part of the input or output URL — there's no per-protocol default in the daemon config.