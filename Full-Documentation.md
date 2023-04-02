# How to set up WireGuard VPN tunnel
## Server (Jump) Configuration (as root)
1. Create a 999 rule on *edge01*, DMZ-to-WAN
<br><code>set firewall name DMZ-to-WAN rule 999 action accept</code>
<br><code>set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4</code>
<br><code>commit</code>
<br><code>save</code>
<br>💡 This allows jump to get to the internet to install the necessary packages

2. Update/upgrade, and install wireguard, iptables, and net-tools (iptables is already installed)
<br><code>sudo apt install iptables net-tools wireguard -y</code>

3. Delete rule 999 on *edge01*
<br><code>delete firewall name DMZ-to-WAN rule 999</code>
<br><code>commit</code>
<br><code>save</code>

4. Allow packet routing throgh VPN tunnel
<br><code>vi /etc/sysctl.conf</code>
<br>Uncomment the line that reads <br><code>#net.ipv4.ip_forward=1</code> and save
<br>💡 Check this by running the **sysctl -p** command

5. Generate the private key 
<br><code>cd /etc/wireguard</code> (may need to make this directory)
<br><code>umask 077</code>
<br><code>wg genkey | tee privatekey | wg pubkey > publickey</code>
<br>💡 **umask 077** allows only the current user to have read/write/execute access on a file. This only holds true for the terminal session.

6. Create **wg0.conf**
<br><code>touch wg0.conf</code>
<br><code>vi wg0.conf</code>

7. Add the following config:
<pre>
[Interface]
Address = 192.168.0.1/24
ListenPort = 33333
PrivateKey = (redacted)

PreUp = iptables -t nat -A PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -t nat -D PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389

[Peer]
PublicKey = 3wulVVYff0mWJVsbxjU6nOE4YrQlPCEXed7h0fIKbng=
AllowedIPs = 192.168.0.2/32
</pre>

These iptables rules are essential for forwarding RDP traffic to mgmt02. I used ChatGPT to help me understand exactly what is going on here. 
* The Up/Down rules execute the commands based on when the interface is brought up or down. 
* These rules are setting up a NAT rule to forward VPN traffic with destination port 3389 to 172.16.200.11:3389
* This allows me to RDP to 192.168.0.1, which will be forwarded to 172.16.200.11.
* Interestingly, I can also specify 172.16.200.11 in the RDP client, and this will also be forwarded properly. 

8. Change permissions on the privatekey and wg0.conf
<br><code>chmod 600 privatekey</code>
<br><code>chmod 600 wg0.conf</code>
<br><code>chmod 644 publickey</code>

9. Start the server
<br><code>systemctl start wg-quick@wg0</code>
<br><code>systemctl enable wg-quick@wg0</code>
<br><code>systemctl status wg-quick@wg0</code>

10. Verify wg0 is up
<br><code>wg</code>

11. Open listening port on ufw (not needed as ufw is not on for us)
<br><code>ufw allow 33333/udp</code>

(Start configuring the client here)

12. Initiate the tunnel (need the public key of the client)
<br><code>wg</code>
<br>💡 Gets private/public key and listening port
<br><code>wg set wg0 peer 3wulVVYff0mWJVsbxjU6nOE4YrQlPCEXed7h0fIKbng= allowed-ips 192.168.0.2</code>

13. Save the configuration
<br><code>wg-quick save wg0</code>

## Client (Traveler)
1. Download and run WireGuard client from [wireguard.com](https://download.wireguard.com/windows-client/)

2. In the client, hit CTRL + N to create a new empty tunnel

3. Name the tunnel **wg0**

4. Import the following configuration
<pre>
[Interface]
PrivateKey = (redacted)
Address = 192.168.0.2/24

[Peer]
PublicKey = tqTHYNoo/yWpq8GKdwwZLPrxJFHXnA1SnIHwIbkouFw=
AllowedIPs = 0.0.0.0/1, 128.0.0.0/1
Endpoint = 10.0.17.118:33333
</pre>

5. Jump to step 12 + 13 of server configuration above

6. Activate the tunnel

## Firewall Config
### edge01
Port forward port of server (33333) to jump 
<br><code>set nat destination rule 33 description WireGuard->JUMP</code>
<br><code>set nat destination rule 33 destination port 33333</code>
<br><code>set nat destination rule 33 inbound-interface eth0</code>
<br><code>set nat destination rule 33 protocol udp</code>
<br><code>set nat destination rule 33 translation address 172.16.50.4</code>
<br><code>set nat destination rule 33 translation port 33333</code>

Add a rule to allow port 33333 on WAN-to-DMZ firewall
<br><code>set firewall name WAN-to-DMZ rule 33 action accept</code>
<br><code>set firewall name WAN-to-DMZ rule 33 desctiption "Allow 33333/udp"</code>
<br><code>set firewall name WAN-to-DMZ rule 33 destination address 172.16.50.4</code>
<br><code>set firewall name WAN-to-DMZ rule 33 destination port 33333</code>
<br><code>set firewall name WAN-to-DMZ rule 33 protocol udp</code>

### fw-mgmt
RDP needs to be allowed into the MGMT network (already done from tunneling RDP through SSH)
<br>![image](https://user-images.githubusercontent.com/71150744/229375019-67dfc576-8365-4323-b7bf-d012c2ba4091.png)

## RDP 
1. Open Remote Desktop Connection on Windows

2. Specify <code>192.168.0.1</code> OR <code>172.16.200.11</code>

3. Sign in

4. Done!

## Other Useful Commands
### Remove a WireGuard peer on server
<br><code>wg set wg0 peer (PUBKEY OF PEER) remove</code>
### Save changes to wg0.conf
<br><code>wg-quick down wg0 && sudo wg-quick up wg0</code>

## Credits
[Server Setup](https://youtu.be/ZMqUyu53PbA)

[Client Setup](https://youtu.be/u8w6jIdU39s)

Abijah helped me with iptables rules in wg0.conf, as well as the "AllowedIPs" for the client config. 