## Space filling up in `/mnt/local/Media` but not uploading?

Easy way:
* `sudo systemctl restart cloudplow`

Manual way:
* `cd /opt/cloudplow/locks`
* `rm -rf /opt/cloudplow/locks/*`
* Optional step (start a manual upload to free up space) `cloudplow upload`
