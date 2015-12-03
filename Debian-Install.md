#Pre-setup
> Run as **root** when needed, at your best judgment.

Before setting up the opendatacensus requested packages, we need to install some general system packages:

* curl
* build-essentials (To compile and install native addons from npm)
* git

`# apt install -y curl build-essentials git`

# Installing node.js
The current version of node.js requested by opendatacensus is 4.1

[Reference on how to install it](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)

    # curl -sL https://deb.nodesource.com/setup_4.x | bash -
    # apt install -y nodejs

# Setting up Postgresql
>The current requested version of Postgresql is 9.4

Installing Postgresql:
`# apt install postgresql-9.4`

[First Steps](https://wiki.postgresql.org/wiki/First_steps)

First connect/login as root:
    # su - postgres
    $ psql
    postgres=# help

Create a schema called **opendatacensus** in the default database called postgres

    postgres=# CREATE SCHEMA opendatacensus;

Create a role (user) with password

    postgres=# CREATE USER xxx PASSWORD 'yyy';

Grant privileges (like the ability to create tables) on new schema to new role

    postgres=# GRANT ALL ON SCHEMA opendatacensus TO xxx;

Grant privileges (like the ability to insert) to tables in the new schema to the new role

    postgres=# GRANT ALL ON ALL TABLES IN SCHEMA test TO xxx;

Grant privilege to create tables to the xxx user:

    ALTER ROLE xxx CREATEDB;

Disconnect

    postgres=# \q

Became a standard user.

The default authentication mode is set to 'ident' which means a given Linux user xxx can only connect as the postgres 
user xxx.

    su - xxx

Login from xxx user in shell to default postgres db

    xxx$ psql -d postgres

Create a table test in schema test


