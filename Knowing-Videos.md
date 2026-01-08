# FFMPEG 



### Reduce the resolution of a file   

1920:1080     
1280:720    
`ffmpeg -i input.mp4 -vf "scale=1280:720" -c:v libx264 -crf 23 -preset medium -c:a copy output.mp4`


Explanation of the Options:

*	`-i input.mp4` → Specifies the input video file.

*	`-vf "scale=1280:720"` → Resizes the video to 1280x720 resolution. You can change these values (e.g., 640:360 for even lower resolution).

*	`-c:v libx264` → Uses the H.264 codec for video compression. Other option is `libx265` which uses use HEVC (H.265) codec.

    * H.265 has a better compression, so might want to explore this option.

*	`-crf 23` → Controls the quality. Lower CRF = better quality, larger file; Higher CRF = more compression, smaller file (good range: 18-28).

*	`-preset medium` → Balances speed and compression efficiency. Other options: ultrafast, fast, slow, veryslow.

*	`-c:a copy` → Keeps the original audio without re-encoding it (no loss in audio quality).

*	`output.mp4` → The final compressed video file.


Some extras 

*	`-an` → Tells FFmpeg to remove (or ignore) the audio stream.

*	`-c:v copy` → Copies the video stream without re-encoding it, which preserves the original video quality and makes the process faster.



### Trimming the Video 

`ffmpeg -i input.mp4 -ss 00:00:00 -to 00:01:00 -c copy output.mp4`

*	-ss 00:00:00 specifies the start time (from the beginning).

*	-to 00:01:00 specifies the end time (1 minute in this example).

*	-c copy copies the video and audio streams without re-encoding, making this operation very fast.




# FFprobe 

FFmpeg comes with a tool called `ffprobe` which is very useful in extracting metadata from media files 
```
ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=s=x:p=0 input.mp4
```