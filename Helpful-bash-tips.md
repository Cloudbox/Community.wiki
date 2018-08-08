## Cloudbox aliases for /bin/bash
You can add some handy cloudbox ansible playbook aliases to your bashrc.

Edit .bashrc with `nano ~/.bashrc` and add the following:

```
# cloudbox aliases
cloudbox() {
  cd ~/cloudbox/;
  sudo ansible-playbook cloudbox.yml --tags $1;
}
cloudbox-list() {
  cd ~/cloudbox/;
  sudo ansible-playbook cloudbox.yml --list-tags
}
```

Save and exit nano by pressing Ctrl+X, and then run `. ~/.bashrc` to make the aliases available.

Now you can run `cloudbox-list` to see a list of all available tags or you can run `cloudbox radarr` to install or update radarr.

_Note: the current directory will be the cloudbox folder after running one of these aliases._ (or you could add 'cd -' to the end of the script)