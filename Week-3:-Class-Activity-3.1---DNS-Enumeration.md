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
***

