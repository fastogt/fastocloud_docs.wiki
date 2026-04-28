# Encode/Transcode in FastoCloud
### Description:
Transcode is a change video/audio stream from the source to the new destination, used in IPTV to hide original source.
Can be **Hardware** encoders and **Software**:

![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/nvidia.png)

In FastoCloud now we have 4 encode types:
* Live encode origin stream is the live source (http/https/srt/webrtc)
* Channel on-demand encode same like previous but start restreaming only by request (hls) need to save resources and resellers connections in IPTV
* Changer encode it is master/backup streams the idea to change sources in realtime (Better to have same resolution/codecs/framerate)
* VOD encode used to convert mp4/mov/mkv vice versa or to hls(some players can play only hls streams)

![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_types.png)

#### Settings:
* Input can be: http/rtmp/srt/webrtc/file some special format urls
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_input.png)
* Output can be: http/rtmp/srt/webrtc/file some special format urls
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_output.png)
* Audio codec, you need to select codec which you want to have in output destination
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_audio_codecs.png)
* Video codec, you need to select codev which you want to have in output destination
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_video_codecs.png)

* After stream settings are ready need to press save (stream should appears in Stream/VODS/Changer combobox)
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_other_tab.png)

#### Streaming:
To start to encode/transcode need to press start, if the stream will be in the **streaming state** (all other states means that stream is not in playing state) you can see video/audio on your output destination if an error happens please use logs buttons to adjust settings according to your stream source

![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_start.png)

#### Available video codecs:
The "Video codec" dropdown lets you pick the GStreamer encoder element. Choice depends on your hardware:

| Label | Hardware | Notes |
|---|---|---|
| `X264` / `X265` | CPU | Software fallback, works everywhere |
| `OPEN.H264` | CPU | Cisco openh264 |
| `EAVC` | CPU | EAVC encoder |
| `NVIDIA.H264` / `NVIDIA.H265` | NVIDIA GPU | NVENC, requires CUDA |
| `NVIDIA.V4L.H264` / `H265` / `VP8` / `VP9` | NVIDIA Tegra | nvv4l2 path |
| `VAAPI.H264` / `H265` / `MPEG2` / `VP8` / `VP9` | Older Intel HD Graphics | Use with `LIBVA_DRIVER_NAME=i965` |
| `VA.H264` / `VA.H265` / `VA.AV1` | Intel iGen11+, **Intel Arc** | Modern GStreamer 1.20+ va plugins, set `LIBVA_DRIVER_NAME=iHD` |
| `VA.H264.LP` / `VA.H265.LP` | Intel Arc | Low-power variants — lower latency, slightly lower quality |
| `INTEL.H264` / `INTEL.H265` | Intel MediaSDK / oneVPL | mfx encoders, set `LIBVA_DRIVER_NAME=iHD` |
| `MSDK.H264` | Intel MediaSDK | Legacy MediaSDK path |
| `VP8` / `VP9` | CPU | Software VPx |

**For Intel Arc users:** the `VA.AV1` encoder is the killer feature — Arc cards have hardware AV1 encoding which most other consumer GPUs don't. To deliver AV1 over HLS you must select `CMAF (fMP4)` as the HLS sink type — classic MPEG-TS HLS cannot carry AV1.

# Videos: