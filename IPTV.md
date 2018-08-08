Summarising the steps taken to enable IPTV in Plex via the built in DVR:

* Subscribe to an IPTV service that provides an m3u playlist for their streams (like Iris, Vaders etc).
* For Iris: you'll need to contact them and ask them to enable VPN access so that you can use it on Hetzner, OVH etc.
* You'll need to trim down the available channels to a manageable number for our DVR of choice (420 or less for telly), so use something like Xtream Editor (you'll need to pay for Gold) to achieve this. Use the link to your m3u from your IPTV service here.
* You'll then need to add reliable EPG data to your new filtered channels list, so use something like IPTV-EPG (500 channels subscription recommended) to add the correct EPG data. Use your m3u from Xtreme Editor here.
* For IPTV-EPG: you'll need to contact them and ask them to enable VPN access for you to be able to add it to your Cloudbox.
* For IPTV-EPG: you can enable `Display LCN tag in EPG XML` in your account settings to get better channel numbers in Plex.
* Download a copy (wget) of your IPTV-EPG .xml locally, like in `/opt/scripts/plex/myepg.xml`, so that you can load it quickly. You'll probably want to cron this task at some point.
* Add your .m3u from IPTV-EPG into your Cloudbox `adv_settings.yml` telly section.
* Install telly in your Cloudbox via the 'telly' tag. `sudo ansible-playbook cloudbox.yml --tags telly`.
* Restart your Plex Docker (docker stop plex && docker start plex).
* Open Plex Web, go to Settings, Server, Live TV & DVR and use `telly:6077` as your `HDHOMERUN DEVICE ADDRESS`. Hit Connect once, then "Continue".
The best option for country / region is probably UK and SKY HD for Iris. This has 95% of the channels you get with an Iris sub.
* Add the EPG data from `/opt/scripts/plex/myepg.xml` you saved previously, then fixes any errors as you go through the wizard.
* Add any missing guide data in the channel mapper.
* Hit save.
* Wait for Plex to load your guide, enjoy DVR via Plex.

