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