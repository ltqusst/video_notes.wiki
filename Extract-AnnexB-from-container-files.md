
for example, if I want to extract annexB raw bitstream file from "video-h265.mkv":

           ffmpeg -i video-h265.mkv -c:v copy -bsf hevc_mp4toannexb out.h264

the out.h264 is actually a 265 bitstream, just rename it
