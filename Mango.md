# Mango
Install mango using `cd ~/community && sudo ansible-playbook community.yml --tags mango`


## Important (Login)
Once deployed, check the container log using `docker logs --follow mango` to retrieve the random User and Password to login.
**Don't forget to immediately change your password.**

### Config
You can edit your `config.yml` at `/opt/mango/.config/config.yml`