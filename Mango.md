# Mango
Install mango using `cd ~/community && sudo ansible-playbook community.yml --tags mango`


## Important (Login)
Once deployed, check the container logs using `docker logs --follow mango` to retrieve the random User and Password to login.

**Don't forget to immediately change your password.**

### Config.yml
Can be edited at `/opt/mango/.config/config.yml`