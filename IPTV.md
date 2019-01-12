Summarising the steps taken to enable IPTV in Plex via the built in DVR:

### Any IPTV proxy:
* Subscribe to an IPTV service that provides an m3u playlist for their streams (like Iris, Vaders etc).  Specifics as to what telly requires are over at the [telly wiki](https://github.com/tellytv/telly/wiki/Prerequisites%3A-IPTV-Account).
* For Iris: you'll need to contact them and ask them to enable VPN access so that you can use it on Hetzner, OVH etc.  Some IPTV providers will not enable their version of this feature and will not work from a datacenter server.  YMMV, but Vader has fallen into this bucket for some.

### Telly 1.0 (`telly`) or 1.1 (`tellydev`):
* You'll need to trim down the available channels to a manageable number for our DVR of choice (420 or less).  There are paid and free ways to accomplish this.  See the [telly wiki on channel count](https://github.com/tellytv/telly/wiki/Channel-number-limit).
* You'll then need to add reliable EPG data to your new filtered channels list.  You can use your provider's EPG or a paid service like IPTV-EPG (500 channels subscription recommended) to add the correct EPG data. Use your m3u from Xtreme Editor with IPTV-EPG if you subscribe to both.
* For IPTV-EPG: you'll need to contact them and ask them to enable VPN access for you to be able to add it to your Cloudbox.
* For IPTV-EPG: With telly 1.0, you can enable `Display LCN tag in EPG XML` in your account settings to get better channel numbers in Plex.

### Using `telly` tag from Cloudbox:

> This tag installs telly version 1.0.  The most current telly config information can be found at the [telly wiki](https://github.com/tellytv/telly/wiki).

* Download a copy (wget) of your IPTV-EPG .xml locally, like in `/opt/scripts/plex/myepg.xml`, so that you can load it quickly. You'll probably want to cron this task at some point.
* Add your .m3u from IPTV-EPG into your Cloudbox `adv_settings.yml` telly section.
* Install telly in your Cloudbox via the 'telly' tag. `sudo ansible-playbook cloudbox.yml --tags telly`.
* Restart your Plex Docker (docker stop plex && docker start plex).

### Using `tellydev` tag from Cloudbox community [RECOMMENDED]:

> This tag installs telly version 1.1.  The most current telly config information can be found at the [telly wiki](https://github.com/tellytv/telly/wiki).

* You'll need to trim down the available channels to a manageable number for our DVR of choice (420 or less for telly), so use something like Xtream Editor (you'll need to pay for Gold) to achieve this. Use the link to your m3u from your IPTV service here.  Telly 1.0 also has [built-in filtering](https://github.com/tellytv/telly/wiki/Running-Telly%3A-Filtering) you can use to accomplish this.  The telly wiki has [some details](https://github.com/tellytv/telly/wiki/Channel-number-limit).
* You'll then need to add reliable EPG data to your new filtered channels list.  If your IPTV p[rovider gives you EPG [most do] and you enter the URL in the telly config, telly will republish the EPG with matching channel numbers, which makes the Plex setup easier later on.  
* For IPTV-EPG: you'll need to contact them and ask them to enable VPN access for you to be able to add it to your Cloudbox.
* For IPTV-EPG: you can enable `Display LCN tag in EPG XML` in your account settings to get better channel numbers in Plex.
* edit the community settings.yml:
```
tellydev:
   streams: 1
   provider_name: CloudTV
   m3u_url: /opt/telly/file.m3u or URL2M3U
   epg_url: /opt/telly/file.xml or URL2XML
   filter: USA
```
You must have `streams`, `m3u_url`, and `epg_url`.  You will need to define a filter, but that's beyond the scope of this article.  See the [telly wiki about filtering](https://github.com/tellytv/telly/wiki/Running-Telly%3A-Filtering).
* Install telly in your Cloudbox via the Community 'tellydev' tag. `sudo ansible-playbook community.yml --tags tellydev`.
* The tag will install a basic config file in `/opt/tellydev/telly.config.json`.  See the telly wiki for [config file details](https://github.com/tellytv/telly/wiki/Running-Telly%3A-Config-File).
* Restart your Plex Docker (docker stop plex && docker start plex).

### Using `telly2` tag from Cloudbox community [NOT RECOMMENDED]:
> The `telly2` role in this Community repository installs 1.5, which is configured using a web interface and is an early unsupported alpha.  Almost nothing above applies to 1.5 and there is no documentation currently available for 1.5.  

### Adding the DVR to Plex:
* [All together now] The telly wiki covers [adding telly to Plex](https://github.com/tellytv/telly/wiki/Adding-Telly-to-Plex) in great detail.
* Open Plex Web, go to Settings, Server, Live TV & DVR and use `telly:6077` (1.0) or `tellydev:6077` (1.1) as your `HDHOMERUN DEVICE ADDRESS`. Hit Connect once, then "Continue".
* The best option for country / region is probably UK and SKY HD for Iris. This has 95% of the channels you get with an Iris sub.  Unless you're using Plex' EPG, this setting doesn't really matter.
* for telly 1.0, add the EPG data from `/scripts/plex/myepg.xml` you saved previously, then fixes any errors as you go through the wizard. Add any missing guide data in the channel mapper.
* for telly 1.1, enter `http://tellydev:6077/epg.xml` for the EPG.  All the channels will auto-match.
* Hit save.
* Wait for Plex to load your guide, enjoy DVR via Plex.
