Requires: *Some Linux command line knowledge*  
Takes: *A few hours depending on your machine and network connection (more if you hit errors)*

[Install Windows Subsystem for Linux](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-create-an-Ubuntu-instance-in-Windows-Subsystem-for-Linux)  

Install Node.js and other infrastructure
* `sudo apt update`
* `sudo apt install nodejs`
* `sudo apt install npm`
* `npm install`
    * _Currently fails with_ `chrisxkeith@2022-inspiron:~/Github/usdr-gost$ npm install  `
`npm ERR! code EBADENGINE  `
`npm ERR! engine Unsupported engine  `
`npm ERR! engine Not compatible with your version of node/npm: cares-grant-opportunities@1.0.0  `
`npm ERR! notsup Not compatible with your version of node/npm: cares-grant-opportunities@1.0.0  `
`npm ERR! notsup Required: {"node":"16.14.0","yarn":">=1.22.4","npm":"please-use-yarn"}  `
`npm ERR! notsup Actual:   {"npm":"8.5.1","node":"v12.22.9"}  `

Install Docker Desktop for Windows
* https://docs.docker.com/desktop/install/windows-install/ 
    * *Might want to read the system requirements* 
* Take defaults
* Run Docker Desktop and accept license.
  
Verify in Ubuntu terminal:  
* `$ docker --version`
* `Docker version 20.10.17, build 100c701` 

Install (and run) Visual Studio Code:
* https://code.visualstudio.com/docs/remote/wsl
* `code .`

Follow [platform-independent steps](https://github.com/usdigitalresponse/usdr-gost/wiki/Platform-independent-install-instructions).

### Notes
* After rebooting, you might have to run the Docker Desktop to start the Docker daemon (or add it to your startup as described [here](https://support.microsoft.com/en-us/windows/add-an-app-to-run-automatically-at-startup-in-windows-10-150da165-dcd9-7230-517b-cf3c295d89dd)).

