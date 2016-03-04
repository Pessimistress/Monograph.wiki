Add audio and video playback to prototype.

Adds the following actions:  
- `url URL [option]`  
    Load external video/audio content.  
    `URL: string` relative to the path of the prototype. MP3 or MP4.  
    `option: string` one or more of **autoplay**, **loop** and **muted**, separated by space.
- `play object_path`   
- `pause object_path`  
    Play or pause video/audio playback. 
- `mute object_path`   
-  `unmute object_path`  
    Mute or unmute video/audio playback.
- `volume object_path up`  
- `volume object_path down`  
- `volume object_path value`  
    Change the volume of the video/audio.   
    `value: integer` between 0-100.
- `seek object_path forward`  
- `seek object_path rewind`  
- `seek object_path time`  
    Change the playhead position.  
    `time: integer` in seconds.