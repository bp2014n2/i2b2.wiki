To use the CitusDB cstore PostgreSQL extension, follow this guide. For further information on cstore_fdw look at their [GitHub repository](https://github.com/citusdata/cstore_fdw).

### Prerequisites
Make sure you have postgres installed (this guide uses 9.3)
### Setup

Install dependencies and clone the GitHub repository of cstore
~~~bash
sudo apt-get -y install libpq-dev
sudo apt-get -y install postgresql-server-dev-9.3
sudo apt-get -y install git
sudo apt-get -y install protobuf-c-compiler
sudo apt-get -y install libprotobuf-c0-dev

git clone https://github.com/citusdata/cstore_fdw.git
~~~

Build and install cstore_fdw
~~~bash
cd cstore_fdw
make
sudo make install
~~~

Add cstore library to PostgreSQL and restart
~~~bash
sudo su
sed "s/#shared_preload_libraries = ''/shared_preload_libraries = 'cstore_fdw'/g" /etc/postgresql/9.3/main/postgresql.conf -i
/etc/init.d/postgresql restart
exit
~~~

Create extension and server
~~~bash
sudo -u postgres psql -d i2b2 -c "CREATE EXTENSION cstore_fdw;"
sudo -u postgres psql -d i2b2 -c "CREATE SERVER cstore_server FOREIGN DATA WRAPPER cstore_fdw;"
~~~

Now we move the observation_fact table to cstore  
Log in to the i2b2 database
~~~bash
sudo -u postgres psql -d i2b2
~~~

Drop the observation_fact table
~~~bash
DROP TABLE i2b2demodata.observation_fact;
~~~

Create a foreign table
~~~sql
CREATE FOREIGN TABLE i2b2demodata.observation_fact
(
    encounter_num integer NOT NULL,
    patient_num integer NOT NULL,
    concept_cd character varying(50) NOT NULL,
    provider_id character varying(50) NOT NULL,
    start_date timestamp without time zone NOT NULL,
    modifier_cd character varying(100) NOT NULL DEFAULT '@'::character varying,
    instance_num integer NOT NULL DEFAULT 1,
    valtype_cd character varying(50),
    tval_char character varying(255),
    nval_num numeric(18,5),
    valueflag_cd character varying(50),
    quantity_num numeric(18,5),
    units_cd character varying(50),
    end_date timestamp without time zone,
    location_cd character varying(50),
    observation_blob text,
    confidence_num numeric(18,5),
    update_date timestamp without time zone,
    download_date timestamp without time zone,
    import_date timestamp without time zone,
    sourcesystem_cd character varying(50),
    upload_id integer
)
SERVER cstore_server
OPTIONS(compression 'pglz', block_row_count '40000', stripe_row_count  '600000');
ALTER FOREIGN TABLE i2b2demodata.observation_fact OWNER TO i2b2demodata;
~~~

(text_search_index is not included in the CSV dataset anymore. If needed in the future, add it with `text_search_index serial NOT NULL`)

Load data
~~~sql
COPY i2b2demodata.observation_fact FROM '/path/to/dataset/datamart/observation_fact.csv' DELIMITER '|' CSV;
~~~

We suggest to load `patient_dimension` as cstore table, too