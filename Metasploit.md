# Metasploit
Metasploit is a framework and database of know cracks for a wide array of systems and services. It provides a search engine for exploits and an enviroment to run them in. Operation will depend on which exploit is chosen.

# Usage
* ```msfconsole``` - Starts the metasploit console 
* ```search <search term for exploit>``` - Searches for a module based on keyword 
* ```use <path to module>``` - Loads module 
* ```options``` - displays options for module 
  * Depending on the module you may have to set values for certain options. As an example I'm using a phpmyadmin exploit module which requires I specify a host, username, and password. \
<img width="446" height="522" alt="image" src="https://github.com/user-attachments/assets/e0c0cc6f-2720-4549-a219-8d950be0624f" /> \
I'll set the values with the following syntax (some example values redacted): 
```shell
set PASSWORD = <target pw>
set RHOSTS = 10.0.5.28
set USERNAME = gandalf
```
* ```exploit``` - Runs the exploit
  *  From this point, options will depend on exploit used. Type "?" for help.

