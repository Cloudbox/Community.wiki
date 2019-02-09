**THIS IS AN UNOFFICIAL GUIDE**

CLOUDBOX WILL HAVE A SOLUTION SOON ENOUGH. 

**WAIT FOR THIS** INSTEAD OF USING THIS GUIDE.
***

For any noobs, **DO NOT** attempt to use this guide.

**THIS IS NOT FOR THE FAINT OF HEART.**

**WAIT for desimaniac's official changes. YOU HAVE BEEN WARNED!!!**

***
## Stop all dockers...

`docker stop $(docker ps -a -q)`

If you have an **existing** rclone vfs setup from my _previous_ guide follow the next lines... if you do not, skip to below line.

`sudo systemctl stop rclone.service`

`sudo systemctl disable rclone.service`

`sudo rm -r /etc/systemd/system/rclone.service`

`sudo rm -r /mnt/rclone`

`sudo systemctl stop vfs-warmup.service`

`sudo systemctl disable vfs-warmup.service`

`sudo rm -r /etc/systemd/system/vfs-warmup.service`

***
`sudo systemctl stop plexdrive.service`

`sudo systemctl disable plexdrive.service`

`sudo systemctl stop unionfs.service`

`sudo systemctl disable unionfs.service`

`sudo rm -r /mnt/unionfs`

`sudo nano /etc/systemd/system/docker.service.d/override.conf`

You'll see something like this...
```
[Unit]
After=unionfs.service

[Service]
ExecStartPre=/bin/sleep 30
```

Change line to...

```
[Unit]
After=mnt-unionfs.mount

[Service]
ExecStartPre=/bin/sleep 30
```

`CTRL + X` to save.

`sudo systemctl daemon-reload`

`cd ~/community`

`nano settings.yml`

Add this section to bottom.
```
rclone:
    gdrive_remote: google
```
## Run rclone-mount role...

`sudo ansible-playbook community.yml --tags rclone-mount`

## Check that rclone.service is running...

`sudo systemctl status rclone.service`

## Run mergerfs role...

`sudo ansible-playbook community.yml --tags mergerfs`

`docker start $(docker ps -a -q)`

`sudo systemctl enable prime-rclone.service`

## Now reboot and pray with...
`sudo reboot`

## After reboot check rclone status...

`sudo systemctl status rclone.service`

## Check mnt-unionfs.mount status...

`sudo systemctl status mnt-unionfs.mount`

## Check all your dockers are up with

`docker ps -a`





