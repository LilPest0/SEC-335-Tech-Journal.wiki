Figure out how to run nmap against 10.0.5.22 in such a way that both tcp/53 and udp/53 are checked.  Provide a screenshot of your command and output similar to the screenshot below. Using Wireshark, create a capture filter for port 53 in interface wg0 (remember this is not a display filter)
* In Kali, open terminal
* Open a Wireshark capture on wq0
* Enter `udp.port==53` in the Wireshark search bar
* Execute `sudo nmap -sT -sU 10.0.5.22 -p 53`
![image](https://user-images.githubusercontent.com/90120192/190836052-9a025b68-0152-47f2-92f4-733bd44a42c5.png)

### Deliverable 1: Provide a screenshot showing the traffic similar to the one below that shows your nslookup command and an indication the protocol is UDP.
![image](https://user-images.githubusercontent.com/90120192/190836210-1d61b854-38af-4b11-a83a-509ee1772843.png)

***
Figure out how to coax nslookup to use tcp and repeat the lookup, continuing to capture packets to tcp/udp 53.  The illustration is also a reminder of why UDP is so efficient.
* Begin a new Wireshark capture on wg0 with the filter `tcp.stream eq 0`
* In terminal, run `nslookup -vc 10.0.5.21 10.0.5.22`
* From [microsoft docs:](https://social.technet.microsoft.com/wiki/contents/articles/29184.nslookup-for-beginners.aspx#:~:text=You%20can%20then%20decide%20to%20use%20TCP%20or,host%20from%20which%20you%20are%20running%20NSlookup%20program.) "You can then decide to use TCP or UDP for DNS queries using NSlookup by enabling / disabling Virtual Circuit option using set vc / set novc option. When enabled TCP is used but when disabled UDP is used."
### Deliverable 2: Provide a screenshot similar to the one below that shows the modified nslookup command and the new packets.  
![image](https://user-images.githubusercontent.com/90120192/190837874-64461d19-6bc1-4b17-8f31-08f4854433ef.png)
***
Change your capture so that you are monitoring eth0 using the same port 53 capture filter. Repeat the zone transfer from zonetransfer.me from Activity 3.1
* In a new wireshark capture on eth0, use the display filter `tcp.stream eq 0`
* In terminal, run
```
dig @8.8.8.8 +short NS zonetransfer.me
dig axfr @nsztm1.digi.ninji zonetransfer.me >> zt.txt
```
* right click on one of the TCP packets. Follow > TCP stream
### Deliverable 3: Provide a screenshot showing the tcp stream of this transfer.  (Yes, zone transfers use TCP)
![image](https://user-images.githubusercontent.com/90120192/190839058-b3a60988-d12b-4fb8-857b-ad04c713437e.png)

