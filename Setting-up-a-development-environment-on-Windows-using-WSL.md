### [Use Docker images instead](https://github.com/usdigitalresponse/usdr-gost/wiki/Setting-up-development-environment-in-Docker-on-Windows)

* Takes: A couple hours *(longer if you have to debug and fix anything)*  
* Requires: Some Linux command line familiarity and nano or vim editors
* Last verified: *2022.Oct.12*

[Create a Windows Subsystem for Linux instance of Ubuntu](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-create-an-Ubuntu-instance-in-Windows-Subsystem-for-Linux)

In Ubuntu terminal:  
* `sudo apt update`  
* `sudo apt upgrade -y`  
* `exit` terminal and restart (`ubuntu`)

Setup bootstrapping environment
* `mkdir ~/github/` # Create parent directory for repositories 
* `cd ~/github/`
* `git clone https://github.com/chrisxkeith/gost-tmp.git`
* `cd ./gost-tmp/`

[Install Postgres and start it](https://www.cybertec-postgresql.com/en/postgresql-on-wsl2-for-windows-install-and-setup/)
* Run https://github.com/chrisxkeith/gost-tmp/blob/main/install-postgres.sh
* Modify localhost entry in `/etc/postgresql/`_NN_`/main/postgresql.conf` as described [here](https://www.cybertec-postgresql.com/en/postgresql-on-wsl2-for-windows-install-and-setup/)
    * `sudo nano /etc/postgresql/14/main/postgresql.conf` (can't use VSC in sudo)
* In `/etc/postgresql/`_NN_`/main/pg_hba.conf`, set the IPv4 and IPv6 'METHOD' to 'trust'.
    * `sudo nano /etc/postgresql/14/main/pg_hba.conf`

![image](https://user-images.githubusercontent.com/3921494/180821983-c0f35a6e-fd1a-496a-8189-1010620b0ac3.png)

* `code .` # Install and run Visual Studio Code
* `exit` Ubuntu terminal
* Open Ubuntu terminal in VSC (`Terminal` -> `New Terminal`)
    * `sudo service postgresql start`
    * Using `psql`, create databases:  
    * `sudo -u postgres psql`  
        * `CREATE DATABASE usdr_grants;`  
        * `CREATE DATABASE usdr_grants_test;`   

Setup Github credentials *(currently I have to:)*
* Go to an Ubuntu window outside of VSC
* For a 'push', enter your Github user name and token when prompted

Clone repository:  
* `cd ~/github/`
* `git clone https://github.com/usdigitalresponse/usdr-gost.git`     
* `cd usdr-gost/`  

Run bootstrap script (in Ubuntu outside of VSC):  
* `../gost-tmp/bootstrap.sh`

Setup your email account and app password as described in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost)
  
Edit the `packages/server/.env` file as follows:  
* `POSTGRES_URL="postgresql://postgres:your.ubuntu.password@localhost:5432/usdr_grants"`
* `POSTGRES_TEST_URL="postgresql://postgres:your.ubuntu.password@localhost:5432/usdr_grants_test"`
* `NODEMAILER_EMAIL=your.email.account@gmail.com`
* `NODEMAILER_EMAIL_PW=your.app.password`

Add the following to ~/.bashrc (`vim ~/.bashrc`):  
* `cd ~/github/usdr-gost` # (replace with your path)  
* `export $(cat packages/server/.env)`  

Restart Ubuntu terminal.  
`sudo service postgresql start`
* Setup the database
    * `cd <path-to-repository>/packages/server` e.g. `cd ~/github/usdr-gost/packages/server`
    * `yarn db:migrate` 
    * `yarn db:seed`

* Run server automated tests
    * `cd packages/server`
    * `yarn test`
    * ... `Done in 14.41s.`

* Run client automated tests
    * `cd ../client`
    * `yarn test`
    * ... `Done in 12.53s.`

Add yourself as a user
* `sudo -u postgres psql`  
    * `\c usdr_grants;`
    * `insert into users (email, name, role_id, agency_id, tenant_id) values ('your.email.here' , 'your name here', 1, 0, 1);`
    * `exit`

* Run the backend server
    * `cd ~/github/usdr-gost/`
    * `yarn start:server`
    * Wait for the `App running on port 3000!` message.

* Run the frontend server
    * New Ubuntu terminal
    * `cd <path-to-repository>` e.g. `cd ~/github/usdr-gost`
    * `yarn start:client`
    * Wait for `App running at:` messages.

* Browser: `localhost:8080`

Notes
* You will have to `sudo service postgresql start` after rebooting your machine, but not if you shutdown and reopen Ubuntu terminal(s).
* chris.keith@gmail.com for questions