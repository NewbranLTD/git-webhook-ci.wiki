If your server is running Linux and support `systemd`;
then you can use [generator-nodex](https://github.com/NewbranLTD/generator-nodex) to generate a start up file.

Here is an example: 

```sh
[Unit]
Description=Start up script for your poor ci tool
After=network.target

[Service]
Environment=NODE_ENV=development
Type=simple
User=user
ExecStart=/usr/bin/node /path/to/your/webhook.js
Restart=on-failure

[Install]
WantedBy=multi-user.target

```

Copy this file into your `/etc/systemd/system`, let's name it `webhook.service`

Then 

```sh
  $ sudo systemctl enable webhook.service
  $ sudo systemctl start webhook.service 
  $ sudo systemctl status webhook.service

``` 