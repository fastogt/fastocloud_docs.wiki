# Multicast in FastoCloud
### Description:
Sometimes stream provided via multicast

![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/multicast/multicast.png)

#### Settings:
* UDP input url
* Interface
* Program ID

#### Streaming:
To start restreaming/transcoding need to press start, if the stream will be in the **streaming state** (all other states means that stream is not in playing state) you can see video/audio on your output destination if an error happens please use logs buttons to adjust settings according to your stream source

* After stream settings are ready need to press save (stream should appear in Stream/VODS/Changer Combobox)
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_other_tab.png)

![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_start.png)

# Videos:
# Other:

`ffprobe -i udp://127.0.0.1:2003`
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/multicast/ffprobe.png)
How to check multicast on server: https://streambuilder.pro/working-with-udp-multicast-mpeg-ts-streams-on-linux