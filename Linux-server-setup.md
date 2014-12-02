##Setup database server
###Required programs

    sudo apt-get install postgresql
    sudo apt-get install ant
    sudo apt-get install unzip

###Configuring PostgreSQL
Setting password
Open a psql shell

    sudo -u postgres psql

Set password of your choice

    \password

Exit by typing

    \q

###Allow external access
Log in as root user

    sudo su

Execute the following commands

    echo "host    all             all             54.93.194.56/32         md5" >> /etc/postgresql/9.3/main/pg_hba.conf

    echo "host    all             all             141.89.224.0/21         md5" >> /etc/postgresql/9.3/main/pg_hba.conf

    sed "s/#listen_addresses = '\*'/listen_addresses = '*'/g" /etc/postgresql/9.3/main/postgresql.conf -i
    /etc/init.d/postgresql restart
    exit

###Load data
Create the i2b2 databse with this command

    sudo -u postgres psql -c "CREATE DATABASE i2b2;"

Now we set up our schemas and user accounts

    wget http://54.93.194.56/setup_postgres.sql
    sudo -u postgres psql -d i2b2 -f setup_postgres.sql

Now we load the i2b2 sample data

    wget http://54.93.194.56/i2b2createdb-1702.zip
    unzip i2b2createdb-1702.zip
    cd edu.harvard.i2b2.data/Release_1-7/NewInstall/Crcdata

    ant -f data_build.xml create_crcdata_tables_release_1-7
    ant -f data_build.xml create_procedures_release_1-7
    ant -f data_build.xml db_demodata_load_data
    cd ../Hivedata
    ant -f data_build.xml create_hivedata_tables_release_1-7
    ant -f data_build.xml db_hivedata_load_data
    cd ../Imdata
    ant -f data_build.xml create_imdata_tables_release_1-7
    ant -f data_build.xml db_imdata_load_data
    cd ../Metadata
    ant -f data_build.xml create_metadata_tables_release_1-7
    ant -f data_build.xml db_metadata_load_data
    cd ../Pmdata
    ant -f data_build.xml create_pmdata_tables_release_1-7
    ant -f data_build.xml create_triggers_release_1-7
    ant -f data_build.xml db_pmdata_load_data
    cd ../Workdata
    ant -f data_build.xml create_workdata_tables_release_1-7
    ant -f data_build.xml db_workdata_load_data

##Setup app server
###i2b2 installation
Just copy and paste the following line into a terminal of an ubuntu system. 
It will install Git, add the necessary keys, clone the repository and run the setup.sh from the repository which contains further setup.

See info

###Jenkins setup
Install jenkins with the following commands

    wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
    sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list'
    sudo apt-get update
    sudo apt-get -y install jenkins

Deploy jenkins to your JBoss application server

    sudo cp /usr/share/jenkins/jenkins.war $JBOSS_HOME/standalone/deployments

JBoss may need to be restarted
###Running JBoss
You can run JBoss with this command

    sudo sh $JBOSS_HOME/bin/standalone.sh -b 0.0.0.0