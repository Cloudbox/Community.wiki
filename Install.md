Installs the CloudBox Community repository for extended functionality.

# Install / Update

Run the following command:

```bash
cd ~/cloudbox
sudo ansible-playbook cloudbox.yml --tags community
```

This will clone the repo in `/opt/community` and symlink the folder to `~/community`.

# Other useful commands

## Force update/fetch master branch (optional)

```bash
cd ~/community; git fetch &> /dev/null; git checkout master &> /dev/null; git reset --hard @{u} &> /dev/null
git reset --hard @{u}
```

## Switch to develop branch (optional)


```bash
cd ~/community; git fetch &> /dev/null; git checkout develop &> /dev/null; git reset --hard @{u} &> /dev/null
git reset --hard @{u}
```
