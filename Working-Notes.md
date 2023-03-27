# The Project
* Need to be able to access mgmt02 with RDP enabled using a VPN server (on jump)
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

## WireGuard Links
[WireGuard Quickstart](https://www.wireguard.com/quickstart/)
<br>[WireGuard Informational Article](https://www.avast.com/c-wireguard-vpn#:~:text=The%20WireGuard%20VPN%20protocol%20works%20by%20using%20state%2Dof%2Dthe,emphasize%20both%20speed%20and%20security.)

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

### (From Avast) How to set up a WireGuard VPN server
1. [Set up a VPN connection](https://www.avast.com/c-how-to-set-up-a-vpn) on your computer.
2. Download and install WireGuard on your VPN.
3. Downloading the WireGuard VPN client in order to set up a WireGuard VPN server.
4. Generate server and client keys.
5. Generate server and client configs.
6. Enable the WireGuard interface on the server.
7. Enable IP forwarding on the server.
8. Configure server networking and a [firewall](https://www.avast.com/c-what-is-a-firewall).
9. Configure your Domain Name System (DNS).
10. Configure clients on WireGuard.
