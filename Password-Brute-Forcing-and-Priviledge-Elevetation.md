# Early Reconnaissance
Once we have identified a potential target, we need to preform some basic reconnaissance to determine what OS it is using and what services are running on it. Nmap is a useful tool for this. \
<img width="621" height="685" alt="{C7AD59BB-76E0-4274-B155-A83EAEBD2439}" src="https://github.com/user-attachments/assets/6d895544-a35d-4387-94de-365c94a5bda1" /> \
Using the command: `sudo nmap -A --top-ports 100 10.0.5.28` I scanned the top 100 most commonly used ports for my target. This scan immediately revealed three vulnerabilities, that ssh was enabled, that there was a very out of date version of Apache running, and that the operating system (CentOS) was using a very old kernel version. There are several well-documented vulnerabilities associated with such old versions of Apache and the Linux kernel.

# Attack 1 - HTTP ShellShock
After my research into Apache vulnerabilities, I decided to use an attack called HTTP Shellshock. It is possible to force BASH to execute arbitrary commands added to the end of function definitions stored as environmental variables in the shell, due to a glitch in the way BASH parses the environmental variables. Further, this attack can be carried out against remote systems if they are running an Apache webserver. Apache uses something called a Common Gateway Request which allows for the server to pass certain information to the shell of the host operating system, in many cases BASH. In a Shellshock attack the goal is to get the Apache web server to pass a malicious environmental variable to the shell through the CGI to enable remote code execution. \
Here, we can easily generate a report to see if it is vulnerable to this attack with the nmap script `http-shellshock`. \
<img width="856" height="413" alt="{C2209A7B-3721-4B7E-931E-8C773C7E70E2}" src="https://github.com/user-attachments/assets/a7028204-d4f4-4252-90af-c9f971d2bf7b" /> 

Now that we know the sever is vulnerable to the HTTP Shellshock attack, we can proceed with a command similar to this: \
<img width="852" height="64" alt="{E5DE25EB-923A-40EC-9B5F-2342D0A5ED2B}" src="https://github.com/user-attachments/assets/a0e7040c-b448-4b5a-bf50-8fd8f08e274f" /> \
Here we are using curl to initiate the web request to the server, then we use `() { ;: }; echo; echo;` as the junk function and environmental variable to allow us to initiate our commands `/bin/cat /etc/redhat-release`. Because we aren't really in a normal shell environment, we have to provide the full path to each of the applications/commands we are using. Finally, we specify the target and direct our request through the CGI module with `http://10.0.5.28/cgi-bin/status`. \
We can even list out the contents of /etc/passwd \
<img width="854" height="539" alt="{5CDE71BB-D428-4490-B645-977AAB3489B6}" src="https://github.com/user-attachments/assets/e4a8d436-62b3-4791-9756-f8caf39b34c9" /> \
This gives a clue for our next step in penetration

# Attack 2 - Credential Escalation 
For this next part we are going to assume our target user is pretty dumb and used their own name as part of their password. After unzipping `/usr/share/wordlists/rockyou.txt.gz` grep for "sam" and pass it into a new file. We are going to use this smaller list of potential passwords in our brute force attack. \
<img width="863" height="127" alt="{65AB9953-E6B2-4265-B97A-9E8C875205C8}" src="https://github.com/user-attachments/assets/31526a7e-5192-47c0-8f5c-2197614854b8" /> \
We can pass this smaller list of potential passwords into hydra and test which one may work. As you can see from the screenshot we found the correct one and can now ssh in. \
Once in we can follow the guide at [this](https://drive.google.com/file/d/1rL563a9SiLq6sJI33svS3hU2GoTGaoh4/view?usp=sharing) link to create our root privileges account and do as we please.

# Reflection
This lab was super cool, and I didn't have any major issues with it. I did some research on how HTTP Shellshock attacks work, but I would definitely like to look into it farther in the future. I have a pretty good high-level understanding of it, but I'm still not super confident about the certain details. Similarly, I want to do some research on how we were able to create a new root account and how that exploit worked on the back-end. 