**Passive Reconnaissance - What is it?** \
This technique is for gathering as much information about your target as quickly and easily as possible. As the attacker, you aren't breaking into anything yet - just gathering assets and information which is publicly available, even if it is a bit hidden. Using this gathered information you can analyze it and spot potential points of entry.  \
\
**Useful tools include:** 
* theHarvester
  * Identify all websites associated with a specific domain. For example the site "apple.com" is publicly visible, but there may be other sites associated with that domain which are not indexed by a typical search engine. 

* Netcraft.com
  * Provides you all sorts of information about a site which may be difficult to find otherwise. You can see things like a site's first-seen date, hosting company, IP address, domain registrar, and so on. 

* Metagoofil
  * Will scrape and download all publicly accessible documents from a domain for you. You might find some juicy stuff with just this, but you can also inspect the metadata with something like Exiftool to gather even more information on the organization you're working on.
  * *Note:* Since Google has become a lot more wary about site scraping recently, it is likely that Metagoofil will not work for you anymore. You can always replace it with some good ol' fashioned elbow grease and cleverly crafted search terms though.
* Search engine search manipulation
  * exploit-db - https://www.exploit-db.com/google-hacking-database
  * pwr-searching - https://www.codespaces.com/power-searching-with-google.html

