# Introduction
This is a quick guide to installing and configuring a Tautulli custom script. It will teach you how to download and configure a Tautulli (plexpy) custom script that drops Plex video streams transcoding a 4K source.

## Tautulli preparation
Access your cloudbox server as your non-root user.

Create a folder named scripts inside the Tautulli configuration folder:
```
mkdir /opt/plexpy/scripts
cd /opt/plexpy/scripts
```

This is where all your custom scripts should go. The cloudbox backup system will take a full backup of this folder, thus restoring your custom scripts when restoring the cloudbox backup.

_Note: the Tautulli configuration folder is currently called `plexpy` but that is likely to change to `tautulli` sooner or later_

## Download custom script
We'll be using the [killstream script](https://github.com/blacktwin/JBOPS/tree/master/killstream) from the [JBOPS](https://github.com/blacktwin/JBOPS) script collection.

Download the script using curl :
```
cd /opt/plexpy/scripts
curl -O https://raw.githubusercontent.com/blacktwin/JBOPS/master/killstream/kill_stream.py
```

.. and verify that the file was downloaded successfully with:
```
ls -la kill_stream.py
```

The file should be around 9700 bytes in size.

## Configure Tautulli notification agent
Enter Tautulli settings and find the **Notification Agents** link on the left side menu.\
Click **Add a new notification agent** and scroll down to **Script** in the selection dialog.

#### Configuration panel
Enter `/config/scripts/` in the script folder and exit the text input field.

Select the script named `./kill_stream.py` in the Script File drop-down.\
_Check your previous steps or bug someone on discord if the script is not listed._

Enter `Terminate 4k transcodes` or something of your own choice in the description field.

#### Triggers panel

Put a checkmark in `Playback Start` and `Playback Resume`

#### Conditions panel

Condition {1}: `Video Decision` - `is` - `transcode`

Condition {2}: `Library Name` - `contains` - `4K`

Note: adjust the library name if your 4K libraries does not contain the name **4K**.

#### Arguments panel

Under Playback Start enter the following:
```
--jbop stream --username {username} --sessionId {session_id} --killMessage 'Transcoding is not allowed from the 4K libraries.'
```
Under Playback Resume enter the following:
```
--jbop stream --username {username} --sessionId {session_id} --killMessage 'Transcoding is not allowed from the 4K libraries.'
```

### Finishing up
Click the **Save** button to save the new notification agent.

You can test the agent by attempting to play a 4K movie through the Plex web app. It will start the movie up and start transcoding for about 5-10 seconds, after which you should get the stream kill message.

There is a list of when a notification agent is triggered in the **Notification logs** section of Tautulli logs.

### Tautulli custom script sources
* https://github.com/blacktwin/JBOPS
* more ..?