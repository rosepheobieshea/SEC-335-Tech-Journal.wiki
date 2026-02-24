# Cewl
Is a website crawling program which creates custom word lists based on the content of those webpages. This is useful for identifying patterns and potential passwords on websites. 

# Options
`-d` - Depth, allows you to determine how many layers down in the website directory structure you want to for a scan. Default is 2 \
`-w` - Write to an output file \
`-v` - Verbose mode \
`-c` - Show count for each word found
`-n` - No words

# Example usage
`cewl -d 5 -v http://10.0.5.21/ -w output.txt`