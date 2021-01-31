# Welcome to the Community Wiki!

A place for crowd-sourced cloudbox apps and guides. 
* Community apps are [provided](https://github.com/Cloudbox/Community/wiki/Contribute) by Cloudbox members. They are not part of the standard Cloudbox install, but they are intended to work on a Cloudbox system.  
* Community Guides are also written by Cloudbox users to help others make the most of their system. 

# How to Install Community Apps 

Install the Community repo following these [directions](Install "An install guide for the Cloubox/Community repository.").  

Once you have the Repo installed, you can install any Community app with this command: 

```cd ~/community && sudo ansible-playbook community.yml --tags "TAG"```

## Apps

The list below is probably out of date.  You can always get the most up-to-date list of apps available by looking at the roles in the code section. Click on a role name, look at the code, and you can see what docker image is used, the subdomain that will be setup, and what volumes are mounted to the docker (/mnt, etc). 
* Master: https://github.com/Cloudbox/Community/tree/master/roles
* Develop: https://github.com/Cloudbox/Community/tree/develop/roles


| Tag         | Wiki                                                     | Official                                                     | Description                                                  |
| ---------------- | -------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| airdcpp          |                                                          | [gangefors/airdcpp-webclient](https://hub.docker.com/r/gangefors/airdcpp-webclient) | AirDC++ Web Client Docker image                              |
| airsonic         |                                                          | [linuxserver/airsonic](https://hub.docker.com/r/linuxserver/airsonic) | web-based media streamer                                     |
| alltube          |                                                          | [rudloff/alltube](https://hub.docker.com/r/rudloff/alltube)  | HTML GUI for youtube-dl                                      |
| asshama          | [Setup](https://github.com/Cloudbox/Community/wiki/Plex-Scanners-and-Agents) | [ZeroQI/Hama.bundle](https://github.com/ZeroQI/Hama.bundle)  | HTTP Anidb Metadata Agent                                    |
| bazarrx          |                                                          | [linuxserver/bazarr](https://hub.docker.com/r/linuxserver/bazarr) | Companion application to Sonarr and Radarr to manage and download subtitles |
| beets            |                                                          | [linuxserver/beets](https://hub.docker.com/r/linuxserver/beets) | Music library manager                                        |
| bitwarden        |                                                          | [bitwardenrs/server](https://hub.docker.com/r/bitwardenrs/server) | Bitwarden server API implementation written in Rust          |
| booksonic        |                                                          | [linuxserver/booksonic](https://hub.docker.com/r/linuxserver/booksonic) | Subsonic compatible app to stream your audiobooks to any pc or android phone |
| bookstack        |                                                          | [linuxserver/bookstack](https://hub.docker.com/r/linuxserver/bookstack) | Wiki designed for creating beautiful documentation           |
| calibre          | [Setup](https://github.com/Cloudbox/Community/wiki/eBooks:-Calibre-and-Calibre-web-(new)) | [linuxserver/calibre](https://docs.linuxserver.io/images/docker-calibre) | Calibre Server using a Guacamole interface                         |
| calibre-web      | [Setup](https://github.com/Cloudbox/Community/wiki/eBooks:-Calibre-and-Calibre-web-(new)) | [linuxserver/calibre-web](https://hub.docker.com/r/linuxserver/calibre-web) | Web interface for browsing, reading and downloading eBooks using an existing Calibre database |
| coder            |                                                          | [cdr/code-server](https://github.com/cdr/code-server)        | VS Code running on a remote server, accessible through the browser. |
| couchpotato      |                                                          | [linuxserver/couchpotato](https://hub.docker.com/r/linuxserver/couchpotato) | Automatic movie NZB and torrent downloader                   |
| deezloader-remix |                                                          | [bocki/deezloaderrmx](https://hub.docker.com/r/bocki/deezloaderrmx) | Download songs, playlists and albums directly from Deezer's Server |
| deluge           |                                                          | [linuxserver/deluge](https://hub.docker.com/r/linuxserver/deluge) | Lightweight BitTorrent client                                |
| delugevpn        |                                                          | [binhex/arch-delugevpn](https://hub.docker.com/r/binhex/arch-delugevpn) | Arch Linux base running Deluge, OpenVPN and Privoxy          |
| embystat         |                                                          | [uping/embystat](https://hub.docker.com/r/uping/embystat)    | Standalone Emby statistics server                            |
| epms             |                                                          | [mjarends/extendedpersonalmedia-agent](https://bitbucket.org/mjarends/extendedpersonalmedia-agent.bundle.git) | Advanced Metadata Agent for personal media files             |
| filebot          |                                                          | [jlesage/filebot](https://hub.docker.com/r/jlesage/filebot)  | Tool for organizing and renaming your movies, tv shows or anime, and music well as downloading subtitles and artwork |
| filebrowser      | [Setup](https://github.com/Cloudbox/Community/wiki/Filebrowser)                                                          | [filebrowser/filebrowser](https://hub.docker.com/r/filebrowser/filebrowser) | File management web interface to upload, delete, preview, rename and edit your files |
| filezilla        |                                                          | [jlesage/filezilla](https://hub.docker.com/r/jlesage/filezilla) | FileZilla is a cross-platform graphical FTP, SFTP, and FTPS file management tool with a vast list of features |
| funkwhale        |                                                          | [thetarkus/funkwhale](https://hub.docker.com/r/thetarkus/funkwhale) | Modern, self-hosted, free and open-source music server       |
| gazee            |                                                          | [linuxserver/gazee](https://hub.docker.com/r/linuxserver/gazee) | WebApp Comic Reader for your favorite digital comics         |
| gitea            |                                                          | [gitea/gitea](https://hub.docker.com/r/gitea/gitea)          | Community managed painless self-hosted Git service           |
| glances          |                                                          | [satzisa/glances](https://hub.docker.com/r/satzisa/glances)  | monitoring tool which aims to present a large amount of monitoring information through a curses or Web based interface |
| goplaxt          |                                                          | [xanderstrike/goplaxt](https://hub.docker.com/r/xanderstrike/goplaxt) | Alternative way to log Plex media playback to a Trackt account |
| gotify           |                                                          | [gotify/server](https://hub.docker.com/r/gotify/server)      | simple server for sending and receiving messages using web sockets |
| guacamole        |                                                          | [jasonbean/guacamole](https://hub.docker.com/r/jasonbean/guacamole) | Clientless remote desktop gateway that supports standard protocols like VNC and RDP |
| handbrake        |                                                          | [jlesage/handbrake](https://hub.docker.com/r/jlesage/handbrake) | Tool for converting video from nearly any format to a selection of modern, widely supported codecs |
| heimdall         |                                                          | [linuxserver/heimdall](https://hub.docker.com/r/linuxserver/heimdall) | a way to organize all the links to your most used web sites and web applications in a simple way |
| invoiceninja     |                                                          | [rxwatcher/docker-invoiceninja-nginx](https://hub.docker.com/r/rxwatcher/docker-invoiceninja-nginx) | open-source invoicing and time-tracking app                  |
| jdownloader2     |                                                          | [jlesage/jdownloader-2](https://hub.docker.com/r/jlesage/jdownloader-2) | Download management tool that makes downloading as easy and fast as it should be. |
| jellyfin         |                                                          | [linuxserver/jellyfin](https://hub.docker.com/r/linuxserver/jellyfin) | Alternative to the proprietary Emby and Plex, to provide media from a dedicated server to end-user devices via multiple apps |
| jirafeau         |                                                          | [jgeusebroek/jirafeau](https://hub.docker.com/r/jgeusebroek/jirafeau) | Allows you to easily upload a file and generate an unique link to it |
| kcptun-client    |                                                          | [horjulf/kcptun](https://hub.docker.com/r/horjulf/kcptun)    | A Stable & Secure Tunnel based on KCP. Fast, reliable and reduces tunnel latency by up to 40% by using just a little bit more bandwidth. |
| kcptun-server    |                                                          | [horjulf/kcptun](https://hub.docker.com/r/horjulf/kcptun)    | A Stable & Secure Tunnel based on KCP. Fast, reliable and reduces tunnel latency by up to 40% by using just a little bit more bandwidth. |
| kitana           |                                                          | [pannal/kitana](https://github.com/pannal/Kitana)            | Responsive Plex plugin web frontend                          |
| lazylibrarian    |                                                          | [thraxis/lazylibrarian-calibre](https://hub.docker.com/r/thraxis/lazylibrarian-calibre) | follow authors and grab ebooks and associated metadata       |
| logarr           |                                                          | [monitorr/logarr-alpha](https://hub.docker.com/r/monitorr/logarr-alpha) | Self-hosted, single-page, log consolidation tool written in PHP |
| mariadb          |                                                          | [linuxserver/mariadb](https://hub.docker.com/r/linuxserver/mariadb) | one of the most popular database servers. Made by the original developers of MySQL |
| mediabutler      |                                                          | [mediabutler/server](https://hub.docker.com/r/mediabutler/server) | personal media companion, providing a unified experience for several applications that you may be using |
| medusa           |                                                          | [linuxserver/medusa](https://hub.docker.com/r/linuxserver/medusa) | Automatic TV show downloader                                 |
| mellow           |                                                          | [voidp/mellow](https://hub.docker.com/r/voidp/mellow)        | Connects Discord with your internal API's like OMBI, Sonarr, Radarr, and Tautulli. |
| minecraft        |                                                          | [itzg/minecraft-server](https://hub.docker.com/r/itzg/minecraft-server) | Minecraft Server that will automatically download the latest stable version at startup |
| mongodb          |                                                          | [mongo](https://hub.docker.com/_/mongo)                      | MongoDB document databases provide high availability and easy scalability |
| monitorr         |                                                          | [monitorr/monitorr](https://hub.docker.com/r/monitorr/monitorr) | Webfront to live display the status of any webapp or service |
| mylar            |                                                          | [linuxserver/mylar](https://hub.docker.com/r/linuxserver/mylar) | automated Comic Book downloader (cbr/cbz) for use with SABnzbd, NZBGet and torrents |
| nextcloud        |                                                          | [linuxserver/nextcloud](https://hub.docker.com/r/linuxserver/nextcloud) | self-hosted productivity platform that keeps you in control  |
| nowshowing       |                                                          | [ninthwalker/nowshowing](https://hub.docker.com/r/ninthwalker/nowshowing) | provides a summary of new media that has recently been added to Plex |
| nzbhydra         |                                                          | [linuxserver/hydra](https://hub.docker.com/r/linuxserver/hydra) | meta search for NZB indexers                                 |
| ombix            |                                                          | [hotio/ombi](https://hub.docker.com/r/hotio/ombi)            | automatically gives your shared Plex or Emby users the ability to request content by themselves |
| organizrv1       |                                                          | [lsiocommunity/organizr](https://hub.docker.com/r/lsiocommunity/organizr) | one stop shop for your Servers Frontend                      |
| ouroboros        |                                                          | [pyouroboros/ouroboros](https://hub.docker.com/r/pyouroboros/ouroboros) | Ouroboros will monitor (all or specified) running docker containers and  update them to the (latest or tagged) available image in the remote  registry |
| plex2            |                                                          | [cloudb0x/plex](https://hub.docker.com/r/cloudb0x/plex)      | Enhanced version of the [plexinc/pms-docker](https://github.com/plexinc/pms-docker) Docker image |
| pyload           |                                                          | [cobraeti/pyload](https://hub.docker.com/r/cobraeti/pyload)  | Download Manager written in pure Python                      |
| qbittorrent      |                                                          | [linuxserver/qbittorrent](https://hub.docker.com/r/linuxserver/qbittorrent) | Torrent client                                               |
| quassel          |                                                          | [linuxserver/quassel-core](https://hub.docker.com/r/linuxserver/quassel-core) | modern, cross-platform, distributed IRC client, meaning that one (or  multiple) client(s) can attach to and detach from a central core |
| radarrx          |                                                          | [hotio/radarr](https://hub.docker.com/r/hotio/radarr)        | automatically downloads movies via Usenet and BitTorrent     |
| resilio-sync     |                                                          | [resilio/sync](https://hub.docker.com/r/resilio/sync)        | Fast, private file sharing for teams and individuals         |
| rocketchat       |                                                          | [rocketchat/rocket.chat](https://hub.docker.com/r/rocketchat/rocket.chat) | Ultimate Open Source WebChat Platform                        |
| sickchill        |                                                          | [linuxserver/sickchill](https://hub.docker.com/r/linuxserver/sickchill) | Automatic Video Library Manager and Downloader for TV Shows  |
| sonarrx          |                                                          | [hotio/sonarr](https://hub.docker.com/r/hotio/sonarr)        | Automatic Video Library Manager and Downloader for TV Shows  |
| speedtest        |                                                          | [satzisa/html5-speedtest](https://hub.docker.com/r/satzisa/html5-speedtest) | very lightweight Speedtest implemented in Javascript, using XMLHttpRequest and Web Workers |
| sshwifty         |                                                          | [niruix/sshwifty](https://hub.docker.com/r/niruix/sshwifty)  | SSH and Telnet connector made for the Web                    |
| subsonic         |                                                          | [theultimatecoder/subsonic](https://hub.docker.com/r/theultimatecoder/subsonic) | Subsonic music streamer                                      |
| synclounge       |                                                          | [starbix/synclounge](https://hub.docker.com/r/starbix/synclounge) | Enjoy Plex with your friends. In Sync. Together.             |
| tdarr            | [Setup](https://github.com/Cloudbox/Community/wiki/Tdarr) | [haveagitgat/tdarr_aio](https://hub.docker.com/r/haveagitgat/tdarr_aio) | Audio/Video library analytics + transcode automation using FFmpeg/HandBrake + video health checking |
| telly            |                                                          | [tellytv/telly](https://hub.docker.com/r/tellytv/telly)      | IPTV proxy for Plex Live written in Golang. Makes IPTV appear as a TV tuner for Plex LiveTV and DVR functions. |
| thelounge        |                                                          | [linuxserver/thelounge](https://hub.docker.com/r/linuxserver/thelounge) | web IRC client that you host on your own server              |
| transmissionvpn  |                                                          | [haugene/transmission-openvpn](https://hub.docker.com/r/haugene/transmission-openvpn) | Torrent client with integrated VPN capabilities              |
| transmissionx    | [Setup](https://github.com/Cloudbox/Community/wiki/transmissionx) | [linuxserver/transmission](https://hub.docker.com/r/linuxserver/transmission) | lightweight torrent client - role to create multiple roles (default is one)               |
| unifi            |                                                          | [linuxserver/unifi-controller](https://hub.docker.com/r/linuxserver/unifi-controller) | Software is a powerful, enterprise wireless software engine  ideal for high-density WiFi client deployments requiring low latency and high uptime performance |
| unmanic          |                                                          | [josh5/unmanic](https://hub.docker.com/r/josh5/unmanic)      | Simple tool for optimising your video library to a single format |
| vnstat           |                                                          | [amarston/vnstat-dashboard](https://hub.docker.com/r/amarston/vnstat-dashboard) | Provides beautiful hourly, daily, and monthly network activity statistics |
| watchtower       |                                                          | [containrrr/watchtower](https://hub.docker.com/r/containrrr/watchtower) | process for automating Docker container base image updates   |
| wordpress        |                                                          | [wordpress](https://hub.docker.com/_/wordpress)              | The WordPress rich content management system can utilize plugins, widgets, and themes |
| xteve            |                                                          | [dnsforge/xteve](https://hub.docker.com/r/dnsforge/xteve)    | xTeVe emulates a SiliconDust HDHomeRun OTA tuner, which allows it to  expose IPTV style channels to software, which would not normally support it |
| znc              |                                                          | [horjulf/docker-znc](https://hub.docker.com/r/horjulf/docker-znc) | IRC network bouncer or BNC                                   |


# Misc Guides

## General Stuff
- [Multiple Radarr/Sonarr/Lidarr/etc](/Cloudbox/Community/wiki/arrX "")
- [IPTV](/Cloudbox/Community/wiki/IPTV "")
- [NZBGet](/Cloudbox/Community/wiki/NZBGet "")
- [Varken](/Cloudbox/Community/wiki/Varken "")
- [Handy command list](/Cloudbox/Community/wiki/Handy-command-list "")
- [[Traktarr Tips]]

## Linux Stuff
- [Cloudbox Aliases](/Cloudbox/Community/wiki/Cloudbox-Aliases "")
- [User crontab example](/Cloudbox/Community/wiki/User-crontab-example "")

## Plex
- [Custom python plexlibrary libraries](/Cloudbox/Community/wiki/Custom-python-plexlibrary-libraries "")
- [Speed up Plex / Emby / Jellyfin](/Cloudbox/Community/wiki/Speed-up-Plex---Emby---Jellyfin "")
- [Tautulli Custom Scripts](/Cloudbox/Community/wiki/Tautulli-Custom-Scripts "")
- [Plex Scanners and Agents](/Cloudbox/Community/wiki/Plex-Scanners-and-Agents "")

## Organizr
- [[Organizr Auth for Nginx Proxy Apps|Organizr Auth for Nginx Proxy Apps]]

## Downloading
- [AMZN Release Method](/Cloudbox/Community/wiki/AMZN-Release-Method "")
- [Hardlinking Guide](/Cloudbox/Community/wiki/Hardlinking-Guide "")
- [Quality Release Groups](/Cloudbox/Community/wiki/Quality-Release-Groups "")
- [Silent's Naming Convention](/Cloudbox/Community/wiki/Silent's-Naming-Convention "")
- [Simple Renaming](/Cloudbox/Community/wiki/Simple-Renaming "")
- [Trakt Lists](/Cloudbox/Community/wiki/Trakt-Lists "")
- [YouTube Channels](/Cloudbox/Community/wiki/Downloading-YouTube-channels "")

## STRM
- [[Drive Strm]]


