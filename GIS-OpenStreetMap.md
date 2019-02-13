[back}

## Docker configuration

```bash
  835  cd /opt
  836  ll
  837  cd openmaptiles/
  838  ll
  839  cd data
  840  ll
  841  cd ..
  842  history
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