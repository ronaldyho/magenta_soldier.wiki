#### FFMPEG 
Reduce the resolution of a file     
`ffmpeg -i iOS-caller.mp4 -vf "scale=800:450" -c:v libx264 -crf 23 -preset medium -c:a copy output.mp4`

#### FFprobe 

FFmpeg comes with a tool called `ffprobe` which is very useful in extracting metadata from media files 
```
ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=s=x:p=0 input.mp4
```