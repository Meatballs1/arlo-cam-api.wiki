Live streaming works, takes a long time to connect the camera as it tries everything but RTSP first. So leave it connecting for a while.

* Set Make to Unlisted
* Set the connection to the IP address of camera

Edit the camera:

* Click on the ... by Source Type IP Camera
* Leave a Live URL only, dont set a Recording URL because the Arlo's (Pro 2s at least) doesn't support two streams.
* Click on Video Source > FFMPEG
  * Change Buffer to 3000 
  * Change RTSP Mode to UDP
  * Change Prefer TCP to Off
* Click on Advanced and change width to 0
* Recommend a Max Framerate of ~15-20



