# _Article WIP_
Manage your 4K library with an additional Radarr install.

# 1. Install
To install Radarr 4K [clone the community github repository](https://github.com/Cloudbox/Community#clone-this-repo) and enter the following commands:

1. ``cd ~/community``

2. ``sudo ansible-playbook community.yml --tags radarr4k``

# 2. Libraries

1. [Configure your 4K folder structure & edit config's accordingly](https://github.com/Cloudbox/Cloudbox/wiki/Customizing-Plex-Libraries).

# 3. URL
To access Radarr 4K, visit https://radarr4k.yourdomain.com

# 4. Settings
## i. General
1. Go to "Settings" -> "General".

2. Set "Advanced Settings": `Shown`

### Start-Up
* "Bind Address: `*`

* "Port Number": `7878`

* "URL Base": `blank`

* "Enable SSL": `No` (SSL is handled by Nginx-Proxy)

* "Open browser on start": `No`

## Security
* "Authentication": `Forms (Login page)` (can also be set to `Basic (Browser popup)` but [Portainer](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-Portainer) will show as Unhealthy.)

* "Username": _your Radarr 4K username_

* "Password": _your Radarr 4K password_

## Proxy Settings
* "Use Proxy": `No`
## Logging
* "Log Level": `Debug`
## Analytics
* "Enable": `No `(your preference)
## Updates
* "Branch": `nightly`

* "Automatic": `Off`

## Save
* Click "Save".
# ii. Media Management
* Go to "Settings" -> "Media Management".

* Set "Advanced Settings": `Shown`

## Movie Naming
* "Rename Movies": `Yes`

* "Replace Illegal Characters": `Yes`

* Colon Replacement Format: `Replace with Space Dash`

* Set your preferred naming format (you can use the ones mentioned below).

 <details>
   <summary>Plex's Naming Preference</summary> <br />

    Example: <br />

`    /Guardians of the Galaxy (2014)/Guardians of the Galaxy (2014).mkv`
    

    Standard Movie Format: <br />
`    {Movie Title} ({Release Year})`

    Movie Folder Format: <br />
`    {Movie Title} ({Release Year})`

    Reference: https://support.plex.tv/articles/200381023-naming-movie-files/  <br />
   </details><br />


   <details>
   <summary>Radarr's Wiki Example</summary> <br />

    Example:  <br />
    ```
    The Movie Title (2010) - [ULTIMATE EXTENDED EDITION][BLURAY-1080P PROPER][DTS 5.1][X264]-EVOLVE.mkv
    ```

    Standard Movie Format: <br />
    ```
    {Movie Title} ({Release Year}) - {[EDITION TAGS]}{[QUALITY FULL]}{[MEDIAINFO AUDIOCODEC}{ MEDIAINFO AUDIOCHANNELS]}{[MEDIAINFO VIDEOCODEC]}{-RELEASE GROUP}
    ```

    Reference: https://github.com/Radarr/Radarr/wiki/Sorting-and-Renaming
   </details><br />


   <details>
   <summary>Desimaniac's Naming Preference</summary> <br />

    Example:  <br />
    ```
    /Guardians of the Galaxy (2014)/Guardians.of.the.Galaxy.2014.1080p.BluRay.x264-SPARKS.mkv
    ```

    Reference: https://github.com/desimaniac/docs/blob/master/my_sonarr_and_radarr_naming_preferences.md
   </details>

## Folders
* "Create empty movie folders": `No`

* "Automatically Rename Folders": `No`

* "Movie Paths Default to Static": `No`

## Importing
* "Skip Free Space Check": `No`

* "Use Hardlinks instead of Copy": `No`

* "Import Extra Files": `Yes` (can be your preference)

* "Extra File Extensions": `srt, sub, idx, rar`

## File Management
* "Ignore Deleted Movies": `No `(can be your preference)

* "Download Propers": `No `(can be your preference)

* "Analyse video files": `No`

* "Change File Date": `None`

* "Recycle Bin": _blank _(Rclone deletes are sent to Gdrive trash folder, anyway)

## Permissions
* Set Permissions: `No`
## Save
* Click "Save".
# iii. Download Client
1. Go to "Settings" -> "Download Client".

2. Completed Download Handling

   - Enable: `Yes`

   - Remove: `Yes`

3. Failed Download Handling

   - Redownload: `Yes`

   - Remove: `Yes`

## NZBGet
1. Add a new "NZBGet" download client.

2. Add the following:

    1. Name: NZBGet

    1. Enable: `Yes`

    1. Host: `nzbget`

    1. Port: `6789`

    1. Username: [Your NZBGet Username](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-NZBGet#security)

    1. Password: [Your NZBGet Password](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-NZBGet#security)

    1. Category: `radarr4k`

    1. Use SSL: `No`

    1. Add Paused: `No`

3. Your settings will look like this:

![Radarr4k NZBGet Downloader
](https://camo.githubusercontent.com/f828d9d49fd8540162327b78892d09ad7696fc33/68747470733a2f2f692e696d6775722e636f6d2f4a624e3445634b2e706e67)


4. Click "Save" to add NZBGet.

## ruTorrent
1. Add a new "rTorrent" download client.

2. Add the following:

    i. Name: ruTorrent

    ii. Enable: `Yes`

    iii. Host: `rutorrent`

    iv. Port: `80`

    v. URL Path: `RPC2`

    vi. Use SSL: `No`

    vii. Username: [Your ruTorrent Username](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-ruTorrent#login)

    viii. Password: [Your ruTorrent Password](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-ruTorrent#login)

    ix. Category: `radarr`

    x. Directory: _Leave Blank_

Your settings will now look like this:

![](https://camo.githubusercontent.com/80616313540acc8ab7ae07d7d6de95f19195c640/687474703a2f2f692e696d6775722e636f6d2f584842364e4e322e706e67)

Radarr ruTorrent Downloader

4. Click "Save" to add ruTorrent.

## iv. Indexers

### NZBHydra2
Click "Settings" -> "Indexers".

Click Add Indexer (`+`).

Select "Newznab".

Add the following:

    i. Name: NZBHydra2

    ii. Enable RSS Sync: Your Preference

    iii. Enable Search: Your Preference

    iv. URL: `http://nzbhydra2:5076`

    v. API Key: [Your NZBHydra2 API Key](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-NZBHydra2#4-api-key)

    vi. Categories: `5030,5040,5050,5045`

    vii. Additional Parameters: Leave Blank

Your settings will look like this:

![Radarr 4K NZBHydra2](https://camo.githubusercontent.com/512206176bb95b1051d783a0abe82c52838be061/68747470733a2f2f692e696d6775722e636f6d2f4c52414e544f552e706e67)
6. Click "Save" to add NZBHydra2.

Note: The "Test" will keep failing until you add an indexer in [NZBHydra2](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-NZBHydra2).

### Jackett
Note: Each Indexer will need to be added separately.

1. Click "Settings" -> "Indexers".

2. Click Add Indexer (+)

3. Select "Torznab".

4. Add the following:

    i. Name: Indexer Name

    ii. Enable RSS Sync: _Your Preference_

    iii. Enable Search: _Your Preference_

    iv. URL: [Indexer's Torznab Feed](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-Jackett#3-adding-indexers-to-sonarrradarr)

    v. API Key: [Your Jackett API Key](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-Jackett#3-adding-indexers-to-sonarrradarr)

    vi. Categories: `5030,5040,5050,5045`

    vii. Additional Parameters: Leave Blank

5. Your settings will look like this:

![Radarr 4K Jackett](https://camo.githubusercontent.com/146f483312aacac2694c10990975d0c20cfbfeee/68747470733a2f2f692e696d6775722e636f6d2f543976727241572e706e67)

6. Click "Save" to add the indexer.

## v. Connect
### Torrent Cleanup
Torrent Cleanup Script is a custom script that will cleanup torrents from ruTorrent that were auto-extracted, but still being seeded. So if the script detects that .rar/.zip files are in the folder that Radarr just imported from, it will delete the imported video file(s), leaving just the .rar/.zip files for seeding.

1. Click "Settings" -> "Connect".

2. Add a new "Custom Script".

3. Add the following:

    i. Name: Torrent Cleanup

    ii. On Grab: `No`

    iii. On Download: `Yes`

    iv. On Upgrade: `Yes`

    v. On Rename: `No`

    vi. Path: `/scripts/torrent/TorrentCleanup.py`

    vii.Arguments: `radarr4k`

4. The settings will look like this:

![Radarr 4K Torrent Cleanup Script Cloudbox](https://camo.githubusercontent.com/90a7e8d356669c6820bb3f95466d72519fb6c4b0/687474703a2f2f692e696d6775722e636f6d2f50554e414765642e706e67)

5. Click "Save" to add the Torrent Cleanup script.
## Plex Autoscan
1. Click "Settings" -> "Connect".

2. Add a new "Webhook".

3. Add the following:

    i. Name: Plex Autoscan

    ii. On Grab: No

    iii. On Download: Yes

    iv. On Upgrade: Yes

    v. On Rename: Yes

    vi. Filter Movie Tags: _Leave Blank_

    vii. URL: [Your Plex Autoscan URL](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-Plex-Autoscan#3-obtaining-the-plex-autoscan-url)

    viii. Method: ` POST`

    ix. Username: Leave Blank

    x. Password: Leave Blank

4. The settings will look like this:

![Radarr 4K Plex Autoscan Settings](https://camo.githubusercontent.com/75a3968a38873067a1f5920544c34c2c68e20cb2/68747470733a2f2f692e696d6775722e636f6d2f6a514a79764d412e706e67)

5. Click "Save" to add Plex Autoscan.

# 5. Movies Path
1. When you are ready to add your first movie to Radarr 4K, click the "Path" drop-down and select "Add a different path".

2. Click the blue "Browse" button, select the new 4K Library folder, eg; `4K movies`, scroll to the bottom, and select "OK".

3. Click the green "check" button to add the path.

4. All movies added now will have that path set.

# 6. Profiles

Tweak the Ultra HD Profile to suit your needs, and/or delete the other profiles entirely.

# 7. API Key
This is used during the setup of [Plex Requests](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-Plex-Requests) and [Organizr](https://github.com/Cloudbox/Cloudbox/wiki/Install%3A-Organizr).

* Go to "Settings" -> "General" -> "Security" -> "API Key".