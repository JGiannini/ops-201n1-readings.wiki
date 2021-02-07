# How to Use System Restore in Windows

**What is it?**

* Windows System Restore lets us revert to a previous software, registry, and driver configuration. We call this a _Restore Point_.
* A _Restore Point_ undoes the last major change to Windows, taking it back to the state it was in before the restore point was created.
* Since many Windows problems involve issues with either software, the registry, or driver config, using Windows System Restore is a good tool to utilize early on in the troubleshooting process.

**How to use it**
* Control Panel > System and Security > System > System Protection > System Properties > System Restore > Restore System Files and Settings then hit Next
* Choose restore point we want to use. _Note: To see older restore points, check the **Show More Restore Points** checkbox_
* Choose **Scan for Affected Programs** if we want to see which programs, drivers, or other parts of Windows the System Restore impacts. This could be useful for troubleshooting!
* Close anything that might be running and don't turn off or restart the machine during the restore process
* After it is done and finished restarting, just sign back in and should see a window letting us know the System Restore is complete

**What next?**
* Check to make sure the issue we were trying to fix is actually fixed
* **If not** then we can try restoring again from an older restore point or continue troubleshooting...
* If the System Restore ended up causing an issue, we can undo it (unless it was done while in Safe Mode). To do this, just go back into the System Restore properties and choose _Undo System Restore_.

**More about System Restore & Restore Points**
* Windows System Restore does not affect non-system files like documents, music, video, emails.
* If we do want to restore or "undelete" any non-system files, we should try a [file recovery program](https://www.lifewire.com/free-data-recovery-software-tools-2622893) instead
* We don't have to always create restore points manually either. As long as it is enabled and working, Windows and other programs should regularly create restore points during important moments like just prior to a patch being applied or before a new program is installed. 
* We can also start System Restore in any version of Windows by executing rstrui.exe, which might be helpful if we need to run it from Safe Mode or another limited-access situation. [Here's a link](https://www.lifewire.com/how-to-start-system-restore-from-the-command-prompt-2624522) for how to do this.

Reference: https://www.lifewire.com/how-to-use-system-restore-in-windows-2626131 


