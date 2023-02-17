_Not fully verified yet_

Create the file (e.g., `/tmp/something.sql`) outside of Docker.

`$ docker compose cp ./something.sql postgres:/tmp/something.sql`

`$ docker compose exec postgres bash`

`I have no name!@postgres:/$ export PGPASSWORD=password123 ; psql -U postgres usdr_grants --file /tmp/something.sql`

To edit the file, open another terminal.

`$ docker compose exec postgres bash`

_Need to find an editor in this container. No vim or nano._

`I have no name!@postgres:/$ <what editor exists here?> /tmp.something.sql`

