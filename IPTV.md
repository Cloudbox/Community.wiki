Summarising the steps taken to enable IPTV in Plex via the built in DVR:

* Subscribe to an IPTV service that provides an m3u playlist for their streams (like Iris).
* For Iris: you'll need to contact them and ask them to enable VPN access for you to be able to add it to your CB.
* You'll need to trim down the available channel to a manageable number for our DVR of choice (420 or less for telly), so use something like Xtream Editor (you'll need to pay for Gold) to achieve this. Use your m3u from your IPTV service here.
* You'll then need to add reliable EPG data to your new filtered channels list, so use something like IPTV-EPG (500 channels subscription recommended) to add the correct EPG data. Use your m3u from Xtreme Editor here.
* For IPTV-EPG: you'll need to contact them and ask them to enable VPN access for you to be able to add it to your CB.
* For IPTV-EPG: you can enable 'Display LCN tag in EPG XML' in your account settings to get better channel numbers in Plex.
* Download a copy (wget) of your IPTV-EPG .xml locally, like in /opt/telly/myepg.xml, so that you can load it quickly. You'll probably want to cron this task at some point.
* Add your m3u from IPTV-EPG into your 'advanced_settings.yml' telly section.
* Install telly in your CB via the telly tag. (sudo ansible-playbook cloudbox.yml --tags telly).
* Restart your Plex Docker (docker stop plex && docker start plex).
* Enable and add the Plex DVR service, use manual search and type telly:6077. Hit Connect once, then Continue would be enabled, so press that.
* Add the EPG data from /opt/telly/myepg.xml you saved previously, then fixes any errors as you go through the wizard.
* Wait for Plex to load your guide, and you're good to go.