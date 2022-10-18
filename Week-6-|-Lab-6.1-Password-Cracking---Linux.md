# Lab 6.1 Password Cracking - Linux
* Figure out how to download the seclists package to kali, this may take some time. sudo apt-get install seclists
* Investigate /usr/share/seclists and spend some time exploring the Passwords/Common-Credentials sub-directory. Trying some shorter wordlists is probably a good idea before passing in the entire rockyou.txt file to a tool.
```
sudo apt-get install seclists
cd /usr/share/seclists
ls
cd Passwords
cd Common-Credentials
ls
cd
```
Now, one of the password guessing victims from last week has a bit more privilege on bios.shire.local than the other users. If you've not cracked that user, do so (you may ask a neighbor what wordlist they used). Leverage that account to become root on 10.0.5.21. When you login as a user, it is a good idea to see what groups they are in. Please don't perform any destructive actions on bios or change any passwords.
```
ssh peregrin.took@10.0.5.21
id
sudo su root
```
## Password hashes:
```
tail -n 3 /etc/passwd
tail -n 3 /etc/shadow
```
![image](https://user-images.githubusercontent.com/90120192/196329006-8c91aa01-7e48-41d6-8400-6a3c4d6e9aa7.png)
![image](https://user-images.githubusercontent.com/90120192/196329045-b675ab85-b686-4b4c-adf8-147d0c6e5b42.png)

### Deliverable 1. Provide screenshots similar to the ones above showing the last 3 entries in /etc/passwd and /etc/shadow.

### Deliverable 2. Research what hashing algorithm is being used on this server, one of the fields in /etc/shadow points to the format. Explain this.
* The $6$ field indicates that SHA-512 is being used for hashing.

### Deliverable 3.  Examine user Galadriel's shadow entry.
  - What is the salt? 
$poPWvLT/CfA/sxS/$
* What is the hashed salt+password? 
  - $poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ
***
## Unshadow
Open a new terminal window
```
cd sec335/week6
unshadow etcpasswd.txt etcshadow.txt > unshadowed.txt
```
### Deliverable 4.  Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR.  
![image](https://user-images.githubusercontent.com/90120192/196329332-8ba3a95a-66dd-4775-9e5c-a43bf23dd700.png)
***
## John
```
cd /usr/share/wordlists
ls
gzip rockyou.txt
cd sec335/week6
john unshadowed.txt -wordlist:/usr/share/wordlists/rockyou.txt.gz
```
![image](https://user-images.githubusercontent.com/90120192/196329788-5c196677-9ba6-4f95-91d1-7f5da79de460.png)
***
### Deliverable 5. Let's see if you can reverse engineer the shadow file using python. We will use peregrin.took's bios hash.
```
ssh peregrin.took@10.0.5.21
sudo su root
cat /etc/shadow | grep peregrin.took
exit
exit
cat peregrin.shadow.txt 
python3 -c "from passlib.hash import sha512_crypt 
print(sha512_crypt.hash('galadrielarwen111',rounds=1000,salt='qIWlkSUTixsoFc/H'))"  
```
![image](https://user-images.githubusercontent.com/90120192/196434776-97eda1fe-7753-4a70-9f09-f44cfce2a14d.png)

## Cracking
Hashcat as a tool is arguably better than JtR.
* cracked hashes will show up in cracked.txt. the -m indicates the method or algorithm that produced the hash. Run hashcat -h, grepping for 1800 and you will see how that works. You will be using hashcat against other types of credentials in future.
```
hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt.gz
cat cracked.txt
```
### Deliverable 6. crack at least one of the hashes using hashcat and show the result in a screenshot similar to the one below (hit s for status). Again, consider leveraging humpty or your own physical system for this crack.

![image](https://user-images.githubusercontent.com/90120192/196435464-63c5d8e4-fcea-4780-9149-c84fad8b4fce.png)
***
### Deliverable 7. Start a text or csv or markdown file similar to the one below. 
* Include your successful guesses from Week 5 as well as the cracks from this week. We will need this data in our future adventures. a listing or screenshot of all your acquired passwords. This type of material is normally called "loot" in hacker parlance. 
* Documenting uncracked hashes is also a great idea. You may have better luck cracking them as you learn more about your target or decide to crack on a real workstation instead of a kali vm.

https://github.com/LilPest0/SYS-335-Tech-Journal/wiki/Week-6-%7C-Password-Loot

### Deliverable 8 & 9:
* You're looking at them

