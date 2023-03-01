Requires: *Some Linux command line knowledge*  
Takes: *A few hours depending on your machine and network connection (more if you hit errors). Requires multiple reboots.*

[Install Windows Subsystem for Linux](https://github.com/usdigitalresponse/usdr-gost/wiki/How-to-create-an-Ubuntu-instance-in-Windows-Subsystem-for-Linux)  

Install Docker Desktop for Windows
* https://docs.docker.com/desktop/install/windows-install/ 
    * *Might want to read the system requirements* 
* Take defaults
* Run Docker Desktop and accept license.
* Let it start.
  
Verify in Ubuntu terminal:  
* `$ docker --version`
* `Docker version 20.10.17, build 100c701` 

Install (and run) Visual Studio Code:
* https://code.visualstudio.com/docs/remote/wsl

Run `git clone` and setting up .env files as described in [platform-independent steps](https://github.com/usdigitalresponse/usdr-gost/wiki/Platform-independent-install-instructions).

_**Not needed with Docker?**_

Install Node.js and other infrastructure. You may need to run with `sudo`.
* https://github.com/chrisxkeith/gost-tmp/blob/main/bootstrap.sh
* `cd usdr-gost`
* `time sudo ../gost-tmp/bootstrap.sh`

Follow the rest of the [platform-independent steps](https://github.com/usdigitalresponse/usdr-gost/wiki/Platform-independent-install-instructions).

### Notes
* After rebooting, you might have to run the Docker Desktop to start the Docker daemon (or add it to your startup as described [here](https://support.microsoft.com/en-us/windows/add-an-app-to-run-automatically-at-startup-in-windows-10-150da165-dcd9-7230-517b-cf3c295d89dd)).

