### Use the [Docker instructions instead](https://github.com/usdigitalresponse/usdr-gost/wiki/Setting-up-development-environment-in-Docker-on-Windows)

*Requires:* git command line  
*Takes:* A few hours *(longer if you have to debug and fix anything)*  
*Last verified:* 2022.Sep.12

[Create a Windows Subsystem for Linux instance of Ubuntu](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-create-an-Ubuntu-instance-in-Windows-Subsystem-for-Linux)

* In Ubuntu terminal:  
    * `sudo apt update`  
    * `sudo apt upgrade -y`  
    * `exit` terminal and restart (`ubuntu`)

[Install Postgres and start it](https://www.cybertec-postgresql.com/en/postgresql-on-wsl2-for-windows-install-and-setup/)
* Execute commands up to and including `sudo service postgresql status`
* Modify `/etc/postgresql/`_NN_`/main/postgresql.conf` as described
    * `sudo vim /etc/postgresql/14/main/postgresql.conf`  
* In `/etc/postgresql/`_NN_`/main/pg_hba.conf`, set the IPv4 and IPv6 'METHOD' to 'trust'.
    * `sudo vim /etc/postgresql/14/main/pg_hba.conf`

![image](https://user-images.githubusercontent.com/3921494/180821983-c0f35a6e-fd1a-496a-8189-1010620b0ac3.png)

* `sudo service postgresql start`

* Using `psql`, create databases:  
    * `sudo -u postgres psql`  
    * `CREATE DATABASE usdr_grants;`  
    * `CREATE DATABASE usdr_grants_test;`   

* Add yourself as a user
    * `\c usdr_grants;`
    * `insert into users (email, name, role_id, agency_id, tenant_id) values ('your.email.here' , 'your name here', 1, 0, 1);`
    * `exit`

* git clone repository:  
    * `cd <directory to contain your repository>`, e.g, `cd ~/github/`
        * You can use a native Windows directory, but it will be MUCH slower : e.g.`cd /mnt/c/Users/chris/Documents/Github`
        * Downside is that you shouldn't create/edit/delete files from Windows. vim, here I come.
            * https://askubuntu.com/questions/759880/where-is-the-ubuntu-file-system-root-directory-in-windows-subsystem-for-linux-an    
    * `git clone https://github.com/usdigitalresponse/usdr-gost.git`     
    * `cd usdr-gost/`  

* Create a shell script “bootstrap.sh” containing [this](https://github.com/chrisxkeith/gost-tmp/blob/main/bootstrap.sh).  
    * Use vim editor to get line endings correct.
    * _(to be pushed to USDR github when it works)_  
 
* Make it executable and run it:  
    * `chmod a+x ./bootstrap.sh`  
    * `time ./bootstrap.sh`  
    * *(Took `real    14m49.897s` on my system.)*

Setup your email account and app password as described in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost)  
* Edit the `../server.env.sh` file as follows:  
    * `POSTGRES_URL="postgresql://postgres:your.ubuntu.password@localhost:5432/usdr_grants"`
    * `POSTGRES_TEST_URL="postgresql://postgres:your.ubuntu.password@localhost:5432/usdr_grants_test"`
    * `NODEMAILER_EMAIL=your.email.account@gmail.com`
    * `NODEMAILER_EMAIL_PW=your.app.password`

* Add the following to ~/.bashrc (`vim ~/.bashrc`):  
    * `cd /mnt/c/Users/chris/Documents/Github/` # (replace with your path)  
    * `export $(cat ./server.env.sh)`  

Restart Ubuntu terminal.  
`sudo service postgresql start`
* Setup the database
    * `cd <path-to-repository>/packages/server` e.g. `cd /mnt/c/Users/chris/Documents/Github/usdr-gost/packages/server`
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

* Run the backend server
    * `cd ../..`
    * `yarn start:server`
    * Wait for the `App running on port 3000!` message.

* Run the frontend server
    * New Ubuntu terminal
    * `cd <path-to-repository>` e.g. `cd ~/github/usdr-gost`
    * `yarn start:client`
    * Wait for `App running at:` messages.

* Browser: `localhost:8080`

* Notes
    * You will have to `sudo service postgresql start` after rebooting your machine, but not if you shutdown and reopen Ubuntu terminal(s).