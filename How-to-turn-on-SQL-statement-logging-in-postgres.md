### Docker

Using knex
* Add `DEBUG=knex:query` to the `packages/server/.env` file  
* Run `docker compose up -d` to reload the changes
* Run `docker compose logs app -f -t` to see the log

Using postgres (*not verified, but may show SQL parameters better than knex*)
* Modify `docker-compose.yml` so that the `services.postgres.environment` array contains the following new entry: `- POSTGRESQL_PGAUDIT_LOG: all`
* Run `docker compose up -d` to reload Postgres container
* Run `docker compose logs postgres -f -t`
* Hit the "Browse Grants" tab to verify that the SQL statements are being logged

### WSL / Ubuntu

`sudo nano /etc/postgresql/14/main/postgresql.conf`

Add:  
![image](https://user-images.githubusercontent.com/3921494/194920399-f83159e0-9904-46d4-ba5c-401dedd97855.png)

`chris@2018-ck-nuc:~/github/usdr-gost$ sudo service postgresql stop`  
 `* Stopping PostgreSQL 14 database server                                                                      [ OK ]`  
`chris@2018-ck-nuc:~/github/usdr-gost$ sudo service postgresql start`  
 `* Starting PostgreSQL 14 database server                                                                      [ OK ]`  
`chris@2018-ck-nuc:~/github/usdr-gost$`

`sudo nano /etc/postgresql/14/where_are_the_log_files?`

Reference: https://stackoverflow.com/questions/722221/how-to-log-postgresql-queries 
