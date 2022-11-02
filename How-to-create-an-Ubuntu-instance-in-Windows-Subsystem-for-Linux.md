_Use [this](https://github.com/usdigitalresponse/usdr-gost/wiki/Setting-up-development-environment-in-Docker-on-Windows) instead._  

_Keeping this page around for reference only._

***
Create a Windows Subsystem for Linux instance of Ubuntu:
* [Microsoft Store App](https://aka.ms/wslstore)
* Search for Ubuntu
* ![image](https://user-images.githubusercontent.com/3921494/183301310-c5f0fb22-cd4d-4ffb-9b37-f0079d2e2fd9.png)
* [Enable WSL](https://answers.microsoft.com/en-us/insider/forum/all/how-to-enable-the-windows-subsystem-for-linux/16e8f2e8-4a6a-4325-a89a-fd28c7841775)
* Create a password in a password manager, e.g., [1Password](https://1password.com/)
* Install (or open). _You may have to install kernel updates and [allow Powershell scripts to run](https:/go.microsoft.com/fwlink/?LinkID=135170)._
    - Powershell as Administrator
    - `Set-ExecutionPolicy ByPass -scope LocalMachine` 
* When the text-input screen comes up, use tab and enter to navigate, not mouse-clicks.
    * ![image](https://user-images.githubusercontent.com/3921494/183302529-e7524548-faae-4fe8-aec7-d9b3ffc1b088.png)
* Take defaults (you will have to manually enter your password)
* [Make copy/paste easier](https://codetryout.com/wsl-enable-ctrl-c-and-v/)
    * Set in Defaults as well as Properties
    * *You may still need to use shift-insert to paste password prompts.*
