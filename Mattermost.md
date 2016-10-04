# Mattermost

[Mattermost](https://www.mattermost.org/) is a production-ready Linux self-hosted Slack
alternative. It is written in Goland and [React](https://facebook.github.io/react/), and run with Postgres.

Installation and settings have been done following the [mattermost official doc]
(https://docs.mattermost.com/install/prod-rhel-7.html) for RHEL 7.



### Postgresql settings

* Create the mattermost database and user

```
postgres=# CREATE USER mmuser WITH PASSWORD 'XXXYYY';
CREATE ROLE
postgres=# CREATE DATABASE mattermost TEMPLATE template0 OWNER mmuser;
CREATE DATABASE
postgres=# GRANT ALL PRIVILEGES ON DATABASE mattermost to mmuser;
GRANT
postgres=# \c mattermost
mattermost=# CREATE SCHEMA mattermostSchema AUTHORIZATION mmuser;
CREATE SCHEMA
mattermost=# \q
```

* Alter

```
\db\pgsql\data\pg_hba.conf
---------------------------------
host     mattermost         mmuser      127.0.0.1/32    md5
---------------------
```

* check:
```
% psql --host=127.0.0.1 --dbname=mattermost --username=mmuser
Password for user mmuser:
psql (9.5.3)
Type "help" for help.

mattermost=>
```

Create a new A record **mattermost.thetradinghall.com**

### Mattermost settings








## Ressources
* [Choosing Mattermost over Rocket.chat](http://www.akitaonrails.com/2016/08/13/choosing-mattermost-over-rocket-chat-and-slack)
