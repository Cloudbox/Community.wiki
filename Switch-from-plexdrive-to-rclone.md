## **Switch from Plexdrive to Rclone VFS**

**Credits: Enomoz for `rclone.service` options, Horjulf for all his rclone testing, thvmh for `vfs-warmup.service`**

This will store your `--cache-dir` in RAM. This will be lost on every reboot so `vfs-warmup.service` is used to "warm up" the cache after reboot, takes around 3 minutes to warm for me.

I take zero responsibility if you fuck up your library when switching from plexdrive to rclone. Run at your own risk.

1. `sudo mkdir /mnt/rclone`

2. `sudo chown seed:seed /mnt/rclone`

3. `sudo nano /etc/systemd/system/rclone.service`

```
[Unit]
Description=rclone
AssertPathIsDirectory=/mnt/rclone/
Requires=network-online.target
After=network-online.target

[Service]
Type=simple
User=seed
Group=seed
ExecStart=/usr/bin/rclone mount \
  --rc \
  --rc-addr=localhost:5531 \
  --log-level INFO \
  --allow-non-empty \
  --allow-other \
  --fuse-flag=sync_read \
  --fuse-flag=auto_cache \
  --dir-cache-time=168h \
  --buffer-size=64M \
  --transfers=16 \
  --checkers=8 \
  --timeout=10m \
  --poll-interval=1m \
  --fast-list \
  --attr-timeout=1s \
  --drive-skip-gdocs \
  --attr-timeout=1s \
  --drive-chunk-size=64M \
  --max-read-ahead=256M \
  --vfs-read-chunk-size=64M \
  --vfs-read-chunk-size-limit=2048M \
  --vfs-cache-max-age=120m \
  --vfs-cache-mode=writes \
  --cache-dir /dev/shm \
  --config=/home/seed/.config/rclone/rclone.conf \
  google: /mnt/rclone/
ExecStop=/bin/fusermount -uz /mnt/rclone
Restart=on-abort
RestartSec=5
StartLimitInterval=60s
StartLimitBurst=3


[Install]
WantedBy=default.target
```
3. `sudo systemctl enable rclone`

4. `sudo nano /etc/systemd/system/vfs-warmup.service`
```
[Unit]
Description=vfs-warmup
After=rclone.service
# This just simple does a complete walk of the file system to load the directory s$# into the dir-cache If your distro is using systemd 236 or later, replace ExecSta$# these lines: ExecStart=/usr/bin/find /gmedia
# StandardOutput=file:/home/felix/logs/gmedia-find.txt
#
[Service]
Type=oneshot
#ExecStart=/usr/bin/find /mnt/rclone StandardOutput=file:/home/seed/rclome-find.tx$#ExecStart=/bin/sh -c "/usr/bin/find /gmedia > /home/felix/logs/gmedia-find.txt 2>$# This service shall be considered active after start
#
# You can also change to the rc command as well
ExecStartPre=/bin/sleep 10
ExecStart=/usr/bin/rclone --config /home/seed/.config/rclone/rclone.conf rc --rc-addr=localhost:5531 vfs/refresh recursive=true -vvv --log-file=/home/seed/logs/vfs-warmup.log
RemainAfterExit=yes
User=seed
Group=seed

[Install]
# Components of this application should be started at boot time
WantedBy=default.target
```
5. `sudo systemctl enable vfs-warmup.service`
6. `sudo nano /etc/systemd/system/unionfs.service`
7. Change the following lines

FROM: `After=network-online.target plexdrive.service` 

**TO:** `After=network-online.target rclone.service`

FROM: `ExecStart=/usr/bin/unionfs-fuse -o cow,allow_other,nonempty /mnt/local=RW:/mnt/plexdrive=RO /mnt/unionfs`

**TO:** `ExecStart=/usr/bin/unionfs-fuse -o cow,allow_other,nonempty /mnt/local=RW:/mnt/rclone=RO /mnt/unionfs`

8. `sudo systemctl daemon-reload`
9. `sudo reboot`
10. Wait for system to reboot then check rclone is running with `sudo systemctl status rclone`
11. You should see something similar to the below text inidicating the vfs was warmed up.
```2019/01/08 19:48:08 DEBUG : rclone: Version "v1.45" finishing with parameters ["/usr/bin/rclone" "--config" "/home/seed/.config/rclone/rclone.conf" "rc" "--rc-addr=localhost:5531" "vfs/refresh" "recursive=true" "-vvv" "--log-file=/home/seed/logs/vfs-warmup.log"]```

**Once you are happy everything is working and you have tested it...**

12. `sudo systemctl stop plexdrive`
13. `sudo systemctl disable plexdrive`

