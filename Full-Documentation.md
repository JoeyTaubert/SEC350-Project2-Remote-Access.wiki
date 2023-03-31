# How to set up WireGuard VPN tunnel
## Peer 1 (Jump) Configuration
1. Create a 999 rule on *edge01*, DMZ-to-WAN
<br><code>set firewall name DMZ-to-WAN rule 999 action accept</code>
<br><code>set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4</code>
<br><code>commit</code>
<br><code>save</code>
<br>💡 This allows jump to get to the internet to install the necessary packages

2. Install WireGuard & WireGuard tools
<br><code>sudo apt install wireguard</code>

3. Delete rule 999 on *edge01*
<br><code>delete firewall name DMZ-to-WAN rule 999</code>
<br><code>commit</code>
<br><code>save</code>

4. Generate the private key 
<br><code>umask 077</code>
<br><code>wg genkey > private</code>
<br>💡 **umask 077** allows only the current user to have read/write/execute access on a file. This only holds true for the terminal session.

5. Set up a new network interface called **wg0**
<br><code>ip link add wg0 type wireguard</code>
<br><code>ip addr add 192.168.0.1/24 dev wg0</code>
<br>💡 I will be using the 192.168.0.0/24 network for my VPN

6. Link the private key to the network interface
<br><code>wg set wg0 private-key ./private</code>

7. Set the **wg0** interface to up
<br><code>ip link set wg0 up</code>
<br>💡 Use **ip a** to check that the interface is properly configured

8. Initiate the tunnel (Need to complete up to step 2 on Peer 2 for this)
<br><code>wg</code>
<br>💡 Gets private/public key and listening port
<br><code>wg set wg0 peer 3wulVVYff0mWJVsbxjU6nOE4YrQlPCEXed7h0fIKbng= allowed-ips 192.168.0.2/32 endpoint 10.0.17.118:41695</code>


## Peer 2 (Traveler)
1. Download and run WireGuard client from [wireguard.com](https://download.wireguard.com/windows-client/)

2. In the client, hit CTRL + N to create a new empty tunnel

3. Name the tunnel **wg0**

4. Import the following configuration
<pre>
[Interface]
PrivateKey = (redacted)
Address = 192.168.0.2/32
DNS = 10.0.17.118

[Peer]
PublicKey = 3wulVVYff0mWJVsbxjU6nOE4YrQlPCEXed7h0fIKbng=
AllowedIPs = 192.168.0.0/24
Endpoint = 10.0.17.118:41695
</pre>

5. Activate the tunnel

## Firewall Config
### edge01
### fw-mgmt

<br><code></code>
💡