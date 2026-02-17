# Hydra
Hydra is a password brute-forcing application.
* Note: run as sudo for most protocols including ssh and http(s)

# Options
`-l` - Login, can be one string or a text document list of users \
`-p` - Password, use a lower case switch to specify a string \
`-P` - Password, use an uppercase switch to specify a text password list
* About protocols: You must specify which protocol hydra is to use. For example if you are trying to brute-force a http website login you could use `http-get://10.0.5.21/admin` or `http-post://10.0.5.21/admin`

# Example Usage
`sudo hydra -l pippin.took -P pippin_mangled.txt 10.0.5.21 ssh`
