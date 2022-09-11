## One Host, One Port
* Open Kali box in vcenter.cyber.local or CRD
* Open a new Wireshark session, and capture on the `wg0` interface. Type `tcp port 80` in the filter bar
* In terminal, execute `bash -c "echo >/dev/tcp/10.0.5.21/80"`
Deliverable 1: Submit screenshot of Wireshark capture

***
## Multi-host & Multi-port
* Create a txt file with the hosts to be scanned. I used nano to do this. Do the same with the ports to be scanned, in another txt file.
```
$ cat mytargets.txt
10.0.5.20
10.0.5.22

$ cat mytcpports.txt
22
80

443
8080
139
445
3389
```
The portscanner bash script I wrote can be found [here](https://github.com/LilPest0/SYS-335-Tech-Journal/blob/main/Week%202/portscanner.sh)
* Execute the bash script to scan the ports with `./portscanner.sh mytargets.txt mytcpports.txt`
NOTE: I had to run a few commands in order to make bash scripts executable. Do these and everything should be happy:
```
$ chmod u+x portscanner.sh
$ chmod 744 portscanner.sh
```
Deliverable 2: Execute script and provide a screenshot
***
Deliverable 3: So, you notice we target the file /dev/tcp/thehostip/thetcpport. Can you find this file in kali? Break out our friend google and see if you can find out what is going on. Briefly explain what you discover.
* This file is used to make bash open a TCP connection to host:port. You can use this to listen on a TCP port, or many other uses.
***
## NMAP
* Start a new wireshark session on wg0 and run a scan against 10.0.5.31
* In terminal, run `sudo nmap 10.0.5.31`
* Deliverable 4: Screenshot nmap output
***
* Deliverable 5: find another open port, create the appropriate display filter and submit a screenshot similar to the example (but with another port).
I ran a scan on port 443 and submitted that
***
* Deliverable 6. Describe the difference in the two wireshark captures
* When using sudo, the command executes and begins by sending an echo (ping) request using ICMP. Without sudo, it goes right to SYN/ACK using TCP, and no ICMP is involved.\
***
Deliverable 7:
Add the -Pn flag and provide a wireshark display. With no display filter, you should have a total of 3 packets and evidence of a simple SYN scan similar to the one below.
* Start a new wireshark capture with no filters
* In terminal, run `sudo nmap -Pn 10.0.5.31 -p 3389`
