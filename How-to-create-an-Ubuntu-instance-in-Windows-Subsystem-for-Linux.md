* [Enable WSL](https://answers.microsoft.com/en-us/insider/forum/all/how-to-enable-the-windows-subsystem-for-linux/16e8f2e8-4a6a-4325-a89a-fd28c7841775) (up to but not including: 'Press Windows key + X')
* Go to the Microsoft Store app and search for Ubuntu:
![Ubuntu in the Microsoft Store](https://user-images.githubusercontent.com/3921494/183301310-c5f0fb22-cd4d-4ffb-9b37-f0079d2e2fd9.png)
* Install and open. _You may have to [install kernel updates](https://aka.ms/wsl2kernel) and allow Powershell scripts to run._
    - Powershell as Administrator
    - `Set-ExecutionPolicy ByPass -scope LocalMachine`
* If the text-input screen comes up, use tab and enter to navigate, **not** mouse-clicks.
    * ![image](https://user-images.githubusercontent.com/3921494/183302529-e7524548-faae-4fe8-aec7-d9b3ffc1b088.png)
* (Optional) Create a password in a password manager, e.g., [1Password](https://1password.com/)
* Take defaults (you will have to manually enter your password)
* (Optional) [Make copy/paste easier](https://codetryout.com/wsl-enable-ctrl-c-and-v/)
    * Set in Defaults as well as Properties
    * *You may still need to use shift-insert to paste password prompts.*
* `PS C:\Users\chris> wsl --set-version Ubuntu 2`