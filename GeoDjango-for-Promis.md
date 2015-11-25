sudo apt-get install binutils libproj-dev gdal-bin python3-gdal libgeos++-dev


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
