_Not fully verified yet_

Assuming the sql file in your current directory was called something like `something.sql`:

`$ docker compose cp ./something.sql postgres:/tmp/something.sql`

`$ docker compose postgres exec bash`

`$ chmod a+x /tmp/something.sql`

`$ postgres -u postgres usdr_grants --file /tmp/something.sql`

