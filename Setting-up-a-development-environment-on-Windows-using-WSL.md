# Not working.

Requires: [git command line](https://git-scm.com/downloads)  
Takes: A few hours *(longer if you have to debug and fix anything)*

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
    * `exit`  

* Switch to **Powershell** window to use Git  
    * `cd <directory to contain your repository>`, e.g, `cd c:\Users\chris\Documents\Github`     
    * `git clone https://github.com/usdigitalresponse/usdr-gost.git`     
    * *Note: I was unable to rebuild git in WSL/Ubuntu as described here:* [Rebuild git client](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-rebuild-git-client) to avoid this: `error: RPC failed; curl 56 GnuTLS recv error (-24): Decryption has failed.`  

* Back to WSL  
    * `cd <directory to contain your repository>`, e.g, `cd /mnt/c/Users/chris/Documents/Github`     
    * `cd usdr-gost/`  

* Create a shell script “bootstrap.sh” containing [this](https://github.com/chrisxkeith/gost-tmp/blob/main/bootstrap.sh).  
    * Use vim editor to get line endings correct.
    * _(to be pushed to USDR github when it works)_  
 
* Make it executable and run it:  
    * `chmod a+x ./bootstrap.sh`  
    * `time ./bootstrap.sh`  
    * *(Took `real    14m49.897s` on my system.)*


Setup your email account is described in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost)  
# TODO: Figure out how to fix errors while trying to add env variables to server environment.
Edit the `../.env.server` file as described in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).  

Add the following to ~/.bashrc (`vim ~/.bashrc`):  
`cd /mnt/c/Users/chris/Documents/Github/usdr-gost/packages/client` # (replace with your path)  
`export $(cat .env)`  
`cd ../../` 
`export $(cat ../.env.server)`  

Restart Ubuntu terminal.   
Run the yarn db commands in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).  
_**Fails**_:  
`server: Using environment: development`    
`server: Unable to acquire a connection`  
`server: Error: Unable to acquire a connection`

Run the backend and client servers using the yarn commands in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).  
For the `server`, wait for the `App running on part 3000!` message.  
For the `client` server in `./packages/client`, wait for the `App running at:` messages.



