### Setup
Deliverable 1.  Observe and repeat the following interaction between kali and your win10 system (substitute your IP addresses).  Provide screenshot(s) similar to the one below that show:
* On the new win10 box, run `ipconfig` in cmd to find the IP address. Then, run `ifconfig` in the terminal on Kali to get its IP address.  
* Open a new Wireshark capture on Kali on interface eth0. Use the filter `ip.addr == 10.0.17.XXX`
* Ping Kali on Windows with `ping 10.0.17.XXX -n 1`
* On Kali, run
```
$ ping 10.0.17.133 -c 1
$ sudo nmap 10.0.17.133 -p 9999 
```
Record results
***
Deliverable 2.  Figure out how to enable Remote Desktop Services on your windows 10 system using the gui, powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system.  Show the nmap command and results similar to the one below.(make sure to document this in your tech journal)
* Enable Remote Desktop Services on win10 by executing the following within Powershell (run as administrator:)
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```
* After enabling remote desktop access, go to terminal in Kali and run the NMAP scan with `sudo nmap 10.0.17.XXX (insert rdp tcp port here)`
* Post screenshot
***
### Installing Remmina
Install remmina in Kali as such:
```
sudo apt-get update
sudo apt-get install remmina
```
* Use the search bar in the top left to navigate to Remmina & open it
* Enter the IP of the win10 box
* Login with credentials of the Windows machine (no domain)
Deliverable 3. Provide a screenshot 
***
### Nmap Version Detection
Nmap can go the extra mile and attempt to get specific version information on a system.  Let's try a couple techniques against the RDP port.
* In terminal, execute `sudo nmap 10.0.17.XXX -sV -p XXXX`
Deliverable 4.  Add the -sV flag to your previous nmap scan against rdp on windows 10 and provide a screenshot  (include your nmap command).  You will note a bit more verbiage than seen without the flag.
***
Deliverable 5.  Replace -sV with -A to attempt to derive more information on the host and exposed service.  Provide a screenshot similar to the one below.  You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.
'sudo nmap 10.0.17.XXX -A -p XXXX'
***
Deliverable 6.  Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.  Provide a screenshot showing your command and output.
`sudo nmap 10.0.17.XXX -p 1-6000`

### More Open Ports
***
Go into the GUI on win10. Navigate to Network and Sharing Center > Advanced sharing settings
* Turn on Network Discovery with automatic setup of network devices
* Turn on File and Printer Sharing
* In Windows CMD, execute `netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=Yes` as administrator
* Rescan the ports once again in Kali sudo nmap 10.0.17.XXX -p 1-6000`
Deliverable 7:  Provide a screenshot similar to the one below that shows your command and results.  You will note that 3 new ports have been exposed.
***
Deliverable 8. Figure out how to run a version scan against only the ports exposed above.  Provide a screenshot showing your nmap command and the output similar to the one below.
* Run `sudo nmap 10.0.17.XXX -sV -p 135,139,445,3389` in terminal on Kali
***
Deliverable  9.  Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan.  Provide a screenshot showing your command and output similar to the one below.  You will notice we have smb and netbios related information.
* In Kali, `sudo nmap 10.0.17.XXX -A -p 135,139,445,3389`
***
Deliverable 10.  Create or extend an existing  wiki content page for nmap that details all the flags and techniques you used here.  This page should be a valuable reference for nmap scanning for you as we move through the course.  Spend some time on this, make sure your commands and techniques are well documented and formatted.  Provide a link to your nmap entry.
* You're on that wiki content page