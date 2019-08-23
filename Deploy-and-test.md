# Deploy and test

## Database

Download the proper docker image for the database

``
sudo docker pull postgres:9
``

Run an instance with a test database:

Database host: db-test

Database database: test

Database user: postgres

Database password: secret 

``
sudo docker run -it --name db-test  -v ./doc/test.sql:/docker-entrypoint-initdb.d/001_test.sql -e POSTGRES_PASSWORD="secret" -e POSTGRES_DB=test postgres:9
``

## Script

Download the latest version of the debian operating system container image

``
sudo docker pull debian:latest
``

Create the instance to test de code

``
sudo docker run -it --name txt2sql-test --link db-test debian:latest
``

Download the required binaries to execute the script

``
root@txt2sql /# apt-get update && apt-get install git python3 python3-psycopg2
``

Download the source code to test

``
root@txt2sql /# cd /usr/src/ && git clone https://github.com/rodolfoarces/txt-to-sql.git txt2sql
``

To test script run the following command, observe that the --host paremeter must match the container name set in the database section run:
``
python3 ./txt2sql.py --host db-test --table test --database test --user postgres --column txt --password secret --file doc/test.txt
``