

1. Run the role as a normal community role.
   ```bash
   cd ~/community
   sudo ansible-playbook community.yml --tags varken
   ```
2. Edit the settings file, `cp /opt/varken/varken.example.ini /opt/varken/varken.ini` `nano /opt/varken/varken.ini` and 
   restart varken `docker restart varken`
3. Visit grafana https://grafana.domain.com -- add data source InfluxDB:

   HTTP: URL = http://yourpublicip:8086

   InfluxDB Details: Database = varken  and User/Pass = Normal cloudbox settings