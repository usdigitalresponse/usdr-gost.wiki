Requires: *Some Linux command line knowledge*  
Takes: *An hour or so (unless you hit errors)*

[Install Windows Subsystem for Linux](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-create-an-Ubuntu-instance-in-Windows-Subsystem-for-Linux)

Install Docker Desktop for Windows
* https://docs.docker.com/desktop/install/windows-install/ 
    * ... might want to read the system requirements ... 
* Take defaults
* Reboot
* Run Docker Desktop and accept license.
  
Verify in Ubuntu terminal:  
* `$ docker --version`
* `Docker version 20.10.17, build 100c701` 

Clone repository:  
* `cd <directory for your repository>` e.g., `cd ~/github`
* `git clone https://github.com/usdigitalresponse/usdr-gost.git`

Set up app password for sending emails as described in https://github.com/usdigitalresponse/usdr-gost/tree/_staging  

Set up .env files:  
* `cd usdr-gost/`
* `cp packages/server/.env.example packages/server/.env`
* `cp packages/client/.env.example packages/client/.env`

* Run Visual Studio Code:
    * `cd usdr-gost/`
    * `code .`

Edit .env file(s) as described in the [Docker README.md](https://github.com/usdigitalresponse/usdr-gost/blob/_staging/docker/README.md)  
* Remove any comment lines (starting with #)
* Set NODEMAILER* variables in server/.env, e.g.,
    * `NODEMAILER_EMAIL=chrixkeith@gmail.com`
    * `NODEMAILER_EMAIL_PW=<your app password>`

Follow instructions in the [Docker README.md](https://github.com/usdigitalresponse/usdr-gost/blob/_staging/docker/README.md) in the __Setup__ and __Seed___ sections  
* Share files as necessary
    * ![image](https://user-images.githubusercontent.com/3921494/193422628-bcc8a8fa-6a00-41e0-8dd2-3fb1c4ab0016.png)
* Accept any requests to open ports in your firewall

Run test suites:
* `docker compose exec app yarn test`

Add yourself as a user
* Run bash in Docker container
    * `docker compose exec postgres bash`
* `psql -U postgres`
    * password from [docker-compose.yml](https://github.com/usdigitalresponse/usdr-gost/blob/_staging/docker-compose.yml)   
    * `\c usdr_grants;`
    * `insert into users (email, name, role_id, agency_id, tenant_id) values ('your.email.here' , 'your name here', 1, 0, 1);`
    * `exit`

Verify that you can get to the login page and login
* http://localhost:8080

### Notes
* After rebooting, you might have to run the Docker Desktop to start the Docker daemon (or add it to your startup as described [here](https://support.microsoft.com/en-us/windows/add-an-app-to-run-automatically-at-startup-in-windows-10-150da165-dcd9-7230-517b-cf3c295d89dd)).
* To reduce noise from the app log: `ENABLE_GRANTS_SCRAPER=false` in the `server/.env` file and rebuild Docker app image.
