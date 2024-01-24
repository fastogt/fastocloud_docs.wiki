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



# How to use RTMP/WHIP/SRT push

[Here you can watch a video tutorial](https://www.youtube.com/watch?v=b6kC5XdKacM)

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/rtmp/rtmp_1.png?raw=true)

1. Press on “Store” button
2. Choose “Show streams”
3. Press on “Add” button

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/rtmp/rtmp_2.png?raw=true)

4. Select needed type of stream, for example restream
5. Press on “Submit” button

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/rtmp/rtmp_3.png?raw=true)

6. Choose “Input urls”
7. Select needed type of url. For example RTMP
8. Paste the link you need
9. Press on “Add” button

#### **Output url** #
![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/rtmp/rtmp_4.png?raw=true)

“Output url” - it is restreamed url

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/rtmp/rtmp_5.png?raw=true)

10. to start stream , you need to choose the Stream you need and select it
11. Press on “Start” button , if you want to start it

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/rtmp/rtmp_6.png?raw=true)

12. Press on “On Air” button
13. Choose “Show streams”
14. to stop stream , you need to choose the Stream you need and select it
15. Press on “Stop” button , if you want to stop it

