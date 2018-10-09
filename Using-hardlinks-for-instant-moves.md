**Before you start, clear all folders & files from `/mnt/local/downloads/` and make sure NZBGet / rutorrent have no stored files in them.**

1. `cd ~/cloudbox`
2. Set as follows using... `nano settings.yml`
```
downloads:
  nzbs: /mnt/local/downloads/nzbs
  torrents: /mnt/local/downloads/torrents
```
3. `docker stop sonarr,sonarr4k,radarr,radarr4k,nzbget,rutorrent`
4. Set as follows using `nano /opt/rutorrent/rtorrent/rtorrent.rc` 
```
# Default directory
directory.default.set = /downloads/torrents/rutorrent/completed

############################################################################

# move completed downloads from incoming/ to completed/
# method.insert = d.get_finished_dir, simple, "cat=/downloads/torrents/rutorrent/completed/,$d.custom1="
# method.insert = d.data_path, simple, "if=(d.is_multi_file), (cat,(d.directory),/), (cat,(d.directory),/,(d.name))"
# method.insert = d.move_to_complete, simple, "d.directory.set=$argument.1=; execute=mkdir,-p,$argument.1=; execute=mv,-u,$argument.0=,$argument.1=; d.save_full_session="
# method.set_key = event.download.finished,move_complete,"d.move_to_complete=$d.data_path=,$d.get_finished_dir="
```
5. `docker start nzbget`
6. If anything starts to download, **stop it and delete it.** 
7. In NZBGet, go to `Settings` then `Paths`.
8. Set `MainDir` to `/downloads/nzbs/nzbget`, leave the rest as default i.e. ${MainDir}/completed etc