Deliverable 1.  Observe and repeat the following interaction between kali and your win10 system (substitute your IP addresses).  Provide screenshot(s) similar to the one below that show:
***
Deliverable 2.  Figure out how to enable Remote Desktop Services on your windows 10 system using the gui, powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system.  Show the nmap command and results similar to the one below.(make sure to document this in your tech journal)
***
Deliverable 3.  On Kali, make sure remmina is installed and figure out how to initiate an RDP session to your windows box.  Provide a screenshot similar to the one below.
***
Deliverable 4.  Add the -sV flag to your previous nmap scan against rdp on windows 10 and provide a screenshot similar to the one below (include your nmap command).  You will note a bit more verbiage than seen without the flag.
***
Deliverable 5.  Replace -sV with -A to attempt to derive more information on the host and exposed service.  Provide a screenshot similar to the one below.  You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.
***
Deliverable 6.  Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.  Provide a screenshot showing your command and output.
***
Deliverable 7, Rescan ports 1-6000.  Provide a screenshot similar to the one below that shows your command and results.  You will note that 3 new ports have been exposed.
***
Deliverable 8. Figure out how to run a version scan against only the ports exposed above.  Provide a screenshot showing your nmap command and the output similar to the one below.
***
Deliverable  9.  Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan.  Provide a screenshot showing your command and output similar to the one below.  You will notice we have smb and netbios related information.
***
Deliverable 10.  Create or extend an existing  wiki content page for nmap that details all the flags and techniques you used here.  This page should be a valuable reference for nmap scanning for you as we move through the course.  Spend some time on this, make sure your commands and techniques are well documented and formatted.  Provide a link to your nmap entry.
***
