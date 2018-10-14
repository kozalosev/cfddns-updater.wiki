```
[Unit]
Description=CloudFlare DDNS Updater

[Install]
WantedBy=multi-user.target

[Service]
Restart=on-failure
StandardError=journal
StandardOutput=journal

# change the following parameters
User=username
ExecStart=/home/username/.local/bin/cfddns_updater
```