Deluge is a torrent client that can be used as an alternative to rutorrent.

# **Installing**
To install deluge clone the community github repository and enter the following commands:

    cd ~/community
    sudo ansible-playbook community.yml --tags deluge

# **Configuration**

Access deluge at https://deluge.YOURDOMAIN.com

> The default password is "deluge", you will be prompted to change this
> when first logging in.

Click Preferences in the top bar and on the Downloads section enter /downloads/torrents as the folder to download to.

![Download Section Screenshot](https://i.imgur.com/Tt7fHVj.png)

Click Plugins and enable the labels plugin.

![Plugins Section Screenshot](https://i.imgur.com/03BlIc6.png)

You can change the settings in queue to match your preferred ratio requirements.


# **Adding to Sonarr/Radarr**

To add deluge as a download client in Sonarr/Radarr use the following settings. Both are able to remove completed torrents after they have finished seeding.

![Download Client Screen](https://i.imgur.com/PpMKBKx.png)

