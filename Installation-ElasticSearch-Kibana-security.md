[back](https://github.com/kwantu/platformconfiguration/wiki/Installation)
# Installation ElasticSearch Kibana: Security Confuguration

https://www.elastic.co/guide/en/elasticsearch/reference/7.4/secure-settings.html
https://www.elastic.co/guide/en/elasticsearch/reference/current/get-started-enable-security.html
https://blog.pythian.com/how-to-secure-your-elastic-stack-plus-kibana-logstash-and-beats/
https://www.vultr.com/docs/how-to-install-and-configure-elastic-stack-elasticsearch-logstash-and-kibana-on-ubuntu-17-04

## Installing X-Pack
This is not needed, the basic distribution has it by default.

X-Pack is packaged as Elasticsearch and Kibana plugins. You’ve to use the bundled plugin tool to install it:
```bash
# install x-pack for elasticsearch  (reply 'y' to permissions question)
cd /usr/share/elasticsearch
sudo bin/elasticsearch-plugin install x-pack

# install x-pack for kibana
cd /usr/share/kibana
sudo bin/kibana-plugin install x-pack
```
## Using this process
https://www.elastic.co/guide/en/elasticsearch/reference/current/get-started-enable-security.html
1. Enable xpack security that is disabled in basic distribution
```bash
 vim /etc/elasticsearch/elasticsearch.yml
##
# ---------------------------------- Network -----------------------------------
# Set the bind address to a specific IP (IPv4 or IPv6):
network.host: 197.242.158.124
#
# Set a custom port for HTTP:
http.port: 9200
# ...
#-- Security setup
xpack.security.enabled: true
discovery.type: single-node
```
2. Restart elastic and tail the log to make sure it starts correctly
```bash
tail -f  /var/log/elasticsearch/elasticsearch.log
---
[2020-05-02T16:49:34,144][INFO ][o.e.n.Node               ] [kwantu9data.kwantu.net] started
[2020-05-02T16:49:34,500][INFO ][o.e.c.s.ClusterSettings  ] [kwantu9data.kwantu.net] updating [xpack.monitoring.collection.enabled] from [false] to [true]
[2020-05-02T16:49:35,222][INFO ][o.e.l.LicenseService     ] [kwantu9data.kwantu.net] license [0e1e207e-6f59-4c4f-ab6b-c28cadf96a2a] mode [basic] - valid
[2020-05-02T16:49:35,223][INFO ][o.e.x.s.s.SecurityStatusChangeListener] [kwantu9data.kwantu.net] Active license is now [BASIC]; Security is enabled
[2020-05-02T16:49:35,233][INFO ][o.e.g.GatewayService     ] [kwantu9data.kwantu.net] recovered [91] indices into cluster_state
```
3. Set the built-in users' passwords

```bash
cd /var/log/elasticsearch
./bin/elasticsearch-setup-passwords interactive
```