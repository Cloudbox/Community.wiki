Installs the CloudBox Community repository for extended functionality.

# Install / Update

Run the following command:

```bash
cd ~/cloudbox
sudo ansible-playbook cloudbox.yml --tags community
```

This will clone the repo into `/opt/community` and symlink the folder to `~/community`.

# Other useful commands

## Switch-to / force-update master branch

```bash
cd ~/community; git fetch &> /dev/null; git checkout master &> /dev/null; git reset --hard @{u} &> /dev/null
git reset --hard @{u}
```

## Switch-to / force-update develop branch


```bash
cd ~/community; git fetch &> /dev/null; git checkout develop &> /dev/null; git reset --hard @{u} &> /dev/null
git reset --hard @{u}
```
