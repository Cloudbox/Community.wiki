From Stupifier - Discord

https://discordapp.com/channels/381077432285003776/486759605024587776/561901347629301790


***

The gist of the process is:

0. Download youtube-dl and set up ffmpeg
1. Create a youtube-dl config file in _/opt/youtube-dl/youtube-dl.conf

The most important configurations being:  
`--download-archive _/opt/youtube-dl/youtube-dl-archive.txt ` --> This keeps track of the videos you've downloaded  
`-a _/opt/youtube-dl/youtube-dl-channels.txt` --> This is the list of channels/playlists you will scan/download

2. Create a script that performs youtube-dl into a temporary folder, then moves the downloaded files from that folder to a cloudplow managed directory (such as _/mnt/local/Media/Youtube_)



### Contents of /opt/youtube-dl/youtube-dl.conf:

```
-i
-o "/mnt/local/downloads/YouTube/%(uploader)s/%(playlist)s (%(uploader)s)/%(playlist)s - S01E%(playlist_index)s - %(title)s [%(id)s].%(ext)s"

# Archive Settings
--download-archive /opt/youtube-dl/youtube-dl-archive.txt
-a /opt/youtube-dl/youtube-dl-channels.txt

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

#This flag may be necessary if you are getting a HTTP Error 429: Too Many Requests Error. This flag will force youtube-dl to use ipv4 instead of ipv6.
-4

# Debug
-v
```
### Contents of /opt/youtube-dl/script.sh:

```
#!/bin/bash
cd /opt/youtube-dl
youtube-dl --config-location /opt/youtube-dl/youtube-dl.conf
sudo rsync -a /mnt/local/downloads/YouTube/ /mnt/local/Media/YouTube/ --remove-source-files
#Using rsync instead of mv to avoid "Directory not empty" error
exit 0
```
Don't forget to make it executable!
`sudo chmod +x /opt/youtube-dl/script.sh`
### Example Contents of /opt/youtube-dl/youtube-dl-channels.txt:

[it is just a listing of the channels you want to download, or the individual videos]

```
# SPACE INVADER ONE UNRAID TUTORIAL CHANNEL
https://www.youtube.com/channel/UCZDfnUn74N0WeAPvMqTOrtA
# Frog Leap Studios:
https://www.youtube.com/channel/UC98tcedR6gULv8_b70WJKyw
# Lock-Picking Lawyer
https://www.youtube.com/channel/UCm9K6rby98W8JigLoZOh6FQ
# Dubious Engineering
https://www.youtube.com/channel/UCie3bR_WnRg4f5y107accnQ
# Jelle's Marble Runs
https://www.youtube.com/channel/UCYJdpnjuSWVOLgGT9fIzL0g
# Engineer Guy Videos
https://www.youtube.com/user/engineerguyvideo
```

Everything above is assuming that the support files are located in the current directory when the script runs.  You can change those to fully-qualified paths [`/opt/youtube-dl/youtube-dl.conf`, for example] for clarity and safety, if you wish. Also, you will need the ffmpeg binary installed as well. Download here [ffmpeg binary](https://ffbinaries.com/downloads). Make a symbolic link to the binary in /bin folder. You can also just sudo apt-get install ffmpeg instead.

### Add this command to your crontab running once a day:


```
/opt/youtube-dl/script.sh  #command to initiate
```

### Install the Plex Metadata Agent for Youtube:

https://forums.plex.tv/t/rel-youtube-metadata-agent/44574
[Plex Forum Link]
```
[REL] YouTube Metadata Agent
This is a Metadata Agent for downloaded YouTube videos. It works by looking up metadata on YouTube using the YouTube video id. It is important to have this id in the filename, otherwise this agent can’t do the lookup. You can change the way the id is found in your filenames.
```

### Assign that agent to the Plex Library that contains these downloaded videos.