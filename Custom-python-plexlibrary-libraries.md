### DEVELOP BRANCH ONLY RIGHT NOW


1. `cd ~/cloudbox` 
2. `sudo ansible-playbook cloudbox.yml --tags python-plexlibrary`
3. `cd /opt/python-plexlibrary/`
4. `nano /opt/python-plexlibrary/config.yml` (fill out details)
5. `cp /opt/python-plexlibrary/recipes/examples/cloudbox/movies_1001_you_must_see_before_you_die.yml /opt/python-plexlibrary/recipes`
6. `nano /opt/python-plexlibrary/recipes/movies_1001_you_must_see_before_you_die.yml` (fill out details)
7. `python plexlibrary movies_1001_you_must_see_before_you_die`
8. Navigate to Plex Web.
9. Wait till you see the new library appear.
10. Quickly edit the library and turn off `Include in Dashboard` + `Enable video preview thumbnails` + `Collections = Disabled`.