# Not working.

Requires: [git command line](https://git-scm.com/downloads)  
Takes: A few hours *(longer if you have to debug and fix anything)*

Create a Windows Subsystem for Linux instance of Ubuntu:
* [Microsoft Store App](https://aka.ms/wslstore)
* Search for Ubuntu
* ![image](https://user-images.githubusercontent.com/3921494/183301310-c5f0fb22-cd4d-4ffb-9b37-f0079d2e2fd9.png)
* [Enable WSL](https://answers.microsoft.com/en-us/insider/forum/all/how-to-enable-the-windows-subsystem-for-linux/16e8f2e8-4a6a-4325-a89a-fd28c7841775)
* Install. If the text-input screen comes up, use tab and enter to navigate, not mouse-clicks.
    * ![image](https://user-images.githubusercontent.com/3921494/183302529-e7524548-faae-4fe8-aec7-d9b3ffc1b088.png)
* Take defaults
* [Make copy/paste easier](https://codetryout.com/wsl-enable-ctrl-c-and-v/)
    * Set in Defaults as well as Properties
    * *You may need to use shift-insert to paste password prompts.*

In Ubuntu terminal:  
`sudo apt update`  
`sudo apt upgrade -y`  

[Install and use zsh](https://www.tecmint.com/install-zsh-in-ubuntu/). Take defaults unless you know what you're doing.

`exit` terminal and restart (`ubuntu`)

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

Switch to **Powershell** window to use Git
* Unable to rebuild git in WSL/Ubuntu as described here [Rebuild git client](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-rebuild-git-client) to avoid this: `error: RPC failed; curl 56 GnuTLS recv error (-24): Decryption has failed.`  

`cd <directory to contain your repository>`, e.g, `cd /mnt/c/Users/chris/Documents/Github`   
`git clone https://github.com/usdigitalresponse/usdr-gost.git`   
`cd usdr-gost/`  

Create a shell script “bootstrap.sh” containing [this](https://github.com/chrisxkeith/gost-tmp/blob/main/bootstrap.sh).  
* Use vim editor to get line endings correct.
* _(to be pushed to USDR github when it works)_  
 
Make it executable and run it:  
`chmod ./bootstrap.sh a+x`  
`time ./bootstrap.sh`  

(Took `real    14m49.897s` on my system.)

# zsh ???
Edit .env file(s) as described in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).

Add the following to ~/.bashrc (`vim ~/.bashrc`):  
`cd /mnt/c/Users/chris/Documents/Github/usdr-gost/packages/client` # (replace with your path)  
`export $(cat .env)`  
`cd ../server` 
`export $(cat .env)`  

Restart Ubuntu terminal.   
Run the yarn db commands in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).  
_**Fails**_:  
`server: Using environment: development`    
`server: Unable to acquire a connection`  
`server: Error: Unable to acquire a connection`

Run the backend and client servers using the yarn commands in the [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).  
For the `server`, wait for the `App running on part 3000!` message.  
For the `client` server in `./packages/client`, wait for the `App running at:` messages.



