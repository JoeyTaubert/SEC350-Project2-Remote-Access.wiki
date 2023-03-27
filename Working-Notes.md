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

## WireGuard 

