Install Docker Desktop for Windows
* https://docs.docker.com/desktop/install/windows-install/ 
    * ... might want to read the system requirements ... 
* ![image](https://user-images.githubusercontent.com/3921494/193369050-65f50799-abb0-4b5e-bee4-58646af9c30f.png)  

Reboot and accept license.
  
Verify in PowerShell:  
* `PS C:\Users\chris\Documents\Github> docker --version`  
* `Docker version 20.10.17, build 100c701` 
* `PS C:\Users\chris\Documents\Github> docker-compose --version`  
* `docker-compose version 1.29.2, build 5becea4c` 

Clone repository:  
* `cd <directory for your repository>` e.g., `cd C:\Users\chris\Documents\Github`
* `git clone https://github.com/usdigitalresponse/usdr-gost.git`

Set up app password for sending emails as described in https://github.com/usdigitalresponse/usdr-gost/tree/_staging  

Set up .env files:  
* `cd .\usdr-gost\`
* `copy packages\server\.env.example packages\server\.env`
* `copy packages\client\.env.example packages\client\.env`

Edit .env file(s) as described in the [Docker README.md](https://github.com/usdigitalresponse/usdr-gost/blob/426-docker/docker/README.md)  
* ... when integrated -> https://github.com/usdigitalresponse/usdr-gost/blob/_staging/docker/README.md  
* Remove any comment lines (starting with #)
* Set NODEMAILER* variables in server\.env, e.g.,
    * `NODEMAILER_EMAIL=chrixkeith@gmail.com`
    * `NODEMAILER_EMAIL_PW=<your app password>`

Follow instructions in the [Docker README.md](https://github.com/usdigitalresponse/usdr-gost/blob/426-docker/docker/README.md) in the __Setup__, __Seed___ and __Run tests__ sections  
* Share files as necessary
    * ![image](https://user-images.githubusercontent.com/3921494/193422628-bcc8a8fa-6a00-41e0-8dd2-3fb1c4ab0016.png)
* Accept any requests to open ports in your firewall

Add yourself as a user
* Run bash in Docker container
    * `docker compose exec postgres bash`
* `psql -U postgres` (password from docker-compose.yml)   
    * `\c usdr_grants;`
    * `insert into users (email, name, role_id, agency_id, tenant_id) values ('your.email.here' , 'your name here', 1, 0, 1);`
    * `exit`

Verify that you can get to the login page and login
* Browser: `localhost:8080`

### Notes
* After rebooting, you might have to run the Docker Desktop to start the Docker daemon (or add it to your startup as described [here](https://support.microsoft.com/en-us/windows/add-an-app-to-run-automatically-at-startup-in-windows-10-150da165-dcd9-7230-517b-cf3c295d89dd)).
* To reduce noise from the app log: `ENABLE_GRANTS_SCRAPER=false` in the `server/.env` file
