# SRT/RTMP/RTSP Streaming in FastoCloud
### Description:
Live stream broadcasting it is a streaming from the publisher to the rtmp/srt media service, used in livestreams to publish content.
Can be **Realtime** and **With delay**:

In FastoCloud you can simple restream from OBS to media node:

* SRT caller mode: srt://:10000
* SRT listener mode: srt://host.com:10000

#### OBS Settings[SRT]:
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/broadcasting/srt/obs_srt.png)

#### OBS Settings[RTMP]:
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/broadcasting/srt/obs_rtmp.png)

#### FastoCloud Settings:
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/broadcasting/srt/srt_fastocloud.png)
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/broadcasting/srt/srt_fastocloud_enc.png)

* After stream settings are ready need to press save (stream should appears in Stream/VODS/Changer combobox)
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_other_tab.png)

#### Streaming:
To start to encode/transcode need to press start, if the stream will be in the **streaming state** (all other states means that stream is not in playing state) you can see video/audio on your output destination if an error happens please use logs buttons to adjust settings according to your stream source

![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_start.png)

# Videos: