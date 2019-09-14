
Installs the CloudBox Community Repository for extended functionality.

## Install

Run the following command:

```bash
curl -s https://cloudbox.works/scripts/cmrepo.sh | bash >/dev/null 2>&1; cd ~/community
```

## Update

Pull the latest changes:

```bash
curl -s https://cloudbox.works/scripts/cmrepo.sh | bash >/dev/null 2>&1; cd ~/community
```

## Switch to develop branch (optional)

Run the following commands:
```bash
cd ~/community
git fetch
git reset --hard @{u}
git checkout develop
git reset --hard @{u}
```

## Setup Password File (if required)

If you have setup an Ansible vault password file for Cloudbox, you will need to add its location to the Community Repo folder's `ansible.cfg` file.

1. Open `~/community/ansible.cfg`

   ```bash
   nano ~/community/ansible.cfg
   ```

2. Add entry for `vault_password_file` pointing to the path of your Cloudbox vault password file.

   ```ini
   vault_password_file = $HOME/.ansible_vault
   ```

3. Should now look like this:

   ```ini
   [defaults]
   inventory = $HOME/cloudbox/inventories/local
   callback_whitelist = profile_tasks
   command_warnings = False
   retry_files_enabled = False
   hash_behaviour = merge
   roles_path = $HOME/cloudbox/roles
   vault_password_file = $HOME/.ansible_vault
   ```

1. Save and exit: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>


