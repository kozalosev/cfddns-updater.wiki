```
[Unit]
Description=CloudFlare DDNS Updater is a Python script that can keep your domains in sync with the dynamic IP address of the server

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