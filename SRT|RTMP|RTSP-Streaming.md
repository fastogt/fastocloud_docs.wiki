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




# Upload m3u playlist for live streams

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_1.png?raw=true)

1. Press on “Store” button
2. Choose “Show streams”
3. Press on “Upload m3u” button

#### **External** #
![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_2.png?raw=true)

4. Select needed type. For example external
5. Press on “Select a file” button

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_3.png?raw=true)

6. Select needed file. Choose it

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_4.png?raw=true)

7. Press on “Upload” button

#### **Output url** #
![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_5.png?raw=true)

8. Choose the Stream you need and select it
9. Press on “Edit” button

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_6.png?raw=true)

“Output url” - it is original url

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_7.png?raw=true)

10. Choose the Stream you need and select it
11. To play a stream , you need to click “Play output” button

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_8.png?raw=true)

#### **Restream** #
![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_9.png?raw=true)

1. Select needed type. For example restream
2. Press on “Select a file” button

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_10.png?raw=true)

3. Select needed file. Choose it

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_11.png?raw=true)

4. Press on “Upload” button

#### **Output url** #
![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_12.png?raw=true)

5. Choose the Stream you need and select it
6. Press on “Edit” button

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_13.png?raw=true)

“Output url” - it is restreamed url

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_14.png?raw=true)

7. to start stream , you need to choose the Stream you need and select it
8. Press on “Start” button , if you want to start it
9. To play a stream , you need to click “Play output” button

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_15.png?raw=true)

![Upload m3u playlist](https://github.com/fastogt/fastocloud_docs/blob/main/images/media/upload_m3u_playlist/upload_m3u_16.png?raw=true)

10. Press on “On Air” button
11. Choose “Show streams”
12. to stop stream , you need to choose the Stream you need and select it
13. Press on “Stop” button , if you want to stop it



# RTMP/WHIP/SRT push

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

