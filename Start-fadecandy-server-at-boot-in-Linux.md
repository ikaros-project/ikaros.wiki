## Create:
`sudo nano /etc/systemd/system/fadecandy.service`

## Add:

```Clean
Description=Fadecandy server

Wants=network.target
After=syslog.target network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/fcserver
Restart=on-failure
RestartSec=10
KillMode=process

[Install]
WantedBy=multi-user.target
```

## Run:
`sudo systemctl daemon-reload`

`sudo systemctl enable fadecandy`

`sudo systemctl start fadecandy`
## Check:
`systemctl status fadecandy`