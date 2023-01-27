## Introduction 

rsyslog do not record the full timestamp by default. This is really important when it comes to log analysis or an accident happend and they need to pull up all the logs, they will need accurate data. So we can enable that feature by editing the configuration file of the rsyslog service.

## Rocky Linux

Open the following file `/etc/rsyslog.conf` then comment this line:
```
module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")
```

After that you just have to restart the rsyslog service:

```
$ sudo systemctl restart rsyslog
```

## Ubuntu 

Same as Rocky Linux you have to open this file `/etc/rsyslog.conf` and then comment this line:
```
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

And make sure to restart the rsyslog service

```
$ sudo systemctl restart rsyslog
```