## Server Configuration

First install `rsyslog` using `yum`:

```
$ sudo yum install rsyslog
```

Now open `/etc/rsyslog.conf` and uncomment these lines:

```
module(load="imudp")
input(type="imudp" port="514")

...

module(load="imtcp")
input(type="imtcp" port="514")
```

Make sure to restart the service after editing the file, and allow port 514 through the firewall for TCP and UDP:

```
$ sudo firewall-cmd --add-port=514/tcp
$ sudo firewall-cmd --add-port=514/udp
```

## Client Configuration

Create the following file `etc/rsyslog.d/sec350.conf` and add the following content to it:

```
user.notice @192.168.0.55
```

Restart the logger utility, and you can send a message using this command:
```
$ logger -t test ThisIsATestMessage
```

On the server side you should be able to see the message by reading this file `/var/log/messages`.
