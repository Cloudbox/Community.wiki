*a.k.a. Cloudy with a Chance of Ratio*

Cloudseeding is the art of long-term seeding your torrent files from a mounted teamdrive. With unlimited storage on Google Drive, there is no reason to stop seeding files just to clear space. Nor do you need to pay for add-on hard drives for your server just to keep seeding.

******************** 
>Cloudseeding is an __advanced skill__ for those who are experts with how torrent clients work, comfortable with managing mounts, tweaking cache settings, and those who can troubleshoot their own issues.  It is NOT supported by Cloudbox, so do not post in the Discord Support channel if you run into problems. 
>Do not take this on if you do not have a complete understanding of the process.
******************** 

There are many ways you can approach this. I will give an outline of what you need and a suggested workflow, then you can modify the details to suit your needs.   

## Qbittorrent

Qbittorrent is the recommended torrent client that works with a mounted TD. Many other clients will not work; rutorrent definitely will not. 

Qbit is available as a [Cloudbox Community](https://github.com/Cloudbox/Community/wiki) role.  

`
cd ~/cloudbox; git fetch &> /dev/null; git reset --hard @{u} &> /dev/null; sudo ansible-playbook cloudbox.yml --tags qbittorrent
`

What if you already use rutorrent, deluge, transmission, or some other client and don't want to stop using it? That is fine. You can split your usage so that new downloads and initial seeding take place in your usual client, and then move torrents to qbit only when they are ready for long-term seeding.  You could also run two instances/dockers of qbit. For instance, if you need the RSS capabilities of rutorrent, you can continue using it as you do now, but you will move torrents into qbit as needed.  


## The Torrent Teamdrive

You need to place your torrent files on a teamdrive. For purposes of this guide, I call the TD `torrents`, and put in place a similar file structure to what is in your `/mnt/local/downloads/torrents` directory.  It's your choice what you want to keep on your TD, but I only want what is in my Completed folder.  My rclone path looks like this: `torrents:completed` and my mounted drive path looks like `/mnt/torrents/completed`

Note: We use a teamdrive instead of My Drive because a TD can use service accounts as credentials.  You will need to rotate credentials on your torrent mount if you are getting a lot of API hits (tips on this below). 


### Filling Your TD

I recommend using either [sasync](https://github.com/88lex/sasync) or [Crop](https://github.com/l3uddz/crop), whichever works best for you. You'll want an initial copy of your completed torrents folder, then you want a cron job to keep it up-to-date.  I backup my completed torrents every 4 hours. 

You'll need to be careful to use rclone `copy`, not sync, because as you bring up torrents from the cloud in qbit, and delete them from the local disk, you do not want sync to also delete them in the cloud.

Alternatively, if you choose to use a single qbit for everything (initial downloads, regular seeding, and cloud seeding), then once you import your existing torrents into qbit, you do not need to have a separate job moving the torrents to the TD in the background.  You can simply change the Save Path and it will move it for you. 


### Mounting Your TD

I recommend that you mount this TD using special settings already tweaked for cloudseeding. Use [MaxKowalski's smount](https://github.com/maximuskowalski/smount/tree/develop) with `MSTYLE=csd` in the config.  

Sample settings: 
```bash
#######################
CSD MOUNT SETIINGS
#######################
--allow-other \
 --drive-skip-gdocs \
 --fast-list \
 --rc \
 --rc-no-auth \
 --rc-addr=localhost:\${RCLONE_RC_PORT} \
 --dir-cache-time=36h \
 --poll-interval=60s \
 --timeout=30m \
 --vfs-cache-max-age=36h \
 --vfs-cache-mode=full \
 --vfs-cache-poll-interval=30s \
 --vfs-read-chunk-size=8M \
 --vfs-read-chunk-size-limit=512M \
 --vfs-cache-max-size=50G \
 --tpslimit-burst=50 \
 --transfers=16 \
 --checkers=12 \
 --async-read=true \
 --no-checksum \
 --no-modtime \
 ```
Note that you should adjust the settings for your needs, especially the size of `--vfs-cache-max-size=50G`


## Rclone_gclone or SA Rotate

If you do not already have a healthy number of Service Accounts, use Lex's [Safire](https://github.com/88lex/safire) tool to generate more. 

Then, you need a way to rotate Service Accounts on your mounted TD when you hit the limits of downloading or API hits.  You have two choices:

* **Rclone_gclone** is l3uddz's combined fork of rclone and gclone. It is sometimes referred to as lclone (for l3uddz-clone), but this is not an official name. You can use rclone_gclone as a drop-in replacement for rclone throughout your system.  It is based on the latest rclone so it can do anything regular rclone does, but with the enhanced benefit that it will rotate SAs anytime you them while uploading, syncing, or on your mounts.  Check the Discord Crop channel for the latest compiled version of https://github.com/l3uddz/rclone/tree/feat/sa-cycle

* **SA Rotate** is Lex and Visorak's script purpose built just for your mounts. Like rclone_gclone, anytime it receives feedback (an error message) from Google that the SA used on your mount is depleted, it will automatically change out the SA in your rclone config to the next one available. You can set the config to always skip ahead 100 SAs so that you are hitting the next project, which is beneficial when you get API bans (bans are per project, not per SA). https://github.com/Visorask/sarotate


## Filling Qbit 
If you already use qbit and your torrents are already loaded, then all you need to do is change the save path to the new cloud mount. You are done. 

If you are switching to qbit, here are the basic steps: 
* In the original client, stop the torrent. You can do many torrents at once by using  shift+click to choose the rows you want.  
* Export the .torrent file.  In rutorrent, you can do this with a right click. 
* Place the .torrent in the watched folder that is mapped to the torrent cloud directory 
* Qbit will pull it in very quickly, usually within seconds, and start "checking" it.  Once verified, it will changed to either a "completed" or "seeding" status, depending if you have qbit set to pause or automatically start. 
* Assign a category label and start seeding.
* Go back to the original client and remove the torrent + data. 

You can import in hundreds at a time. If you do too many qbit will start throwing errors at you.  

**Dealing with subfolders**
If you use labels and have completed torrents in subfolders, then you need a way to tell qbit where to look for the completed file. For instance, I have an audiobooks label, and the files are in /completed/audiobooks. I made a watch folder specific to audiobooks (watched_abooks), and mapped the location to `/mnt/torrents/completed/audiobooks`.  Now when I put a .torrent in the watched_abooks folder, qbit knows to look in that specific location for the file. Similarly, I have watch folders that correspond to other subfolders (movies, tv, ebooks). I export/import by label to make life easier.


## Cloudseeding Workflow

Remember, there are many ways you can approach this part.  Once you have qbit and a filled, mounted TD of files, it's just like managing any torrent files. No special tricks here, qbit does not care that the files in `/mnt/torrents/completed` are actually in the cloud. 