[back](https://github.com/kwantu/platformconfiguration/wiki)
# Kwantu Servers

## Configuration server
This holds the ansible scripts to set up and configure the other servers
| Attribute | Details|Apps|
|:----------| -------------------------------- |----------- |
|Afrihost | kwantucontrol.dedicated.co.za | |
|Kwantu| kwantucontrol.kwantu.net | |
|IP| 154.0.171.175 | Ansible |

## Dev Server
This server will move from the current two servers to a single server that holds all dev apps and data. It will contain builds that are still under production and not to be used.

| Attribute | Details|Apps|
|:----------| -------------------------------- |----------- |
|Afrihost | kwantu06.dedicated.co.za | |
|Kwantu| kwantu06.kwantu.net,kwantu.support | |
|IP| 154.0.175.164 |
Nginx, Node, Existdb, Redis, Mysql, Couchdb (standalone), couchdb-lucene (later to be replaced with Jenkins), Elasticsearch, kibana |

## Staging Server
This is a new staging server that will be refreshed at any time with data from production for testing and reviewing functionality. It will contain early release code for production, but that is not stable. It will be used for client UAT and can be used for training if a separate training server is needed.
| Attribute | Details|Apps|
|:----------| -------------------------------- |------- |
|Afrihost | kwantu04.dedicated.co.za | |
|Kwantu| kwantu04.kwantu.net,kwantu.support | |
|IP| 154.0.175.164 |Nginx, Node, Existdb, Redis, Mysql, Couchdb (standalone), couchdb-lucene (later to be replaced with Jenkins), Elasticsearch, kibana |

## Production Server