# How to Install / Use PShell_ClamDigger for PowerShell

### Download and install [ClamAV for Windows](https://www.clamav.net/downloads#otherversions)
**Ensure the Install directory is - _C:\Program Files\ClamAV_**

**Download as a Zip or clone this repo to keep your copies up-to-date with any future changes.**


This guide covers the basic installation of this **PowerShell "Scriptlet"** that allows for the quick scan of any given directory with Clam AV. This Script assumes that you have installed ClamAV on your C: Drive in Program Files, otherwise it will need negligible modification. Line six, as of this commit, (cd "C:\Program Files\ClamAV")

Furthermore this script will prompt the user for;

* Directory to scan
* Directory to store quarantined files
* Directory to store the log file(automatically appends the log)

Lastly, the script will print out the log and stay alive for 2 minutes, another negligible modification.



***

**In order to run this script you may need to changer the file permissions/unblock the script from PowerShell for the downloaded file.**

As well as Unblock this script via PowerShell which will obviously need to be run as Administrator. I am in now way responsible for the loss of any files, and furthermore you'll likely need to run the command below, note, it assumes you've put the file on your desktop and that your username is username... Be a good sport change the Path to reflect where ever you have downloaded this file to and ensure to include the filename.

1. Start-Button
2. Search for PowerShell
3. Right-Click and Run PowerShell as Administrator
4. Enter the following commands

`Get-ExecutionPolicy -List`
**Determine the Current Policy**

`Unblock-File -Path C:\Users\Username\Desktop\PShell_ClamDigger.ps1`
**Create exception for a specific script**

**Then Simply Right Click the Script and Run with PowerShell**

***

> Did I reinvent the wheel? Maybe, but I needed to learn how to make wheels as well as custom tailor my own scripts to automate these scans. Why do all this? Now more than ever, we surrender our security to exterior agents when simply allowing their software to run unchecked and all the time. Simply put, ClamAV only scans, what you want, when you want. More iterations of this script will come soon to allow for Windows Task Scheduler to fully automate this process so that you can get back to the important stuff, like sipping coffee! ☕


