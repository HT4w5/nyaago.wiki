# Installation
## Pre-compiled binaries
See [releases](https://github.com/HT4w5/nyaago/releases).

## Build from source
Install go >= 1.25.5, make.
```shell
go mod tidy
make
```

## Docker
WIP.

# Web Server Setup
## Nginx
### 1. Set up Nginx config
Get [nyaago_log.conf](https://github.com/HT4w5/nyaago/blob/main/configs/nginx/nyaago_log.conf).

In Nginx http block:
```conf
worker_shutdown_timeout 5m; # Prevents worker pile-up.
include /path/to/nyaago_log.conf;
include /config/nginx/acl-confs/nyaago_limit.conf; # Will be created by Nyaago
```

In Nginx server block:
```conf
access_log syslog:server=<IP>:514 nyaago;
limit_rate $nyaago_rate_limit;
```
or
```conf
access_log /path/to/nyaago.log nyaago;
limit_rate $nyaago_rate_limit;
```
if tail is preferred (remember to setup log rotation).

### 2. Configure Nyaago
Set [ingress.format](https://github.com/HT4w5/nyaago/wiki/Configuration-Reference#ingress) to "nginxjson".

Set [ingress.method](https://github.com/HT4w5/nyaago/wiki/Configuration-Reference#ingress) to "syslog" or "tail" according to preference and configure ingress.syslog or ingress.tail correspondingly.

Set [egress.format](https://github.com/HT4w5/nyaago/wiki/Configuration-Reference#egress) to "nginx".

Set [egress.path](https://github.com/HT4w5/nyaago/wiki/Configuration-Reference#egress) to </path/to/nyaago_limit.conf>.

Setup [egress.post_exec](https://github.com/HT4w5/nyaago/wiki/Configuration-Reference#egress). For example:
```json
{
    "tag": "nginx-reload",
    "cmd": "nginx",
    "args": [
        "-s",
        "reload"
    ]
}
```
Or if Nginx is inside docker:
```json
{
    "tag": "nginx-reload",
    "cmd": "docker",
    "args": [
        "exec",
        "service-nginx",
        "nginx",
        "-s",
        "reload"
    ]
}
```
