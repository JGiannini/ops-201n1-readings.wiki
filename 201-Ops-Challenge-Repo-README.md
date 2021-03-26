### What is this repo all about?
The 201 Ops Challenge repo is all about learning the fundamentals of programming and utilizing various system commands to manipulate and output important system processes and information. The scripts in this repo utilize PowerShell, Batch, and Bash languages. The process of writing the scripts helped teach me about important programming concepts such as variables, for and while loops, functions, methods, arrays, if/else logic and conditional operators, getting and storing user input to build interactive programs, and some of the major differences between object-oriented and functional programming.    

Some highlights include:  
* PowerShell scripts:

    * Output all events from system event log within a certain time period, manipulate the results by only showing events with specific IDs or the 20 most recent
    * Enable remote management from PowerShell (PSR-Remote)
    * Get system processes and order by PID, CPU consumption
    * Open applications and close them by name or Process ID
    * Output ipconfig data to a text file, then search and report specific data from the report such as the IPv4 address


* Batch script:

    * Automate recursive copy process, and execute it every day at a certain time plus generate a log file for the event


* Bash script:

    * Output system information (about specific components)
    * Output log in history of users (last -“l”)
    * Use grep to filter out irrelevant information from the output
    * Output all listening ports and filter by open or closed status
    * Create directories, put them in an array and reference the array to create a new file in each directory
    * Get domain from user, display information about the typed domain using commands like dig, nslookup, host, ping, and whois
    * Display all running process, get PID from user, then kill the process with the provided PID

### Why are you learning these skills?
Gaining functional fluency in programming opens up a lot of great opportunities and makes me a more effective IT professional. I will also be able to automate processes to save companies time and money. From a security perspective, understanding programming fundamentals makes it easier to be able to troubleshoot scripts and search for malicious activity. Completing these challenges also helped me feel more confident with the command line and how to use Git and GitHub to create branches, checkout code, and add, commit, and push content to repos for effective collaboration.  
 
### What was your favorite Ops Challenge assignment and why?
I had the most fun with Ops Challenge 5. This one tasked us with creating a script that could output all running system processes and kill any process by PID. I took it a step further and built out an interactive menu so the user could view all processes, kill a process, view a log of killed processes, clear the kill log, and exit the program. I got the chance to play with while loops, boolean logic, if else statements, outputting data to text files, clearing the files, and reading and storing user input in order to make an interactive user experience. I named the script "Process Chomper" and even output a little ASCII alligator when the user exits the program.

### How can these examples of shell scripting be applied to the workplace?
Fun aside, just about every script in this repo can be applied to the workplace. Many of them help automate repetitive tasks to help save time, and time is $$$. Some scripts enable powerful processes like remote management, while others log and then search through and output specific information. Other scripts automate the backup process to reduce the need for users manually copying over files to a secondary drive.   

### What scripts would you continue to improve if you had the time?
Just about all of them. I never believe anything is ever finished or perfect the first time around.  
 
### What aspect of your shell scripting skillset do you hope to improve next?
I want to make sure I not only write scripts that work, but ones that are optimized to use the least amount of code possible and execute quickly. I know there are opportunities to improve this skill and that programming is a lot more than just writing something that works. Good programs are ruthlessly efficient and easy for others to come in and understand how they function. Good commenting practice is also key and I could always continue getting better at this.   
