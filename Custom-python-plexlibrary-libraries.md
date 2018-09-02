### Create custom libraries like...
```
Movies - 1001 Movies You Must See Before You Die
Movies - Anime
Movies - IMDB Top 250
Movies - Kids
Movies - Recommended
Movies - Trending
TV - Trending
```

1. `cd ~/cloudbox` 
2. `sudo ansible-playbook cloudbox.yml --tags python-plexlibrary`
3. `cd /opt/python-plexlibrary/`
4. `nano /opt/python-plexlibrary/config.yml` (fill out details)
5. `cp /opt/python-plexlibrary/recipes/examples/cloudbox/movies_1001_you_must_see_before_you_die.yml /opt/python-plexlibrary/recipes`
6. `nano /opt/python-plexlibrary/recipes/movies_1001_you_must_see_before_you_die.yml` (fill out details)
7. `python plexlibrary movies_1001_you_must_see_before_you_die`
8. Navigate to Plex Web.
9. Wait till you see the new library appear.
10. Quickly edit the library and turn off `Include in Dashboard` + `Enable video preview thumbnails` + set `Collections = Disabled`.
***
**Tip #1:** 

The role by default allows you to run `plexlibrary` from `/` which will run through each recipe you have in `/opt/python-plexlibrary/recipes/`
***
**Tip #2:** 

Set `"--skip-links": null` in your `/opt/cloudplow/config.json` to ignore the symlink warnings and stop cloudplow triggering unnecessarily.
```
"rclone_extras": {
    "--checkers": 16,
    "--drive-chunk-size": "64M",
    "--stats": "60s",
    "--transfers": 8,
    "--verbose": 1,
    "--skip-links": null
  },
```