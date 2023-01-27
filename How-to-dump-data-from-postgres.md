Instead, you might be able to connect to the db in Render (just be careful what you do with it):

https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-connect-from-your-local-app-server-to-a-remote-db

***
... in progress ...

* Get URL from Render site.
* Example for one table (grants)

`chris@2018-ck-nuc:~/github/usdr-gost$ time pg_dump postgres://gost_grants_tools_staging_db_user:aSthkxc1eJ7hqpSMg1ifekkvB3rrMENe@dpg-c9llg7bvog4k16dhn2s0-a.oregon-postgres.render.com:5432/gost_grants_tools_staging_db --column-inserts --data-only --table=grants > grants.sql`  
  
`real    0m14.078s`  
`user    0m0.598s`  
`sys     0m2.690s`  
`chris@2018-ck-nuc:~/github/usdr-gost$ ls -l grants.sql`  
`-rw-r--r-- 1 chris chris 42261390 Jan 25 15:33 grants.sql`

* Example for whole db

`chris@2018-ck-nuc:~/github/usdr-gost$ time pg_dump postgres://gost_grants_tools_staging_db_user:aSthkxc1eJ7hqpSMg1ifekkvB3rrMENe@dpg-c9llg7bvog4k16dhn2s0-a.oregon-postgres.render.com:5432/gost_grants_tools_staging_db > staging.sql`  
  
`real    0m15.142s`  
`user    0m0.456s`  
`sys     0m0.858s`  
`chris@2018-ck-nuc:~/github/usdr-gost$ ls -l staging.sql`  
`-rw-r--r-- 1 chris chris 41868956 Jan 25 15:41 staging.sql`
   
