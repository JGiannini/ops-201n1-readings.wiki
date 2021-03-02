# System Log Analysis, Registry, Control Panel

## What is Windows Registry?
* Windows Registry is a collection of databases where Windows and other programs store all of their configuration settings. 
* Since it is used by all programs, it helps bring together the settings that would otherwise be scattered all across the disk
* By default, the registry contains hidden features we have to manually edit to reveal - this is known as registry hacking.
* System wide vs each user: There are registry settings that apply across the entire system to all users, and then also each Windows user account has its own individual settings.
* When you start up Windows it loads settings stored in NTUSER.dat files into system memory. Then when launching a program it checks the registry stored in memory to locate the right configuration settings. 
* Editing a program's settings also can change the settings located in the registry. 
* After shutting down the machine, the current state of the registry gets saved to the disk.

## What's inside?
* Windows Registry has folder-looking "keys" and "values" inside those keys that contain numbers, text, and other data. 
* Hives - the Registry contains groups of keys and value like HKEY_CURRENT_USER and HKEY_LOCAL_MACHINE. We call these hives because one of the original Windows NT developers hated bees! 
* The Hives are: HKEY_CLASSES_ROOT, HKEY_CURRENT_USER, HKEY_LOCAL_MACHINE, HKEY_USERS, HKEY_CURRENT_CONFIG
* Remember not every program stores all of its settings in the Windows Registry. Developers have a choice to use the registry for every setting, just a few or none. Some programs store all of their settings in configuration files (Application Data folder). 

## Why mess with it?
* If we are wanting to configure options that aren't normally exposed in Windows
* Some things can only be accomplished by hacking the registry, while other settings are in Group Policy for Pro versions of Windows. 
* Won't find much just digging through randomly, so it's helpful to check out some guides to help tell you what settings to change. 
* Hacking the registry can be risky unless you know what you are doing. Backup the registry before making any major edits as a precaution. 

## Cool, how do we do it?
* Open the Registry editor application: Windows + R and type "regedit" 
* Another way to access is to type "regedit.exe into the Start menu search.
* Use the left pane to navigate to whatever key we want to modify.
* A useful trick: copy/paste an address into the Registry Editor's address bar and hit enter.
* To change a value, just double click it in the right pane and enter a new value. 
* Right click in the right pane if we need to create a new value.
* When done, sometimes it's required to reboot the system in order for the change to take effect.
* Can also download and run .reg files (but only from trusted sources!)
* Or we can make our own registry hack files! [Here's a link](https://www.howtogeek.com/167579/how-to-make-your-own-windows-registry-hacks/) on how to do that.

## Let's get hacking!
Cool registry hacks by How-To Geek:
* Display a Message at Sign In: You can make Windows always show a message whenever someone signs into your PC.
* Enable Windows Defender’s Secret Crapware Blocker: On Windows 10, Windows Defender automatically scans for malware in the background. It can protect you from “potentially unwanted programs” (PUPs) too if you change a registry setting.
* Clean Up Your Messy Context Menu: You can manually remove entries from the cluttered context menu on your desktop or in the file manager via the registry.
* Add Any Application to Your Desktop’s Context Menu: You can add any application to your desktop’s context menu. Right-click your desktop and select the entry to launch it quickly.
* Add “Open With Notepad” to the Context Menu for All Files: If you regularly find yourself looking at various types of text files in Notepad, add an “Open With Notepad” option to every file to make this faster.
* Stop Other User Accounts From Shutting Down Your PC: You can prevent specific user accounts on your PC from shutting it down by applying this registry hack.
* Block User Accounts From Running Specific Apps: Using the registry, you can prevent other Windows user accounts from running specific applications on your system.

Source: https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/


***
Additional resource to learn about the Windows Event Log:

How to use the Windows Event Log: https://www.faqforge.com/windows/windows-10/what-is-event-viewer-and-how-to-use-it-in-windows-10/




