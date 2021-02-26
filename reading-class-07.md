# OS Upgrade and Remote Access
## Should you learn PowerShell?
### What is PowerShell?
* PowerShell isn't a character from Teenage Mutant Ninja Turtles. It's a command line _shell_ (computer program that exposes an operating system's services) interface that empowers admins to handle computer management tasks all from the command line. 
* It's also a powerful scripting language built on .NET that can help automate administrative tasks and configuration management.
* These tasks are executed by _cmdlets_ that can perform just about anything from evaluating the size of a file to spinning up hundreds of cloud servers. 

### How does it compare to other languages?
* Languages like JS, Java, Python C#, and Ruby are generally used to _create something_ (web apps, websites, games, mobile apps, etc). 
* PowerShell, on the other hand, is an interpreted language with a focus on _doing things_, usually within the context of managing a technology environment. 
* Good example: A developer might develop an application in C#, while an engineer might deploy and manage the application on a fleet of servers or cloud technology using PowerShell. 

### Who uses what?
* Languages mentioned above for creating apps and games are usually created by developers (full stack and front end, web, software, and application). 
* PowerShell is usually utilized by folks with titles like system administrator, network administrator, and other operational engineers (systems, site reliability, cloud and system architects).

### Compare and Contrast
* Systems and network admins and engineers usually choose an operating system like Windows or Linux to build their expertise in. Those on team Linux will usually work with Bash and Python, whereas Windows users will go PowerShell and C#. But keep in mind the boundaries are blurry, especially with Bash being available on Windows now and PowerShell being available on Linux. 
* Bash combines a scripting language plus a host of native Linux tools to automate and manage Linux devices. Whereas PowerShell is a complete scripting environment that can share complex data and pass entire data objects structures between commands. 
* Biggest difference is Bash works with strings and PowerShell works with objects. Have to decide which you prefer working with more. There are pros and cons with each. Keep in mind a Bash + Python mix more closely resembles PowerShell, but PowerShell on its own can't quite match Python in terms of capabilities. 
* Bash is the gold standard for most Linux users and PowerShell for Windows. Both continuously evolve over time are are becoming better at managing either operating system. 

### Why learn PowerShell?
* It's a powerful language that can do great things for your career. While your coworkers do things manually, you can accomplish similar tasks in less time through automation with PowerShell. We are talkings weeks vs minutes. 
* Manual steps are also error prone. PowerShell can be used to test outcomes and ensure accuracy. 
* Bottom line, if you're not learning it, you'll be left behind. 
 
## Who needs malware when most hackers just PowerShell through boxes now?
* Fact: a company's internal network is now more likely to be ransacked by automated scripts than a piece of malware.
* Most of these attackers are utilizing PowerShell scripts to execute their attacks without touching file systems. 
* Why does this matter? Because admins can't just rely on detecting malicious executable files and other similar data on hard drives or storage in order to identify cyber intrusions. 

### How does it work?
* The attacker needs to start by getting the ability to run malicious commands
* Next, the attack itself runs completely in memory using PowerShell. The hacker doesn't have to direct the user or machine to download, save, or execute anything. 
* In other word, the attacker skips the file system altogether and injects malicious code directly into memory making it harder to detect. 
* Databases and storage buckets that are left exposed to the public-facing internet accounted for the majority of these attacks. Misconfigurations can also lead to attacks when stuff like passwords and email addresses are used to login to other accounts on other services. This really shows the importance of good digital security measures and preventing public access to databases. 
* Social engineering is also just as effective. IBM found that 29% of the attacks it analyzed were phishing attacks and most were directed at specific employees. 
* Really shows you can have the best security measures in the world, but end of the day a spoofed email request from a CEO asking about a wire transfer still fools people. Nothing is 100% secure when people are involved.   

## What is a PowerShell attack?
* These attacks are called _Living off the Land_ and it refers to attacks that utilize common tools within the victim's network. The attacks use the software, applications, cloud services, or authorized protocols that you typically trust. 
* The attacks allow hackers to conduct their attacks in plain sight. What looks like normal everyday end point activity can easily be an advanced attacks moving through your company's systems. 
* Even worse, they're relatively easy to conduct but super hard to detect.
* PowerShell is one of the most commonly used tools to conduct these sneaky attacks. Malicious PowerShell usage has grown by more than 600% over the course of just 6 months in 2018 alone.

### How does a typical PowerShell attack operate?
* Email to someone with a Microsoft Word attachment pretending to be a bill or an invoice
* When opened, the victim is asked to enable macros before opening the document, which most people just ignore and never think about. But then! The macro is used to execute a PowerShell script that can download a malicious payload or steal credentials to spread itself across a network.   

***
**Sources:**

Should You Learn PowerShell? - [https://techthoughts.info/ps1-should-you-learn-powershell/](https://techthoughts.info/ps1-should-you-learn-powershell/)

Who Needs Malware? - [https://techthoughts.info/ps1-should-you-learn-powershell/](https://techthoughts.info/ps1-should-you-learn-powershell/)

What is a PowerShell Attack? - [https://www.youtube.com/watch?v=fe5Mbszdu9M](https://www.youtube.com/watch?v=fe5Mbszdu9M)

***
**More Resources:**

Microsoft Documentation: What is PowerShell? - [https://docs.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7](https://docs.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7)

Microsoft Documentation: Getting Started with PowerShell - [https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-7](https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-7)

Quick Reference - PowerShell Variables and Operators - [https://ss64.com/ps/syntax-variables.html](https://ss64.com/ps/syntax-variables.html)