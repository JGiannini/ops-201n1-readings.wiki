# Cloud Virtualization with AWS
## Importance of Virtualization in the Amazon EC2 Cloud
### What is Virtualization?
* Creating a virtual version of something instead of a physical one. This process lets companies like Amazon run different types of virtual machines of all different sizes on top of physical hardware.
* Popularized in late 90s with VMWare, which allowed anyone to virtualize a traditional computer and all its resources.
* This eventually expanded to include network, storage, data devices and applications too

### Virtualization and Amazon IaaS Cloud Service Model
* Amazon IaaS delivers virtualized computer infrastructure in the form of service. A good example is Amazon Elastic Compute Cloud (EC2).
* EC2 is an IaaS service that provides virtual servers based on the Xen hypervisor
* Amazon Machine Image (AMI) is also an important part of the virtualization process. AMI creates on-demand virtual machines within EC2. Kind of like VirtualBox for our lab system?

### More on EC2
* Most popular service offered in AWS, makes it easy to obtain virtual servers quickly and inexpensively
* Lets users create, launch, and terminate instances as needed from a web UI
* Traditionally, acquiring physical servers could be a time consuming and expensive process (weeks to months of research on hardware needed, purchase it, rack and stack, then maintain)
* Pay only for what you use. When done, you stop the instance and you stop paying
* Automatic scaling increases or decreases instances running so you can meet usage demands without manual intervention! Pretty cool. 
* EC2 offers lots of instances: small and economical for low volume applications, all the way up to cluster computer instances designed for cloud based super computing. 
* The instances are optimized for compute, memory, storage, and GPU depending on what is needed
* Security - Instances are located in a Virtual Private Cloud (VPC), which is a logically isolated network you can control.
* VPC gives you a lot of different tools you can use to control who can access instances 

Resources:
* https://www.joe0.com/2017/06/11/importance-of-virtualization-in-the-amazon-ec2-cloud/
* https://www.aws.training/Details/eLearning?id=29700
* https://www.dummies.com/wp-content/uploads/Privileged-Access-Cloud-Security-For-Dummies-Thycotic-Special-Edition.pdf
