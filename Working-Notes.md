# The Project
* Need to be able to access mgmt02 with RDP enabled using a VPN tunnel (on jump)
* Create a video to show the use case

## Requirements
* Multiple Authentication steps (password + 2FA token?)
* Deploy on edge01 or jump (I will probably use jump on DMZ segment)
* Create any new firewall rules (and possibly zones) to enable the DMZ based VPN server to connect to MGMT02 (DMZ-to-MGMT???)


# Notes and Workflow
## Identifying a solution
<p>I recently have attempted to set up WireGuard for my own home use. I did not complete the setup, however, I did complete most of the steps to set up the tunnel. It seems pretty straightforward, so I am going to proceed with this option. 

### Concerns
* WireGuard might be limited by its 2FA compatibility. There may be solutions to this, but going to proceed for now.

## WireGuard Config Links
[WireGuard Quickstart](https://www.wireguard.com/quickstart/)
<br>[WireGuard Informational Article](https://www.avast.com/c-wireguard-vpn#:~:text=The%20WireGuard%20VPN%20protocol%20works%20by%20using%20state%2Dof%2Dthe,emphasize%20both%20speed%20and%20security.)
<br>[Server Setup](https://youtu.be/ZMqUyu53PbA) <-- I used this
<br>[Client Setup](https://youtu.be/u8w6jIdU39s) <-- and this

### What is WireGuard?
* Fast, easy to use, and secure open-source VPN protocol
* Uses UDP (no handshakes, faster)
* Light code base (less attack surface, easier to audit)
* Simpler encryption technique (less keys, but better cryptography)

* UDP is a disadvantage, as it becomes obvious that a VPN is being used. It is not a great option to hide your internet use.
* New, so not all VPN services/environments support it
* It utilizes new encryption that has not been tried and tested yet (ChaCha20)

### How does it work?
The WireGuard VPN protocol creates an encrypted tunnel between your computer and the VPN server. 

When it was released, it was released specifically for the Linux kernel. It did not need to work in the userspace at all. This allows WireGuard to work faster, and more securely. 

### How to set up a WireGuard tunnel (SEE [FULL DOCUMENTATION](https://github.com/JoeyTaubert/SEC350-Project2-Remote-Access/wiki/Full-Documentation#how-to-set-up-wireguard-vpn-tunnel) FOR MY ACTUAL PROCEDURE, THIS IS JUST A BASIC GENERAL EXAMPLE)
1. Create private key using **wg genkey** tool (on both devices)
<br><code>wg genkey > private</code>
<br>💡 May need to specify **umask 077** prior
2. On peer2, issue the following command:
<br><code>wg pubkey < private</code>
3. Add a new network interface for WireGuard (on both devices)
<br><code># ip link add wg0 type wireguard</code>
4. Assign an IP address for the VPN network (on both devices with different IPs)
<br><code>ip addr add 10.0.0.1/24 dev wg0</code>
5. Link the private key (on both devices):
<br><code>wg set wg0 private-key ./private</code>
6. Set the wg interface to up (on both devices)
<br><code>ip link set wg0 up</code>
<br>💡Check wg0 interface with **ip a**
7. Copy the public key of peer2
8. On peer 1, initiate the tunnel with:
<br><code>wg set wg0 peer *(PUBLIC KEY OF PEER 2)* allowed-ips *(VPN IP FOR PEER 2)*/32 endpoint *(IP OF PEER 2)*:*(LISTENING PORT)*</code>
9. On peer 2, initiate the tunnel with: 
<br><code>wg set wg0 peer *(PUBLIC KEY OF PEER 1)* allowed-ips *(VPN IP FOR PEER 1)*/32 endpoint *(IP OF PEER 1)*:*(LISTENING PORT)*</code>
10. Ping from peer 1 to peer 2 to verify connectivity
<br>💡 Also check status of connection using **wg** command

[For Windows Client config as peer 2](https://www.makeuseof.com/how-to-set-up-wireguard-windows/)

### Required Firewall Changes
Set up port forwarding: In order to use RDP, you will need to set up port forwarding on the server to allow traffic through the VPN to the RDP port on the remote machine.