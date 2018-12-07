### BETA Test for Mediabutler...

1. `cd ~/community`
2. `sudo ansible-playbook community.yml --tags mediabutler`
3. Mediabutler settings file can be configured at `/opt/mediabutler/settings.json`
4. Invite bot to your server: https://discordapp.com/api/oauth2/authorize?client_id=354733331717554179&permissions=8&scope=bot
5. Enter `!login`
6. Then `!server`  (select your server by reacting)


**Commands:**

`!bot logchannel all #channel`

`all|admin|request|tvshow|movie|statsadmin|stats` are all the options, stats + statsadmin are the same just one contains more information than the other

`!np` or `!stats nowplaying`

(requires tautulli be configured) shows whats currently playing