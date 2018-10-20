## Bitwarden

This community role installs a [Bitwarden](https://bitwarden.com/) server utilizing the [mprasil/bitwarden](https://hub.docker.com/r/mprasil/bitwarden/) docker image.

Your email address in ~/cloudbox/accounts.yml will be configured as server administrator, but you will still have to create the account using the email address. Being a server administrator allows you to delete users from the server through managing the `bitwarden_rs` organization in Bitwarden.