# Project 2 - Remote Access Research and Integration

## Objective

We've hired Tanisha,  a remote systems administrator.  This administrator will have access to our most sensitive systems via MGMT02 on the MGMT Segment.  We need to ensure that the access method is secure, encrypted and features multiple authentication steps.  

Your job is to allow Tanisha the ability to administer the network via RDP session into MGMT02.  You will research and deploy a VPN solution to make this happen.  The VPN server should be deployed to either edge01 or jump.  You have wide discretion in picking the solution to use.  Some of these include OpenVPN, Wireguard, Zerotier, Radius, Teleport as well as many others.  You will also need to employ new firewall rules and possibly zones to enable the DMZ based VPN server to connect to MGMT02. (note, Chrome Remote Desktop is not what we are after).

## Firewall Configuration

### edge01
We will first configure edge01, and make sure our VPN traffic is not being blocked. In this documentation I will be using default ports

```
set firewall name DMZ-to-LAN rule 30 action 'accept'
set firewall name DMZ-to-LAN rule 30 destination address '172.16.200.11'
set firewall name DMZ-to-LAN rule 30 destination port '3389'
set firewall name DMZ-to-LAN rule 30 protocol 'tcp'
set firewall name DMZ-to-LAN rule 30 source address '172.16.50.4'
set firewall name DMZ-to-LAN rule 30 description 'Allow jump to RDP to mgmt02'

set firewall name WAN-to-DMZ rule 30 action 'accept'
set firewall name WAN-to-DMZ rule 30 destination address '172.16.50.4'
set firewall name WAN-to-DMZ rule 30 protocol 'udp'
set firewall name WAN-to-DMZ rule 30 destination port '51820'
set firewall name WAN-to-DMZ rule 30 description 'Allow WG server from WAN 2 JUMP'


set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 destination port 51820
set nat destination rule 30 protocol udp
set nat destination rule 30 translation address 172.16.50.4
set nat destination rule 30 translation port 51820
set nat destination rule 30 description 'port forwarding Jump on WG server'

set firewall name DMZ-to-WAN rule 1337 action accept
set firewall name DMZ-to-WAN rule 1337 source address 172.16.50.4
```

**Note: We will delete rule 1337 later in the configuration**

### fw-mgmt
In fw-mgmt we will need to add one firewall rule just to allow LAN to RDP to MGMT02

```
set firewall name LAN-to-MGMT rule 30 action 'accept'
set firewall name LAN-to-MGMT rule 30 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 30 source address '172.16.50.4'
set firewall name LAN-to-MGMT rule 30 protocol 'tcp'
set firewall name LAN-to-MGMT rule 30 destination port '3389'
set firewall name LAN-to-MGMT rule 30 description 'RDP(LAN) to MGMT02'
```

## Wireguard Server Configuration

I will be using Wireguard as my VPN solution, and it will be configured on the Jump box. First we need to install Wireguard using the following command:

```
$ sudo apt install wireguard -y
```

I followed this documentation when implementing the server configuration:

- [wireguard](https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04)

**Note: Switch to a root shell before running the following commands**

Now we will generate a private/public keys for the Server and the client at the same time:

```
# wg genkey | tee /etc/wireguard/ServerPrivateKey | wg pubkey > /etc/wireguard/ServerPublicKey
# wg genkey | tee /etc/wireguard/ClientPrivateKey | wg pubkey > /etc/wireguard/ClientPublicKey
```

Go to /etc/wireguard, and crate the following files:

wg0.conf:
```
[Interface]
PrivateKey = <Copy the base64 ServerPrivateKey here>
Address = 192.168.0.1/24
ListenPort = 51820
SaveConfig = true
PreUp = sysctl -w net.ipv4.ip_forward=1
PreUp = iptables -t nat -A PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PostDown = iptables -t nat -D PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE

[Peer]
PublicKey = <Copy the base64 ClientPublicKey here>
AllowedIPs = 192.168.0.2/32
```

Make sure you copy the content of ServerPrivateKey and ClientPublicKey before proceeding the next step.

client.conf:
```
 [Interface]
 PrivateKey = <Copy the base64 of ClientPrivateKey here>
 Address = 192.168.0.2/24
 ListenPort = 51820

 [Peer]
 PublicKey = <Copy the base64 of ServerPublicKey here>
 AllowedIPs = 192.168.0.1/32
 Endpoint = 10.0.17.122:51820
 PersistentKeepalive = 25
```

After that run the following command and you should see something similar to the image below:

```
# wg-quick up wg0
```

![image](https://user-images.githubusercontent.com/90108325/229968641-3a1126c2-897d-452a-b70f-815ab64bc4c0.png)

## Wireguard Client Configuration

I will be installing Wireguard client on Traveler. Go [here](https://www.wireguard.com/install/) and download the Windows Installer, then run it. We will now copy client.conf to Traveler using `scp`:

```
> scp mohammed-jump@172.16.50.4:/tmp/client.conf client.conf
```

Now inside the Wireguard client click on `Add Tunnel`, and select `client.conf`:

![image](https://user-images.githubusercontent.com/90108325/229969412-1210bc8e-ff9e-4835-a921-d866949a2f5f.png)

If you activate the VPN you will get the Address 192.168.0.2:

![image](https://user-images.githubusercontent.com/90108325/229969661-460834e1-e1cd-4d26-8d53-93591b92e150.png)

So when you want to connect to MGMT02 all you need to do is to RDP to 192.168.0.1.

## End

Make sure to delete the firewall rule 1337 using the following command:

```
delete firewall name DMZ-to-WAN rule 1337
```
