[back](https://github.com/kwantu/platformconfiguration/wiki)
# Kwantu Servers

## Configuration server
This holds the ansible scripts to set up and configure the other servers
| IP| Hostname |Apps|
|:----------| -------------------------------- |----------- |
|154.0.171.175| (kwantucontrol.dedicated.co.za),kwantucontrol.kwantu.net | Ansible |

## Dev Server
This server will move from the current two servers to a single server that holds all dev apps and data. It will contain builds that are still under production and not to be used. Note that this server will contain the dedicated ip address that accesses the EPWP network. (This is a dedicated hosted server, for the purpose of testing physical rather than vm based servers)
| IP| Hostname |Apps|
|:----------| -------------------------------- |----------- |
|41.76.211.217 |(kwantu01.dedicated.co.za)<br/> kwantu01.kwantu.net<br/> kwantu.support |Nginx<br/> Node<br/> Existdb<br/> Redis<br/> Mysql<br/> Couchdb (standalone)<br/> couchdb-lucene (later to be replaced with Jenkins)<br/> Elasticsearch<br/> Kibana |

## Staging Server
This is a new staging server that will be refreshed at any time with data from production for testing and reviewing functionality. It will contain early release code for production, but that is not stable. It will be used for client UAT and can be used for training if a separate training server is needed.
| IP| Hostname |Apps|
|:----------| -------------------------------- |------- |
|154.0.175.164 | (kwantu04.dedicated.co.za) <br/> kwantu04.kwantu.net | Nginx<br/> Node<br/> Existdb<br/> Redis<br/> Mysql<br/> Couchdb (standalone)<br/> couchdb-lucene (later to be replaced with Jenkins)<br/> Elasticsearch<br/> Kibana<br/> Moodle|

## Production Server (Cluster)
This is the main new clustered production server. 
| IP|Function| Hostname |Apps|
|:----------| ---------| -------------------------------- |------- |
|197.242.147.53| Appserver| (kwantu02.dedicated.co.za) <br/> kwantu02.kwantu.net <br/> fsdestea.kwantu.me <br/> kwantu.me | Node<br/> Existdb (authentication and services only)<br/> Redis<br/> Mysql<br/> Couchdb (Standalone) -backup data server|
|154.0.170.247| DBserver01| (kwantu03.dedicated.co.za)<br/> kwantu03.kwantu.net| Couchdb (cluster)<br/> couchdb-lucene (later to be replaced with Jenkins)|
|154.0.170.230| DBserver02| (kwantuinformationtechnology27. dedicated.co.za) <br/> kwantu00.kwantu.net| Couchdb (cluster)<br/> Nginx - accessed to read the database and run searches | 
|154.0.174.153| DBserver03| (kwantu05.dedicated.co.za) <br/> kwantu05.kwantu.net| Couchdb (cluster) - For writing to by the node services, and writing by the replicating clients|
|154.0.175.164| Reports | (kwantu06.dedicated.co.za) <br/> kwantu06.kwantu.net| Exist-db (reporting) <br/> Elasticsearch <br/> Kibana |

