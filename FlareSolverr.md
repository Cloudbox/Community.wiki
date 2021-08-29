Proxy server that provides cookies to bypass CloudFlare protection on some indexers.

https://github.com/FlareSolverr/FlareSolverr

## Setup
Run the role as a normal community role.
```
cd ~/community
sudo ansible-playbook community.yml --tags flaresolverr
```
## Jackett 
* Locate the _FlareSolverr API URL_ field and input `http://flaresolverr:8191`.
* Input `http://flaresolverr:8191` and apply the settings.
## Prowlarr 
* Add an Indexer Proxy and select FlareSolverr.
* _Host_ should be `http://flaresolverr:8191`.
