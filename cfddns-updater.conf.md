```
[program:cfddns-updater]
command        = /home/username/.local/bin/cfddns_updater
user           = username
autostart      = true
autorestart    = true
stderr_logfile = syslog
stdout_logfile = syslog
```