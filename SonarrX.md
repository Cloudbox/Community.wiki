## Create x Sonarr v3 roles (experimental)

1. Edit `settings.yml` and change the sonarrx roles to what you want:
```
sonarrx:
    roles: [1080webdl, 1080remux]
```
NOTE: the names have to be compliant with both domain names and docker names, so no funny business. \
Do not use anything but a-z and 0-9, no spaces, no commas, no colons, no exclamation marks, **no nothing**!

2. Run the sonarrx role as a normal community role.
