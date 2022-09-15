## DNS Enumeration Using Bash
In lab 2.1 we used a technique to port scan using bash.  With a partner, revise your code to repeat this scan against 10.0.5.0/24, targeting the TCP port associated with DNS.  Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS. 
* `sudo nmap 10.0.5/24 -p 53`
### Deliverable 1: Provide a screenshot of your /24 port scan against 10.0.5.0/24 
![image](https://user-images.githubusercontent.com/90120192/189930210-86dccf4b-e4f5-4395-9a55-78edf3729877.png)

***
## Organizing Source Code
In addition to writing a lot of wiki content, we will be generating code.  Organize your source code repo by:  
* Cloning your repository on kali.  This is done via git pull.  
* Creating an organized directory structure for code as opposed to wiki content 
* Saving any code written in weeks 1 and 2 and 3 to this directory structure and authoring new content within your local repository.
* Add new content to your local repo (2,3)
* commit changes locally (4)
* push changes to your github based repo(5).  
* See your latest git submission on github (6)
### Deliverable 2: I used a one-liner to complete this task
`sudo nmap 10.0.5/24 -p 53`
https://github.com/LilPest0/SYS-335-Tech-Journal/blob/main/Week%203/portscanner2.txt
***
## DNS Reverse Lookup
Go ahead and ignore 10.0.5.2 (the firewall if it shows up in your scan) and settle in on the one other DNS server (10.0.5.22) that you've found.  We are going to attempt a zone transfer. This won't work because it is a secured DNS server.

### Deliverable 3.  Write a script that takes a network prefix and a specific dns server in which to perform a lookup.  Assume a /24 network. 
![image](https://user-images.githubusercontent.com/90120192/189945905-5aeef27c-c1cf-4ab1-9002-d38e81ea6198.png)

### Deliverable 4 Provide a screenshot similar to the one below that shows your directory structure and the source code of your dns resolver.
![image](https://user-images.githubusercontent.com/90120192/189946337-e9b7081d-7125-4399-b5b4-b27763fbda98.png)
https://github.com/LilPest0/SYS-335-Tech-Journal/blob/main/Week%203/dnsresolver.sh 
***
## Using Nmap
Find DNS servers with nmap
* skip host discovery
* use a grepable output to send results to dns-servers2.txt
* only scan for a single tcp port across 10.0.5.0/24
* only report "open" ports
* see if you can use a bash 1 or 2 liner to list the unique IP addresses that respond to DNS lookups.
* These can be done by executing nmap with the right parameters & flags:
`sudo nmap 10.0.5.0/24 -Pn -p 53 --open -oG dns-servers2.txt`
### Deliverable 5.  Use nmap to find your DNS servers
![image](https://user-images.githubusercontent.com/90120192/189959451-db060dd7-56e0-4d9b-b7b2-565cb2a54da3.png)
***
## Reverse lookup with Nmap
The following nmap command will use -sL (list targets) while specifying a dns server.  See if you can do some magic with grep and cut or awk to produce output similar to the one below.  Provide a screenshot showing your modified nmap run.  
* Note, you may have different hosts listed as our target environment changes and grows over time.
* Run the command `sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep ".org" | cut -d " " -f 5,6`
### Deliverable 6: Successful command execution
![image](https://user-images.githubusercontent.com/90120192/190455637-17dcebf1-1352-43b9-b2ba-8976e269c779.png)

***
## Zone Transfer
Refer to the following site:  https://digi.ninja/projects/zonetransferme.php.  The documentation is simply outstanding.

This security researcher has kindly set up a weak dns server that allows zone transfer.  We will use the following commands to see what a successful zone transfer looks like.
* In Kali terminal, run `dig @8.8.8.8 +short NS zonetransfer.me` to find the name servers
* Attempt the zone transfer with 
```
dig axfr @nsztm1.digi.ninji zonetransfer.me > zt.txt 
dig axfr @nsztm1.digi.ninji zonetransfer.me >> zt.txt
```
* `cat zt.txt | awk {'print $1"\t\t\t"5'} | grep -v ";"`
zt.txt should have some useful information, see what you can do to parse it in a manner that we have a hostname and associated ip address. 
### Deliverable 7: Screenshot
![image](https://user-images.githubusercontent.com/90120192/190456729-e9207727-58de-4276-a4b2-f37b9bb85c8e.png)
***
### Deliverable 8: link to shell scripts
https://github.com/LilPest0/SYS-335-Tech-Journal/tree/main/Week%203 




