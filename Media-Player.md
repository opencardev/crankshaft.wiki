Crankshaft has a builtin media player which supports the most common audio formats.

Current supported:
mp3, flac, aac, ogg, mp4, mp4a, wma, strm

## How to add your media for playback?

You have two ways to add media:
- Place your media on `CSSTORAGE` located inside the root folder `Music`
- Place your media on a usb storage inside the root folder `Music`

Subfolders inside the `Music` folder are detected as album folders containing media files.

External usb storage (excluding `CSSTORAGE`) can be used hot plug. On connect new media is scanned and on remove it is cleaned up from the player.

## Special info for strm files (Starting with upcoming Alpha-2):
- Strm files can be used to allow the player using streaming media for example internet radio.
- The strm file must contain an absolute stream url like `http://my.streaming.com/stream.mp3` and nothing more.
- The name of the strm file is used inside the player (`My Stream.strm` is shown as entry `My Stream`)
- You can add a custom cover for strm files placing a `PNG` file with same name on same folder (`My Stream.strm` -> `My Stream.png`)




