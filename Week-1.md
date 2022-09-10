### Week 1: Assignment 1.2 Kali VM
## Setting up Chrome Remote Desktop
In this lab, we configure the Kali VM so that it can be accessed via Chrome Remote Desktop.

1. Create a throwaway Gmail to be used with the course. Open the Kali box in vcenter01 and log in.
2. Open terminal emulator & Google Chrome in Kali. Log into Chrome using the abovementioned throwaway Gmail.
3. Navigate to `remotedesktop.google.com/access` in Chrome
  * Install Chrome Remote Desktop, add app to Chrome, and return to `remotedesktop.google.com/access`
  * Click "set up remote access" and set credentials
4. Log out and close vcenter
5. In Chrome on your host system, once again navigate to `remotedesktop.google.com/access`
  * Sign into Kali box and click "ok" on defaults

## Wireguard
The second part of the lab is using Wireguard to access the target network provided by the professor.

1. In Kali, open a terminal and install Wireguard as follows:
    `sudo apt install wireguard`
    `sudo -i`
    `cp /home/champuser/Desktop/wg0.conf /etc/wireguard`
    `exit`
2. Access the target network
    `sudo wg-quick up wg0
    ip a
    ping 10.0.5.22
    nslookup 10.0.5.22`

Deliverable: Provide a screenshot of Kali running in Chrome Remote Desktop, your Wireguard IP address and a Kali web session browsing to http://10.0.5.21

***
### Week 1: Passive Recon and Tool Usage