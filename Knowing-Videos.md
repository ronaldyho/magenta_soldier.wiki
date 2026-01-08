#### FFMPEG 
Reduce the resolution of a file     

1920:1080     
`ffmpeg -i Waterfall1.mp4 -an -vf "scale=1920:1080" -c:v libx264 -crf 28 -preset medium waterfall-out.mp4`

640:360     
`ffmpeg -i Waterfall1.mp4 -an -vf "scale=640:360" -c:v libx264 -crf 28 -preset medium waterfall-out.mp4`


#### FFprobe 

FFmpeg comes with a tool called `ffprobe` which is very useful in extracting metadata from media files 
```
ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=s=x:p=0 input.mp4
```