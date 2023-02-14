First enter the configure mode by just typing the command `configure`, then go through the following commands

## System configuration

```
set system host-name fw1-mohammed
```

```
set system login user <username> authentication plaintext-password <password>
```

## Network configuration

We will first set the default route by running the following command:
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```
**Note:** 10.0.17.2 will be used for the default gateway and DNS

Now to set the DNS use the following command:
```
set system name-server 10.0.17.2
```

### Interface description

To set a description for each interface use the following command:

```
set interfaces ethernet <interface_name> description <The description>
```
### NAT Rules

Run these commands:

```
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
```

### DNS Forwarding

For this configuration use the following commands:

```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
```

Make sure after running all the commands to commit and save:

```
commit
save
exit
```

## Change password

In vyos we can change a user password using the following command:

```
set system login user <username> authentication plaintext-password <password>
```

You will have to commit and save the configuration after doing that.

## Updating VYOS

You can update vyos using the following command:

```
add system image <image link>
```

Images can be found here: https://vyos.net/get/

## RIP Configuration

You can advertise network over any interface using RIP by running the following commands:

```
set protocols rip interface <int>
set protocols rip network <network address>/<CIDR>
```

## Firewall Configuration

We can create a new firewall using the following command:

```
set firewall name <name> default-action accept
```

Other actions for the firewall could be: drop, reject, and return (there are more)

We can log the firewall rule using this command:

```
set firewall name <name> enable-default-log
```

We can now create a rule for a firewall using the following command:

```
set firewall name <name> rule <number> action <accept | drop>
```

As I said earlier there are more actions, but we can also add a description to the rule by executing the following command:

```
set firewall name <name> rule <number> description "<description>"
```

We can match an address or port using the following commands:

```
# Address
set firewall name <name> rule <number> < source | destination > address <address>

# Port
set firewall name <name> rule <number> < source | destination > port <number>
```

We also have to select the protocol using this command:
```
set firewall name <name> rule <number> protocol < tcp | udp | tcp_udp | all >
```

The last thing is setting the connection state (In our case we only used established, but there are more states):
```
set firewall name <name> rule <number> state established <enable | disable>
```

## Zones configuration

We can create a zone and link it to a interface using the following command:

```
set zone-policy zone <name> interface <int>
``` 

You can also use this command for the same result, but in the newer vyos versions:
```
set firewall zone <name> interface <int>
```

Now we will have to assign the firewall to a zone by executing the following command:
```
set firewall zone <dest_zone> from <src_zone> firewall name <firewall_name>
```

## Debugging firewall

We can debug our firewall cofiguration by reading the `/var/log/messages` file. We could also filter for a specific port number using `grip`. For example we can find out why our Wazuh agent is failing to communicate with the server using the following command:

```
cat /var/log/messages | grep 1514 | head -1
```
This step could be used for any other port