# rsmangler
Rsmangler is a tool that takes an existing wordlist and modifies it's entries to create slight variations. This is useful for generating password guesses for a brute-force attack. For example, if you know a password is likely to be something like "admin" rsmangler will generate a bunch of variations like "admim123", "Admin!", and "123admin". 
* Note: try to keep the wordlist you feed rsmangler initially as short as possible. The more words you have on your initial list, the longer it will take rsmangler to run and it will produce exponentially more potential passwords.

# Options
`-x` - Specify maximum word length \
`-m` - Specify minimum word length \
`-f` - Input file word list. Make sure each individual word is on a new line. \
`-o` - Output file \
* Note: make sure your input file has a blank line at the end of the file
* Note: rsmangler doesn't come with a built-in man page, use `--help` instead

# Example Usage
`rsmangler -x 12 -m 9 -f biblo_list.txt -o bilbo_mangled.txt`