Installs the CloudBox Community repository for extended functionality.

## Install / Update Community Repo

Run the following commands:

```bash
cd ~/cloudbox; git fetch &> /dev/null; git reset --hard @{u} &> /dev/null
```

```bash
cd ~/cloudbox; sudo ansible-playbook cloudbox.yml --tags community
```

This will clone the repo into `/opt/community`, symlink the folder to `~/community`, and add the necessary `vault_password_file` line to `/opt/community/ansible.cfg`.  

## Other useful commands

### Switch-to / force-update master branch

```bash
cd ~/community; git fetch &> /dev/null; git checkout master &> /dev/null; git reset --hard @{u} &> /dev/null
```

### Switch-to / force-update develop branch


```bash
cd ~/community; git fetch &> /dev/null; git checkout develop &> /dev/null; git reset --hard @{u} &> /dev/null
```
