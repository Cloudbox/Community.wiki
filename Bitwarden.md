## Bitwarden

This community role installs a [Bitwarden](https://bitwarden.com/) server utilizing the [mprasil/bitwarden](https://hub.docker.com/r/mprasil/bitwarden/) docker image.

Run the role as a normal community role.

1. `cd ~/community`

2. `sudo ansible-playbook community.yml --tags bitwarden`

Visit the bitwarden site at https://bitwarden.yourdomain.tld

Your email address in ~/cloudbox/accounts.yml will be configured as server administrator, but **you will still have to create an account** with the email address yourself.

Being the server administrator allows you to manage users from the server through managing the `bitwarden_rs` organization in Bitwarden.