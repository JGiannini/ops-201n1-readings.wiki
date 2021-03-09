# Imaging, Backup, and Recovery
## Veeam Backup
* Veeam is a free tool for backing up virtual machines (VMs).

## What can it do?
* Create an on the fly backup of a currently running VM - this lets you easily copy a backup to another host without having to power off the original VM
* Offers recovery of an entire VM, gues OS files and individual applications
* Easy, quick migration - migrate an entire live VM between hosts or datastores with no downtime and without things like clusters, or shared storage.

## VeeamZIP
* Create backups of any running virtual machines.
* Just choose the VM to backup and where the backup file should go, easy! 
* The backup file is compressed to save space, uses about half as much space as the running VM
* Use cases: need to update a VM, need to archive a VM, need to copy a VM to a remote host or test lab

## Veeam Backup (Free)
* Gives us some nice data recovery options.
* Use cases: restoring VM files, restoring an entire VM, restoring VM disks (if a disk gets corrupted), restoring guest OS files (restore files without having to extract the entire virtual disk image from the backup), and restoring Microsoft Exchange and SharePoint items. 

## Migration
* Move live VMs across different hosts or datastores without requiring clusters, or shared storage.

## Additional awesome features
* Native tape support for archived or offsite backups. Datacenters still use tapes, so this is actually an important feature.
* Enhanced backup and recovery support for VMware vCloud Director, so you can restore VMs and vApps easily via the Cloud.
* SharePoint and Exchange features - search for individual items inside backups of SharePoint or Exchange VMs, recover without agents, send restored items as emails to specific users. Why is this important? Because you can recover stuff without needing to pull the whole VM image into production storage, so you get to save on space and time = $$.
* Parallel processing - handles several virtual disks all at one time inside a single VM, which improves overall performance. Faster = less time snapshots exist, which reduces the time it takes to merge a snapshot with a VM after backup is done. Also reduces the workload on storage resources!
* Ignores empty blocks - automatically skips empty blocks, saving on storage capacity
* Hardware-accelerated compression - sounds fancy, but it just means it uses a smarter compression algorithm that can reduce the workload on backup proxies and reduce server usage up to 10 times vs. other methods.
* What's a backup proxy? It's a middle man between the backup server and other components of the backup infrastructure. While the backup server handles tasks, the proxy processes jobs and delivers backup traffic.

Source: https://www.veeam.com/blog/how-to-get-started-with-veeam-backup-free-edition.html 
 