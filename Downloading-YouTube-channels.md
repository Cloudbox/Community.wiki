From Stupifier - Discord

https://discordapp.com/channels/381077432285003776/486759605024587776/561901347629301790

Add this command to your crontab running once a day:

```
youtube-dl --config-location youtube-dl.conf    #command to initiate
```

### Contents of youtube-dl.conf:

```
-i
-o "/mnt/user/media/Video/YouTube Video Archive/%(uploader)s (%(uploader_id)s)/%(title)s - (%(duration)ss) [%(id)s].%(ext)s"

# Archive Settings
--download-archive youtube-dl-archive.txt
-a youtube-dl-channels.txt

# Uniform Format
--prefer-ffmpeg
--merge-output-format mkv

# Get All Subs to SRT
--write-sub
--all-subs
--convert-subs srt

# Get metadata
--add-metadata
--write-description
--write-thumbnail

# Debug
-v
```

### Example Contents of youtube-dl-channels.txt:

[it is just a listing of the channels you want to download, or the individual videos]

```
#SPACE INVADER ONE UNRAID TUTORIAL CHANNEL
https://www.youtube.com/channel/UCZDfnUn74N0WeAPvMqTOrtA
```

Everything above it assuming that the support files are located in the current directory when the script runs.  You can change those to fully-qualified paths ['/opt/youtube-dl/youtube-dl.conf', for example] for clarity, if you wish.

### Install the Plex Metadata Agent for Youtube:

https://forums.plex.tv/t/rel-youtube-metadata-agent/44574
[Plex Forum Link]
```
[REL] YouTube Metadata Agent
This is a Metadata Agent for downloaded YouTube videos. It works by looking up metadata on YouTube using the YouTube video id. It is important to have this id in the filename, otherwise this agent can’t do the lookup. You can change the way the id is found in your filenames.
```

Then assign that agent to the Plex Library that contains these downloaded videos.