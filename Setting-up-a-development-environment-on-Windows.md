# In progress...
Requires: [git command line](https://git-scm.com/downloads)

Create a Windows Subsystem for Linux instance of Ubuntu:
* [Install WSL | Microsoft Docs](https://docs.microsoft.com/en-us/windows/wsl/install)
* Run Powershell as Administrator
* Create instance (should bring up Ubuntu terminal)

`wsl –install -d Ubuntu`

In Ubuntu terminal:  
`sudo apt update`  
`sudo apt upgrade -y`  

`exit` terminal and restart (`wsl`)

[Install Postgres and start it](https://kontext.tech/article/616/install-postgresql-on-wsl)

Verify it works, create databases:  
`pqsl`  
`CREATE DATABASE usdr_grants;`  
`CREATE DATABASE usdr_grants_test;`  
`exit` (psql)  
`exit` (sudo -i -u postgres)

`cd <directory to contain your repository>`, e.g, /mnt/c/Users/chris/Documents/Github   
`git clone https://github.com/usdigitalresponse/usdr-gost.git`   
`cd usdr-gost/`  

Create a shell script “bootstrap.sh” _(to be pushed to github when it works)_ containing [this](https://github.com/usdigitalresponse/usdr-gost/wiki/bootstrap-shell-script).   
 
Make it executable and run it:  
`chmod ./bootstrap.sh a+x`  
`./bootstrap.sh`  

Add the following to ~/.bashrc:  
`cd /mnt/c/Users/chris/Documents/Github/usdr-gost/packages/client # (replace with your path)`  
`export $(cat .env)`  
`cd ../server`  
`export $(cat .env)`  

`exit` terminal and restart (`wsl`)

***
Last verified on:
* Windows 10 Pro, Version 21H1 (OS Build 19043.1766) 
* Ubuntu : Linux 2018-ck-nuc 4.19.128-microsoft-standard #1 SMP Tue Jun 23 12:58:10 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux
* Postgres 12


