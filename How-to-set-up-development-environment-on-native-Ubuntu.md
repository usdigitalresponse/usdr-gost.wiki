
# In progress

In Ubuntu terminal:  
`sudo apt update`  
`sudo apt upgrade -y`  

`exit` terminal and restart (`ubuntu`)

[Install Postgres and start it](https://www.cybertec-postgresql.com/en/postgresql-on-wsl2-for-windows-install-and-setup/)
* Execute commands up to and including `sudo service...`
* Modify `/etc/postgresql/`_NN_`/main/postgresql.conf` as described
* In `/etc/postgresql/`_NN_`/main/pg_hba.conf`, set the IPv4 and IPv6 'METHOD' to 'trust'. 

![image](https://user-images.githubusercontent.com/3921494/180821983-c0f35a6e-fd1a-496a-8189-1010620b0ac3.png)

* `sudo service postgresql stop`
* `sudo service postgresql start`

* Using `psql`, create databases:  
    * `sudo -u postgres psql`  
    * `CREATE DATABASE usdr_grants;`  
    * `CREATE DATABASE usdr_grants_test;`  
    * `exit`  

# Doesn't work
[Rebuild git client](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-rebuild-git-client) to avoid this: `error: RPC failed; curl 56 GnuTLS recv error (-24): Decryption has failed.`  

`cd <directory to contain your repository>`, e.g, /mnt/c/Users/chris/Documents/Github   
`git clone https://github.com/usdigitalresponse/usdr-gost.git`   
`cd usdr-gost/`  

Create a shell script “bootstrap.sh” _(to be pushed to USDR github when it works)_ containing [this](https://github.com/chrisxkeith/gost-tmp/blob/main/bootstrap.sh).   
 
Make it executable and run it:  
`chmod ./bootstrap.sh a+x`  
`time ./bootstrap.sh`  

(Took `real    14m49.897s` on my system.)

Edit .env file(s) as described in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).

Add the following to ~/.bashrc:  
`cd /mnt/c/Users/chris/Documents/Github/usdr-gost/packages/client` # (replace with your path)  
`export $(cat .env)`  
`cd ../server`  
`export $(cat .env)`  

Run the yarn setup commands in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).  
Run the backend and client servers using the yarn commands in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).  
For the `server`, wait for the `App running on part 3000!` message.  
For the `client` server in `./packages/client`, wait for the `App running at:` messages.

Set up GMail **TODO**
***
To turn off the scraper in the server, change this line in the `packages/server/.env` file:  
`ENABLE_GRANTS_SCRAPER=true`


