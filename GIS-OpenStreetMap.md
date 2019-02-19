[back to main page](https://github.com/kwantu/platformconfiguration/wiki)

## Docker configuration on Couchp02

In the `/opt/openmaptiles` folder, the installation for the open map tiles builder has been installed. It requires a docker installation to run.

1. First make sure that there is no docker instances running:

```bash
ps -ef | grep docker
docker container stop 24b5c9f32a8c11809c1d9736f2ea6c93a2b2b2ec7f186d5877004ebfb877c132
where 24b5c9f32a8c11809c1d9736f2ea6c93a2b2b2ec7f186d5877004ebfb877c132 is the docker instance
```
2. Then go to the openmaptiles installation to configure the map that you want to prepare. To do this clone the OpenMapTiles repo. See the QUICKSTART.md file for detailed instructions


```bash
git clone https://github.com/openmaptiles/openmaptiles.git
cd ./openmaptiles

cat QUICKSTART.md

## make sure that the docker service is running
service docker start
```
3. Update the defaults: update the bounding box area and centrepoint as well as the zoom levels in 

```bash
vim openmaptiles.yaml

...
  center: [ 13.37119,52.50915, 4]
  bounds: [13.32407,52.47961,13.41882,52.54072]
  maxzoom: 19
  minzoom: 0
...

```

4. Set the environment values as well in .env

```bash
vim .env

...
POSTGRES_DB=openmaptiles
POSTGRES_USER=openmaptiles
POSTGRES_PASSWORD=openmaptiles
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
QUICKSTART_MIN_ZOOM=0
QUICKSTART_MAX_ZOOM=14
DIFF_MODE=false

BBOX=13.32407,52.47961,13.41882,52.54072
MIN_ZOOM=0
MAX_ZOOM=14
```
5. Download the source osm.pbf files from the geofrabric site. Note that the areas are defined in the 

https://golb.hplar.ch/2018/07/self-hosted-tile-server.html is a link with some notes how to go
https://openmaptiles.com/server/
https://openmaptiles.org/docs/
https://openmaptiles.org/docs/generate/generate-openmaptiles/

```bash
cd /opt/openmaptiles/
cd data


  843  make start-tileserver
  844  docker container stop
  845  docker container stop41cc3f2729f9063b35814fa4f951f150d81a605c6c1d83579ad2cd4fe2231713
  846  docker container stop 41cc3f2729f9063b35814fa4f951f150d81a605c6c1d83579ad2cd4fe2231713
  847  make start-tileserver
  848  ll
  849  mkdir kwantu-maps
  850  cd data
  851  ll
  852  mv cape-town-cdb-tiles.mbtiles ../kwantu-maps/.
  853  ll
  854  cd ..
  855  make start-tileserver
  856  ps -ef | grep docker
  857  docker container stop 24b5c9f32a8c11809c1d9736f2ea6c93a2b2b2ec7f186d5877004ebfb877c132
  858  ps -ef | grep docker
  859  make start-tileserver south-africa
  860  ll
  861  vim openmaptiles.yaml
  862  history
  863  ./quickstart.sh 
  864  ./quickstart.sh cpt
  865  ./quickstart.sh cape-town
  866  ./quickstart.sh south-africa
  867  ll
  868  vim docker-compose.yml
  869  cd data
  870  ll
```

6. Export the tiles to the file system
https://github.com/mapbox/mbutil

# Utilities to calculate the tile numbers, or the bounding box
http://tools.geofabrik.de/calc/#type=geofabrik_standard&bbox=13.32,52.47,13.42,52.55

# Dealing with the issue of zoom levels
## Methodology for the planet osm2vectortiles/osm2vectortiles
https://github.com/osm2vectortiles/osm2vectortiles/blob/master/USAGE.md

### Prepare
 1. Clone repository. If you want to build the containers yourself execute make fast or make. Otherwise you will use the public prebuilt Docker images by default.

```bash
git clone https://github.com/osm2vectortiles/osm2vectortiles.git && cd osm2vectortiles.
```
 2. Start and initialize database 

```bash
docker-compose up -d postgis
```
 3. Import external data sources 
```bash
docker-compose run import-external
```

### Import OSM

 1. Download planet file or extract from Planet OSM or Geofabrik and store it in import folder.

```bash
wget http://planet.osm.org/pbf/planet-latest.osm.pbf
```
 2. Import OSM into PostGIS. Since the import happens in diff mode this can take up to 14hrs for the full planet.
```bash
docker-compose run import-osm
```
 3. Provision SQL needed to render the different layers.
```bash
docker-compose run import-sql
```
### Create Extract using Local Worker

You are now able to use a single local worker to render a extract. This can be used to create a extract for a specific reason or generating low level vector tiles.<br>

 1. First choose a specific bounding box or export global bounding box from http://tools.geofabrik.de/calc/.
 2. Run the local export which will store the resulting MBTiles in export/tiles.mbtiles

```bash
# Create low level extract from z0 to z8 for entire planet
docker-compose run \
  -e BBOX="-180, -85, 180, 85" \
  -e MIN_ZOOM="0" \
  -e MAX_ZOOM="8" \
  export
# Create extract for Albania from z10 to z14
docker-compose run \
  -e BBOX="19.6875,40.97989806962015,20.390625,41.50857729743933" \
  -e MIN_ZOOM="10" \
  -e MAX_ZOOM="14" \
  export
```
### Distributed Planet Export

You need to distribute the jobs to multiple workers for rendering the entire planet. To work with the message queues and jobs we recommend using pipecat. Start up message queue server. The message queue server will track the jobs and results.

docker-compose up -d rabbitmq

Divide the planet into jobs from z8 down to z14 and publish the jobs to RabbitMQ. To render the entire planet choose the top level tile 0/0/0 and choose job zoom level 8.

docker-compose run \
  -e TILE_X=0 -e TILE_Y=0 -e TILE_Z=0 \
  -e JOB_ZOOM=8 \
  generate-jobs

Scale up the workers to render the jobs. Make sure the BUCKET_NAME, AWS_ACCESS_KEY, AWS_SECRET_ACCESS_KEY and AWS_S3_HOST are configured correctly in order for the worker to upload the results to S3.

docker-compose scale export-worker=4

Watch progress at RabbitMQ management interface. Check the exposed external Docker port of the RabbitMQ management interface at port 15672.


## Other references relating to overzoom and zoom levels
[Adjust the zoom extent of your tileset](https://docs.mapbox.com/help/troubleshooting/adjust-tileset-zoom-extent/)
[How does overzooming work?](https://github.com/mapbox/vector-tiles/issues/21#issuecomment-240169793)
[](https://github.com/mapbox/mapbox-unity-sdk/issues/490)
