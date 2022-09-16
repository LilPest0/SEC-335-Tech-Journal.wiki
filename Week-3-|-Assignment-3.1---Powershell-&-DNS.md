We are asking the DNS Server on 192.168.4.4 to resolve the IP Address 192.168.3.100.  It turns out this is the instructor's PC in FOSTER 202.
* In PowerShell (as admin) on win10, run `Resolve-DnsName -DnsOnly 192.168.3.100 -Server 192.168.4.4 -ErrorAction Ignore`
* Extend the one liner by creating a powershell script that takes a network prefix, the dns server to use (one of the cyber.local dns servers).
* Open notepad, and type the following. 
```
param($network, $server)
$range = 1..254
foreach($r in $range)
{
Resolve-DnsName -DnsOnly "$network.$r" -Server "$server" -ErrorAction Ignore
}
```
* Save the file as dnsresolver.ps1 (as "All Files" instead of txt file)
* In Powershell:
```
cd ~/Desktop
Set-ExecutionPolicy Unrestricted
a
.\dnsresolver.ps1 192.168.3 192.168.4.5
```
### Deliverable 1.  Provide a screenshot similar to the one below showing the program run against the foster subnet.  
The simplistic run shown here, just increments the octet in the 192.168.3.0/24 from 1 to 254.
![image](https://user-images.githubusercontent.com/90120192/190699373-58a85734-8ffa-4613-b4a2-342affa0bf7c.png)


***
### Deliverable 2.  Provide a screenshot similar to the one below that shows your directory structure and the source code of your powershell dns resolver.  
![image](https://user-images.githubusercontent.com/90120192/190699563-30a0f1e4-9d29-411d-b4ec-c2c55011587c.png)
https://github.com/LilPest0/SYS-335-Tech-Journal/blob/main/Week%203/dnsresolver.ps1
