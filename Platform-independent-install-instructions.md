Clone repository:  
* `cd <directory for your repository>` e.g., `cd ~/github`
* `git clone https://github.com/usdigitalresponse/usdr-gost.git`

Set up app password for sending emails as described in https://github.com/usdigitalresponse/usdr-gost/tree/_staging  

Set up .env files:  
* `cd usdr-gost/`
* `cp packages/server/.env.example packages/server/.env`
* `cp packages/client/.env.example packages/client/.env`

Edit .env file(s) as described in the [Docker README.md](https://github.com/usdigitalresponse/usdr-gost/blob/_staging/docker/README.md)  
* Remove any comment lines (starting with #)
* Set NODEMAILER* variables in `server/.env`, e.g.,
    * `NODEMAILER_EMAIL=chrixkeith@gmail.com`
    * `NODEMAILER_EMAIL_PW=<your app password>`

Follow instructions in the [Docker README.md](https://github.com/usdigitalresponse/usdr-gost/blob/_staging/docker/README.md) in the __Setup__ and __Seed__ sections (You may need to run `docker compose exec app yarn setup` after `docker compose up -d`)  
* Share files as necessary
    * ![image](https://user-images.githubusercontent.com/3921494/193422628-bcc8a8fa-6a00-41e0-8dd2-3fb1c4ab0016.png)
* Accept any requests to open ports in your firewall

Run test suites:
* `docker compose exec app yarn test`

Add yourself as a user
* Run bash in Docker container
    * `docker compose exec postgres bash`
    * `export PGPASSWORD=<ask_someone_for_the_password>`
    * `psql -U postgres`
        * `\c usdr_grants;`
        * `insert into users (email, name, role_id, agency_id, tenant_id) values ('your.email.here' , 'your name here', 1, 0, 1);`
        * `\q`
    * `exit`

Verify that you can get to the login page and login
* http://localhost:8080

Recommended but not required:
* [Load grants from grants.gov](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-force-grant-scraper-to-run)
