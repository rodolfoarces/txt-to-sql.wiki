# Deploy en test

## Database

sudo docker pull postgres:9

sudo docker run -

## Script

Download the latest version of the debian operating system container image

``
sudo docker pull debian:latest
``

Create the instance to test de code

``
sudo docker run -it --name txt2sql-test debian:latest
``

Download the required binaries to execute the script

``
root@txt2sql /# apt-get update && apt-get install git python3 python3-psycopg2
``

Download the source code to test

``
root@txt2sql /# cd /usr/src/ && git clone https://github.com/rodolfoarces/txt-to-sql.git txt2sql
``