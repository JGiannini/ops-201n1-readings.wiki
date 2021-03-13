# Data Restoration, Startup Repair, and Secure Disposal
## SSD Data Recovery Best Practices
### Solid State Drives Pros
* SSD offers some benefits over hard disk drives (HDDs)
* Biggest advantage is SSD uses nonvolatile memory chips to improve performance and load speed.
* There aren't any mechanical arms or parts that can break either, so there's less chance of damaging the drive or interrupting the data read/write process. 
* SSDs also consume less energy than HDDs and come in smaller sizes. Great for laptops and mobile devices!

### Solid State Drives Cons
* Keep in mind, SSDs are not foolproof. Their longevity isn't any better than an HDD. 
* They're still just as susceptible to memory deterioration and physical faults. 
* Flash memory wears out given enough time and the controller chips can experience electrical issues. 

### How tell if SSD is failing
* Failures are hard to spot off the bat. Unlike their HDD counterparts, SSDs are silent so you can't hear whirring, clicking, or humming noises when they are degrading. They pretty much just stop functioning without a lot of obvious warning.
* There are some pro tip warning signs to keep an eye out for though:
* Bad Blocks: storage segments that are corrupted or damaged and hinder data storage and retrieval. Symptoms include: Failure when saving, reading, or moving files around. Also, active applications might be slow or crash a lot. 

### What to do if you suspect the SSD is failing?
* Pray (just kidding)
* Best thing to do is to run software that searches for any physical defects. If it finds problems, then back up essential files and replace the SSD. 
* Software tools are: File system repair, Disc Utility (Mac), or fsck (Linux)
* Crashing: If the system crashes when booting up but then seems to work fine after several reboots, the SSD is likely failing. So best to run software to gauge performance and health of the SSD in question, or reinstall the OS after clearing data on the partition set. 
* Read Only mode: Sometimes the SSD will only work in read only mode. This is definitely a good sign the drive is hosed. Back things up and replace.

### Okay, how do I fix the problem?
* Physical issues mean the drive needs to simply be replaced.
* Other causes like bad blocks, software issues, malware, outdated firmware don't mean certain doom and there are some techniques to help recover.
* Recovery options are: Formatting the drive and download the OS again, Power cycle the SSD, Idle boot menu, update SSD firmware, update drivers

### Best practices
* Data recovery can be complex and time consuming, so it is best to protect the SSD by doing the following:
* Use software to monitor SSD health and temperature
* Buy SSDs that come with SMART (Self monitoring, Analysis, and Reporting Technology)
* Always be backing up. Valuable data needs to be duplicated somewhere secure

## How to Erase a Hard Drive Using DBAN
### What is DBAN?
* Darik's Boot and Nuke is a free tool that completely erases all the files on a hard drive including the operating system itself.
* It has to run while the OS is not in use, so boot it from a burned disc or USB drive

### High level steps
* Download DBAN ISO file and burn to a bootable device
* Restart the system and boot into the DBAN disc or USB device
* Follow the steps VERY CAREFULLY. A wrong keystroke can permanently erase everything.
* Choose a data sanitization method: dod, dodshort, ops2, gutmann, prng, quick. Each one uses a slightly different process and some can take a lot longer to perform than others, like the Gutmann method. DBAN recommends going with dodshort. 
* Use interactive mode to choose the hard drive to wipe
* After the wipe is done, restart the machine and verify the hard drive has been erased. Once done, it's safe to remove the disc or device and then shut down the machine. 

Sources: 
* https://www.solarwindsmsp.com/blog/ssd-data-recovery-best-practices
* https://www.lifewire.com/how-to-erase-a-hard-drive-using-dban-2619148