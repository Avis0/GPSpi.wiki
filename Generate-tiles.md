> createdb -E UTF8 -O postgres gis
> psql -d gis
gis=# CREATE EXTENSION postgis;
gis=# CREATE EXTENSION postgis_topology;
gis=# \q
> osm2pgsql -d gis <country>.pbf

Edit generate_tiles

> ./generate_tiles.py
