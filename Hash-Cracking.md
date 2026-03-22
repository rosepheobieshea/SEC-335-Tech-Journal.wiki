# Lets get cracking
Hash cracking applies to a lot of things, of particular interest to us is Linux passwords. Linux user account information is split between two file in modern distrobutions - `/etc/passwd` and `/etc/shadow`. `/etc/passwd` is readable by all users on the system and contains information like username, group, home folder, and shell. `/etc/shadow` contains the hashed encrypted password of the user along with information about when the password was last changed and expiration date. In order to make these two files useful for cracking passwords, we need to combine them.
 
# Unshadowed
We need to use the utility unshadow to combine the two files. In this example I've outputted the contents of the two files to etc_passwd.txt and etc_shadow.txt. \
<img width="684" height="106" alt="image" src="https://github.com/user-attachments/assets/41cc7f19-aadc-4970-a8e7-de0e6c88c372" /> \
If we look at the output, it should look something like this: \
<img width="1392" height="97" alt="image" src="https://github.com/user-attachments/assets/f13a41da-5006-4196-9be3-33ab97584203" /> \ 
Now that we have this file, we can feed to our cracking utility.

# John
John is a utility which can crack hashes by running them against a pre-defined wordlist. Here is an example of it's usage: \
<img width="591" height="45" alt="image" src="https://github.com/user-attachments/assets/098de24d-bc4b-4f01-a29a-debe8b4c6f31" /> \
John does have limited granularity and also puts files in places without you asking, so the next tool is preferred. 

# HashCat
HashCat is an advanced hash cracking tool (or password *recovery* tool as they call it). \
## Options
`-m` - Hash type or method. See [manual page](https://hashcat.net/wiki/doku.php?id=hashcat) for more details \
`-o` - Output file \
`-a` - Attack mode, specifiys which method to use when atempting to crack passwords. Most relvant options include: 
* 0 - Dictionary attack, uses pre-defined wordlist to crack passwords
* 3 - Brute force attack. More information can be found [here](https://hashcat.net/wiki/doku.php?id=hashcat) \
`-O` - Optimized kernel mode. Speeds things up for certain types of attacks.
## Example usage:
<img width="597" height="47" alt="image" src="https://github.com/user-attachments/assets/15b16fbf-2f76-49ae-8ec6-43974f64c09c" />
