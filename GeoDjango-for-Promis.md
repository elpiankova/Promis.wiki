sudo apt-get install binutils libproj-dev gdal-bin python3-gdal

## GEOS

wget http://download.osgeo.org/geos/geos-3.3.8.tar.bz2

tar xjf geos-3.3.8.tar.bz2

$ cd geos-3.3.8

$ ./configure

$ make

$ sudo make install

$ cd ..

## PROJ.4

wget http://download.osgeo.org/proj/proj-4.8.0.tar.gz

$ wget http://download.osgeo.org/proj/proj-datumgrid-1.5.tar.gz

$ tar xzf proj-4.8.0.tar.gz

$ cd proj-4.8.0/nad

$ tar xzf ../../proj-datumgrid-1.5.tar.gz

$ cd ..

$ ./configure

$ make

$ sudo make install

$ cd ..

## GDAL

$ wget http://download.osgeo.org/gdal/gdal-1.9.2.tar.gz

$ tar xzf gdal-1.9.2.tar.gz

$ cd gdal-1.9.2

$ ./configure

$ make # Go get some coffee, this takes a while.

$ sudo make install

$ cd ..

Source: [Installing Geospatial libraries](https://docs.djangoproject.com/en/1.8/ref/contrib/gis/install/geolibs/)


sudo apt-get install postgresql-9.3

sudo apt-get install postgresql-9.3-postgis-2.1

sudo apt-get install postgresql-server-dev-9.3 python3-psycopg2


Create promis_admin user

$ sudo adduser promis_admin

$ sudo su - postgres

$ createuser --createdb geo

$ exit

sudo -u promis_admin -i createdb promisdb


sudo -u postgres psql

postgres=# ALTER ROLE promis_admin WITH SUPERUSER;

