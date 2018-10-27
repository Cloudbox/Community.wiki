## Create multiple Sonarr v3 roles (experimental)

1. Edit `settings.yml` and change the sonarrx roles to what you want:

   ```
   sonarrx:
    roles: [1080webdl, 1080remux]
   ```
   
   **NOTE**: the names have to be compliant with both domain names and docker names, so no funny business. Do not use anything but a-z and 0-9, no spaces, no commas, no colons, no dash, no exclamation marks, **no nothing**!

   **ALSO NOTE**:
SonarrX will prefix subdomain and docker container names with `sonarr`. So the subdomain and names of docker containers will with above settings be `sonarr1080webdl` and `sonarr1080remux`.

2. Run the sonarrx role as a normal community role.
   ```bash
   cd ~/community
   sudo ansible-playbook community.yml --tags sonarrx
   ```
