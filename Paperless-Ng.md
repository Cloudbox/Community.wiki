# DRAFT PAPERLESS ROLE NOT YET ADDED
# Paperless-Ng

## User Creation
By default the paperless-ng tag will attempt to create the default user for you with your cloudbox defaults. If this has not worked, or you notice this in the console:
![](https://i.ibb.co/hM7rzqn/Screenshot-from-2021-03-31-20-24-18.png)

Run the command: `docker exec -it paperless-ng python manage.py createsuperuser` and follow the prompts.

## Ensure the consume directory is not deleted

Your cloudplow settings may delete empty directories. If this is the case, you will need to exclude the consume directory from cloduplow.

To do this:
1. `cd /opt/cloudplow`
2. `nano config.json`
3. Find rclone_excludes and add `"Documents/consume/**` (Ensure json is formatted correctly. Remember to add comma to line above if extending the list.
4. Ctrl X, Y to save
5. `sudo systemctl restart cloudplow`
