## Create MyJDownloader role

**1.** Run the myjdownloader role as a normal community role.
   ```bash
   cd ~/community
   sudo ansible-playbook community.yml --tags myjdownloader
   ```
**2.** Go to your domain ( myjdownloader.yourdomain.com ), and login with your htpasswd if used, this should be pulled automatically from your preset passwords file.

**3.** Configure your myjdownloader account (Create at https://my.jdownloader.org/ if needed) and name your instance so you can connect via web or browser extensions. Use clipboard for two step copy and paste if needed. Note that some settings are only accessible via myjdownloader.yourdomain.com. Premium accounts such as mega.nz can be added via web interface.

**4.** Use manual import from sonarr / radarr and navigate to `/mnt/local/downloads/myjdownloader/output/` to import your files, note they must be already added for import to work.

**5.** See https://my.jdownloader.org/ for browser extensions and phone apps as desired.