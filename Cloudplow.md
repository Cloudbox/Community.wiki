## Space filling up in `/mnt/local/Media` but not uploading?

**Quick way:**
* `sudo systemctl restart cloudplow`

This option clears up lock-files located in `/opt/cloudplow/locks/`

**Manual way:**
* `cd /opt/cloudplow/locks`
* `rm -rf /opt/cloudplow/locks/*`
* Optional step (start a manual upload to free up space) `cloudplow upload`
