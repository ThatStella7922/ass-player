# ass-player

Watch @lilium_c3's "Hurts to Let Go (wannaCry Fan MV)" outside of YouTube complete with the suuper fancy subtitle track. (or other videos with an ass subtitle track)

## Inspiration
This was thrown together as a quick proof of concept to see if I could watch the video completely locally with the fancy subtitle track intact, because both it and the video are works of art. At first I tried downloading the subtitle track from YouTube without specifying the format and got some VTT subtitle file back.\
This file was close *enough*, it had the timing and color data but positioning was all wrong. Seems YouTube tries to serve a compatibility subtitle track for devices that don't support their full YTT/SRV3 subtitles.\
After some experimenting I was able to get this subtitle track to display with the video in a local player but the positioning data is unusable. The fix was to download the YTT/SRV3 subtitle track with yt-dlp using `--write-subs --sub-langs=en --sub-format=srv3`, then I was able to use YTSubConverter with the visually-correct option to convert it to ASS. The visually-correct option means the given ASS will not convert back to YTT/SRV3 but this is OK for my purposes.\
The given ASS file can be displayed with [ASS.js](https://github.com/weizhenye/ASS) at a good accuracy.

Technically you can use this for any video file playable by a web browser and any ASS subtitle track for said video as well. it is a simple rudimentary video player.

## How to use
### Prepare
Clone repo and provide your own copy of the video file. I downloaded my copy with `yt-dlp -f 399+251 https://www.youtube.com/watch?v=2SPBl2o7qH8`, which provided me the highest available quality AV1 video and Opus audio tracks for this video put in a webm container. Rename your downloaded file to `wcry.webm` (assuming a webm container, if it's a different filetype you should update the source in the HTML file).

Put the video file in the same directory as the html file because i am epic and it is just relative links.

If you want to use this with other video and subtitle track, replace the `wcry.ass` file with another ASS. If you change the name you will have to update in the HTML file too.

### Play
Serve with some half decent HTTP server. You can click/tap to play/pause and double click/tap to toggle fullscreen. No seeking implemented yet and it does not loop. you CANNOT disable the captions that is the entire point of this "project"

Before you ask "why not use the built in player controls" I don't use them because the fullscreen button on the default controls fullscreens the video only and misses the div used to overlay the subtitles. This way I can call requestFullscreen on the containing element for video AND subtitles.

Captions may run poorly on WebKit, you can counteract that by using a CPU with high single thread performance. Works fine on Chrome(ium)

## Credits
- @lilium_c3
  - Original scenario and design for video and subtitle track
- [ASS.js](https://github.com/weizhenye/ASS)
  - Subtitle track rendering and is included in this repo at v0.1.11
- [YTSubConverter](https://github.com/arcusmaximus/YTSubConverter)
  - YTT/SRV3 to ASS subtitle conversion