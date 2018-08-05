## Space filling up in `/mnt/local/Media` but not uploading?

**Quick solution:**
* `sudo systemctl restart cloudplow`

This option clears up lock-files located in `/opt/cloudplow/locks/`

**Manual solution:**
* `sudo systemctl stop cloudplow`
* `cd /opt/cloudplow/locks`
* `rm -rf /opt/cloudplow/locks/*`
* `sudo systemctl start cloudplow`
* Optional step (start a manual upload to free up space) `cloudplow upload`
