# Malware Remediation Tools and Techniques
## Signs of Infection
* Slower than normal system performance
* Pop-ups
* Crashing
* Security setting changes
* Increased Internet traffic
* Always consider malware even if you have an antivirus program installed!

## Steps to Remove Malware
### Step 1: Safe Mode
* Disconnect the system from the internet, and do not use it until ready to clean. Why? Helps prevent malware from spreading.
* Boot into Safe Mode (Start > Power > Shift + click Reboot > Troubleshooting > Advanced Options > Startup Settings). Only the bare minimum programs and services are loaded. Malware that is configured to kick in when the system boots up will likely be prevented from activating when using this mode. 
* If the system runs faster in Safe Mode it is a good sign the system is infected with malware.

### Step 2: Delete Temp Files
* Once in Safe Mode, run a virus scan and delete temporary files--this will increase the speed of the scan, free up space and possibly remove the malware.
* Type Disk Cleanup in the search bar

### Step 3: Download Malware Scanners and Double Scan
* Use a different scanner in addition to your antivirus scanner--your regular antivirus may have missed the malware. No program is 100%.
* Note: there only needs to be one real-time antivirus program, but you can have many on-demand scanners in order to run scans with multiple programs.
* Good scanners include: BitDefender, Kaspersky Virus Removal Tool, Malwarebytes, Microsoft's Malicious Software Removal Tool, Avast, and SuperAntiSpyware.
* If the scanner vanishes after it begins scanning, it's a sign there is a rootkit or other deep infection that can auto-kill scanners. Best to reinstall Windows after backing up files.
* Once malware is either gone or not detected, follow up with a full scan with your regular, real-time antivirus program.

### Step 4: Fix Web Browser
* Malware can infect and damage Windows system files and other settings. 
* Malware can also modify your web browser's homepafe to reinfect the PC, display ads, prevent browsing and/or just annoy you.
* Before launching a web browser, check the homepage and connection settings. 

### Step 5: Recover Files
* Can't remove the malware? Best to reinstall Windows.
* Before wiping, copy all files to an external USB drive. 
* Also back up device drivers with Double Driver - can't save installed programs, they have to be reinstalled from a disc or redownloaded.
* After back up, reinstall Windows from a disc or from an installation image or via your PC's factory restore option.

### Step 6: Keep it Clean
* Always have real-time antivirus running and keep it up to date
* Keep Windows Update turned on and let it download and install updates automatically
* Try OpenDNS to help block dangerous sites
* Can also run web browser in sandbox mode - check out Sandboxie

### Step 7: Double Check Accounts
* After malware removal, double check banking, email, and social media accounts. Changes passwords for everything because the malware may have gotten your passwords.
* Scan any automated backups of files to make sure the malware wasn't accidentally saved. If need be, delete old backups and reset to save new backups.

