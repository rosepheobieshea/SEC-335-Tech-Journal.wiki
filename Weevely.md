# Overview
Weevely is a utility that allows you to create a secured PHP webshell on a target machine. Weevely is unique as it encrypts it's connection providing much more stealthiness than a typical webshell. This allows you to circumvent IDS systems which may have alerts set to detect actions like dumping /etc/passwd over plain HTTP.

# Configuration
Out of the box Weevely probably won't work due to some of it's dependencies being broken or missing. Follow [this](https://medium.com/@hackmyth24/fixing-weevely-on-kali-linux-python-3-13-complete-guide-d3c76ddd476d) guide to fix them. \
After you have it running you will need to generate an agent to eventually copy to the target machine. 
```
python weevely-fixed generate <password> <path to save configuration>
```
Note that your path will have to end with the actual file name of the agent you want to create, a bit like how generating SSH keys works. You also must append the `.php` extension to the file name so it actually works. \
<img width="595" height="68" alt="image" src="https://github.com/user-attachments/assets/511758bd-c43e-42ce-bcd0-20c0df236d25" /> \
Now that you have your agent generated, you will need to copy it over to your target device's webserver root directory, in my case `/var/www/html/upload/`. You can use whatever method is easiest to copy it over - I used scp since I already found the ssh login credentials for the target machine.

# Usage
You will need to provide Weevely with a complete address to your webshell along with your password.
```
weevely-fixed <target address> <password>
```
In my case it looked like this: \
<img width="697" height="179" alt="image" src="https://github.com/user-attachments/assets/3b36ef99-ba68-4d84-83d0-dbde3aee8afe" /> \
If you are getting 404 errors every time you try to run a command first make sure you spelled everything right (you'd be surprised how long that took me to figure out). Also, ensure you're providing the complete path to your webshell from the webserver's perspective. 