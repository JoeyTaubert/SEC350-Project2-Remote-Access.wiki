# How to set up WireGuard VPN tunnel
## Peer 1 (Jump) Configuration (as root)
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
## Address : A private IP address for wg0 interface.
Address = 192.168.0.1/24
 
## Specify the listening port of WireGuard
ListenPort = 33333
 
## A privatekey of the server ( cat /etc/wireguard/privatekey)
PrivateKey = (redacted)

## The PostUp will run when the WireGuard Server starts the virtual VPN tunnel.
## The PostDown rules run when the WireGuard Server stops the virtual VPN tunnel.
## Specify the command that allows traffic to leave the server and give the VPN clients access to the Internet. 

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT

PostUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE

PostDown = iptables -D FORWARD -i wg0 -j ACCEPT

PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERAD
</pre>

8. Change permissions on the privatekey and wg0.conf
<br><code>chmod 600 privatekey</code>
<br><code>chmod 600 wg0.conf</code>
<br>💡 publickey should have 644 perms

9. Start the server
<br><code>systemctl start wg-quick@wg0</code>
<br><code>systemctl enable wg-quick@wg0</code>
<br><code>systemctl status wg-quick@wg0</code>

10. Verify wg0 is up
<br><code>wg</code>

11. Open listening port on ufw (not needed as ufw is not on for us)
<br><code>ufw allow 33333/udp</code>

-=-=-=-=-=-=-=-=-=-=-=
5. Set up a new network interface called **wg0**
<br><code>ip link add wg0 type wireguard</code>
<br><code>ip addr add 192.168.0.1/24 dev wg0</code>
<br>💡 I will be using the 192.168.0.0/24 network for my VPN

6. Link the private key to the network interface
<br><code>wg set wg0 private-key ./private</code>

7. Set the **wg0** interface to up
<br><code>ip link set wg0 up</code>
<br>💡 Use **ip a** to check that the interface is properly configured

-=--=-=-=-=-=--=-=-=-=

8. Initiate the tunnel (Need to complete up to step 2 on Peer 2 for this)
<br><code>wg</code>
<br>💡 Gets private/public key and listening port
<br><code>wg set wg0 peer 3wulVVYff0mWJVsbxjU6nOE4YrQlPCEXed7h0fIKbng= allowed-ips 192.168.0.2</code>


## Peer 2 (Traveler)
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
AllowedIPs = 192.168.0.0/24
Endpoint = 10.0.17.118:33333
</pre>

5. Jump to step 12 of server configuration above

6. Activate the tunnel

## Firewall Config
### edge01
### fw-mgmt

## Other Useful Commands
### Remove a WireGuard peer on server
<br><code>wg set wg0 peer (PUBKEY OF PEER) remove</code>

<br><code></code>
💡