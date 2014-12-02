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

    sudo apt-get -y install git; cd ~; mkdir ~/.ssh/; chmod -R 700 ~/.ssh; echo -e "-----BEGIN RSA PRIVATE KEY-----\nMIIEpQIBAAKCAQEA8Er8S5oVYQM08oXv2U9GgSWtnS0xVzti5vRvv30Flz/S1x9u\nXWfLuj6+qoy49aG+go7+rnUo7jo1k3DTJYIbuaG5Tgd5vduCcSVzaTc2skue/aHj\nid3M/VLGFXIvW88XjF2UmWp4SqtrrGtWshO2+4pEvY623htbAko5+6Okn9sNjsG8\nA1T9Dn9qzta/UFF3eDaOZKJ38PfSpXlxu/2F75V0oODI49mJnU6U1mPI3HQx1jVa\na8YAF1HKFXuaJ8TOafwz3EaeCPcSVRlCf4aE73aDYBCkLAq8jnOAomNWYTXg7vkZ\nc6i9kIvleqF4qI+YQdYxHdzsB8BeYelIrvG+mQIDAQABAoIBAEnp1uducwsPUHcV\nSezfXMGXFGtXnmjFxKtkHweY7mJS6IjxiyJCLkGQ0Vdmx/IOmapRT/fb5AY7c4Vx\n3BEaj2qvW2+sDv+eiOZC7dg8ep+ncTV1WadryYVWs8WfBQBJmGW911rFjFDzn8A+\nmEFYnR2Mr45bWtbBNWJj8Kf980KUJ1zzJ25ZEfO8VRU72INfxaOgDfotfjC1S5j4\nnp3GFyhRgesNyo4D0+U4Dv8MXRNmmt0zc1+W+tcfftU7C/4AKM0XsGk10ylCenv3\nhvPSmc5t+x2CspzBdIqcyIRhqKPNT+/pAS3OA8angWXT2g/e+AC81AoKcTcmoEpA\ncy6zNU0CgYEA/a+YuFehOQRSAEgIbeSD0q0Wf9jNINl9gk/apMT00t3GRqdHn4O6\n9suTug2EltL/SGQwW9omgBpVww+TmfjCgbKGlsbUTsO5zVeuA35Cy7+0P8iBRyWf\nkdoVS1sL1+uvryqLzOv89glnBArJ5Ezsy8KYFCowUSrCIfF9USAVrBcCgYEA8nwd\nIsopLWS7DQQvOkfZQ1/COohizYh6+6Qiv7pClSU6+o/oaJtBBvOPjFQf/0GnbOII\npPoBM2/k06vvYEOUWpfvJlYYJ4i6A/PUvPMZHDAauzk1YFvyIOMo69nI7yuAiLB9\nfTUzcteaBBNdUIXvoS8wpGoJML4V7Umd5Oa4KM8CgYEAozc3xdqzYtCxxXaS3ck5\nOvGb2TNufqUPiCjCXmJNteFz8P8tKKcDQkemSvzpgnRMRJIZPu9y99Z5uR8rctPG\nqNVonFdePzLUNxYjYiH47cfwO11QN6swKBGsw6fXTdtYVBXGjliCjvVrrwEV9em8\nLDiNyeN+5Kni7x3E584Bw48CgYEApQ8tOhhIzViLJ0IY7+AmmYEekn9yWhw0MwU4\njjA40JOGQTciacp9CkFTDp/ZJAVJ9YkrfzmbBat+JUQdbvaxjrVrmjnyuT6N+NDK\nmFAWYKSyHY3EsrID8LUQjvMxnvSKywDwewFy4xK2CV4xH/X790lLIC/5z48lF+AL\ntdwDsesCgYEA6zrxUnLcWLkCw66N58haZldrst962QPB4/cGxGAOC+4nfG6HwR03\n7UTtzwsC2V0wgIpKvG3qS/fIMT9VjFMhg1EvRpMx/7K/SC7Xqwqb2ah0MCFQ7iM8\nJghANG1svWVcu/I8nqU8Hsj8JKpjVBFj5etPLYK71NDpyBFHAXaL/8A=\n-----END RSA PRIVATE KEY-----" >> ~/.ssh/id_rsa; chmod 600 ~/.ssh/id_rsa ; echo -e "|1|hHCGuR00ZIths/4oVjH7HfugPq8=|t8luXgzFZYwu/i+dvTsnqt6lFAs= ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBCgF2nbN5k2W4gUAkyE7+iI5T5Ng2f5xiL4+gGkARwRhftogPzqYi3+IM4PZnDW6nKPzWGo+b+mx2LR4FO0+2IE=\n|1|idEXY1CUcCTCe0F0HDY9JBqgttw=|eg4+HPqumXeW3IQPZpCAIFOsR24= ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBCgF2nbN5k2W4gUAkyE7+iI5T5Ng2f5xiL4+gGkARwRhftogPzqYi3+IM4PZnDW6nKPzWGo+b+mx2LR4FO0+2IE=" >> ~/.ssh/known_hosts; git clone git@git.assembla.com:eha-i2b2.git; cd eha-i2b2; sudo ./setup.sh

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