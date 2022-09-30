Install Docker Desktop for Windows
* https://docs.docker.com/desktop/install/windows-install/ 
    * Might want to read the system requirements... 
* ![image](https://user-images.githubusercontent.com/3921494/193369050-65f50799-abb0-4b5e-bee4-58646af9c30f.png)  

Reboot and accept license.
  
Verify in PowerShell:  
* `PS C:\Users\chris\Documents\Github> docker --version`  
* `Docker version 20.10.17, build 100c701` 
* `PS C:\Users\chris\Documents\Github> docker-compose --version`  
* `docker-compose version 1.29.2, build 5becea4c`  

(*Not verified yet!*) Follow instructions in:  
* https://github.com/usdigitalresponse/usdr-gost/blob/426-docker/docker/README.md
    * (when integrated) https://github.com/usdigitalresponse/usdr-gost/blob/_staging/docker/README.md  

Changes:
* May have to run Powershell as Administrator
* Need to copy client .env.example to .env
