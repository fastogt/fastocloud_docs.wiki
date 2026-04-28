# Most used protocols in FastoCloud
## HLS (MPEG-TS segments) - Delay at least size of chunk
## HLS (CMAF / fMP4 segments) - Delay at least size of chunk; required for AV1 livestreams (classic MPEG-TS HLS cannot carry AV1)
## HTTP (MPEGTS) - 2-5 seconds
## SRT - Real time
## WebRTC - Real time (WHIP for ingest, WHEP for playback)
## RTMP/TCP - 2-5 seconds
## UDP - Real time
## RTSP/RTP - Real time