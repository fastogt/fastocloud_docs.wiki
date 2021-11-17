# Logo Overlay in FastoCloud
### Description:
Logo overlay in most cases used as a watermark, broadcaster insert logo to prove ownerships of content. Logo overlay can be implemented on the server-side or in its own players. For this type of stream need to create an encoder stream and select an image and position it. In FastoCloud can be Logo and RSVG Logo.

![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/logo_overlay/overlay.png)

#### Settings:
* Path to logo image, can be http/https (https://fastocloud.com/logo.png) URLs or file (file:///home/fastocloud/logo.png)
* Image Width/Height can be scaled
* Position X:Y where 0:0 top left corner of stream
* Alpha channel for transparency

#### Streaming:
To start restreaming need to press start, if the stream will be in the **streaming state** (all other states means that stream is not in playing state) you can see video/audio on your output destination if an error happens please use logs buttons to adjust settings according to your stream source

* After stream settings are ready need to press save (stream should appear in Stream/VODS/Changer combobox)
![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_other_tab.png)

![](https://github.com/fastogt/fastocloud_docs/blob/main/images/iptv/encode/encode_start.png)

# Videos: