# Изменение данных о трафике

В версии OSRM `4.9.0` добавлена экспериментальная поддержка динамического трафика (пробковый сервис). Это достигается путем обновления модуля`osrm-contract`  и предоставления дополнительного текстового файла с расширением csv, в котором определяется вес каждого ребра дороги. Вес ребра дороги описывается построчно в следующем формате:
`from_osm_id,to_osm_id,edge_speed_in_km_h`.

где: 

*`from_osm_id` и `to_osm_id` - начальная (А) и конечные (В) точки прямолинейного пути.
*`edge_speed_in_km_h` - скорость на прямолинейном пути. 

Пример содержимого текстового файла приведен ниже:
```
425656,425655,14
50267,27780,32
25296,25295,24
34491,34494,3
```
Обратите внимание, что важен порядок описания начальной и конечной точек пути. Если если скорость возрастает, то описывается в виде `A,B,new_speed_forward`. Если скорость падает то в виде `B,A,new_speed_backward`.

Чтобы обновить информацию о трафике выполните следующие команды: 
```
./osrm-extract data.osm.pbf -p profile.lua --generate-edge-lookup
./osrm-contract data.osrm --segment-speed-file updates.csv
# первоначальная загрузка updates.csv
./osrm-contract data.osrm --segment-speed-file updates.csv
# периодическое обновление updates.csv (каждые 2-5 минут)
```
Since this is too slow for big datasets to get meaningful updates cycles, you
can do a partial contraction using the `--core` parameter.A core factor drastically increases query times. As a result, the alternative-route search is _slowed down_ immensely.  Note that the `viaroute` service calculates alternative routes *by default*, so you should take care to disable them in each request by appending `&alternative=false` to the query.  If you do not, response times will be very slow.
.

```
./osrm-extract data.osm.pbf -p profile.lua --generate-edge-lookup
# about x8 speedup wrt to --core 1.0
./osrm-contract data.osrm --segment-speed-file updates.csv --core 0.8
# modify updates.csv
./osrm-contract data.osrm --segment-speed-file updates.csv --core 0.8
# Repeat in loop for desired update time
```

For even more speedups use the `--level-cache` option:

```
./osrm-extract data.osm.pbf -p profile.lua --generate-edge-lookup
# For the first run a core of 1.0 is required
./osrm-contract data.osrm --segment-speed-file updates.csv --core 1.0
# modify updates.csv
./osrm-contract data.osrm --segment-speed-file updates.csv --core 0.8 --level-cache true
# Repeat in loop for desired update time
```
A level cache should always be generated with a full hierarchy (core=1.0). After this initial generation, any core factor can be specified.