Deluge is a torrent client that can be used as an alternative to rutorrent.

# **Installing**
To install deluge clone the community github repository and enter the following commands:

    cd ~/community
    sudo ansible-playbook community.yml --tags deluge

# **Configuration**

Access deluge at https://deluge.YOURDOMAIN.com

> The default password is "deluge", you will be prompted to change this
> when first logging in.

Click Preferences in the top bar and on the Downloads section enter the following paths:
* Download to: /downloads/torrents/deluge/incoming
* (optional) Move completed to: /downloads/torrents/deluge/completed
* (optional) Autoadd .torrent files from: /downloads/torrents/deluge/watched

![Download Section Screenshot](https://i.imgur.com/I8LtIhC.png)

Select Network section, uncheck 'Use Random Ports' under 'Incoming Ports' and set both input fields to 58112.

![Network Section Screenshot](https://i.imgur.com/ijeCUBx.png)

Click Plugins and enable the labels plugin.

![Plugins Section Screenshot](https://i.imgur.com/sfDr8xc.png)

You can change the settings in queue to match your preferred ratio requirements.


# **Adding to Sonarr/Radarr**

To add deluge as a download client in Sonarr/Radarr use the following settings. Both are able to remove completed torrents after they have finished seeding.

![Download Client Screen](https://i.imgur.com/PpMKBKx.png)

