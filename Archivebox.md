### Initial setup, thanks to `erisheaded` on Discord:

1. Run tag: 
   ```
   cd ~/community && sudo ansible-playbook community.yml --tags archivebox
   ```
1. Connect to container:
   ```
   docker exec -it archivebox /bin/bash
   ```
   - NOTE: (This drops you in the /data folder. DO NOT switch to /data/archive directory)
1. Switch to `archivebox` user for config:
   ```
   su archivebox
   ```
1. Initialize with setup to create a web admin:
   ```
   archivebox init —setup
   ```
1. Enter username, email, and password
1. Load URL and test login