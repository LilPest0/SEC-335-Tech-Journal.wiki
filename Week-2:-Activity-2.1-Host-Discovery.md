In this activity you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living off the land (LOFL) techniques" and then by adding tools to the mix.
## Bash - 1 Host 1 Port
* Open Wireshark in Kali. Enter `icmp` in the search bar. Initiate a capture on the wg0 interface.
* In terminal, `ping 10.0.5.21 -c 6`
### Deliverable 1: Screenshot of Wireshark capture
![image](https://user-images.githubusercontent.com/90120192/189788194-8db52104-802c-4a99-9038-3e26b7b06732.png)

***
Collaborate with your teammates from Module 1 to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.
* In terminal, execute `nano sweep.sh`
```
#!/bin/bash

for ip in $(seq 2 50); do 
    ping -c 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ";" &
done
```
* Execute `bash sweep.sh > sweep.txt`
### Deliverable 2: Screenshot command followed by `cat sweep.sh`
![image](https://user-images.githubusercontent.com/90120192/189788156-1580e5b2-d3a6-4edb-9795-0a5b4aadb0d3.png)
***
## Fping
Now, do the same thing with fping. Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts. You may need to throw out error messages. 
* In terminal, run the following command `sudo fping -s -a -g 10.0.5.1 10.0.5.50 -r 1 >> sweep2.txt`
* Initially, I tried `sudo fping -c 1 -g 10.0.5.2 10.0.5.50 | cut -d " " -f 1 >> sweep2.txt` but it wouldn't work, so I had to re-strategize 
### Deliverable 3: screenshot of fping commands and of cat sweep2.txt
![image](https://user-images.githubusercontent.com/90120192/189788118-a0f570ab-bdb2-46b3-a4a7-3eb5ff6400af.png)

***
## Nmap
* In Wireshark, capture on wg0
* In terminal, execute `nmap -sn 10.0.5.21'
### Deliverable 4: Wireshark Output
![image](https://user-images.githubusercontent.com/90120192/189788808-2daa9372-b414-495e-95c1-d848fca09eca.png)
### Deliverable 5:
Protocols used were TCP & ICMP. The destination ports used were 80, 443, and 48542. Fping offers more insight into a packet exchange than a standard ping request.
***
Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep.txt similarly to the code written for ping and fping.
* `sudo nmap -sn 10.0.5.2-50 | grep "report for" | cut -d " " -f 5 >> sweep3.txt`
### Deliverable 6: Take a screenshot that shows the execution and output.
![image](https://user-images.githubusercontent.com/90120192/189789861-026345d0-b526-4b7b-af15-fa6b693bb02c.png)
***