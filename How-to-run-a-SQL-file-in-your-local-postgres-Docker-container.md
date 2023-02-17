_Not fully verified yet_

Assuming the sql file in your current directory was called something like `something.sql`:

`$ docker compose cp ./something.sql postgres:/tmp/something.sql`

`$ docker compose exec postgres chmod a+x /tmp/something.sql`

This copies the local `something.sql` file to `/tmp/something.sql`

`$ docker compose exec postgres -U postgres usdr_grants --file /tmp/something.sql`

will run the file living in the container at `/tmp/something.sql`