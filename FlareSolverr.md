Proxy server that provides you with a cookie to bypass CloudFlare protection on some indexers.

https://github.com/FlareSolverr/FlareSolverr

## Setup

* Run the role as a normal community role.
```
cd ~/community
sudo ansible-playbook community.yml --tags flaresolverr
```
* Jackett: Locate the _FlareSolverr API URL_ field, input `http://flaresolverr:8191` and apply the settings.
* Prowlarr: Add FlareSolverr as an Indexer Proxy, input `http://flaresolverr:8191` in the _Host_ field.