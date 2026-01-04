# Overview
Nyaago can be configured via a JSON configuration file. The user can specify the file with `nyaago -c </path/to/config>`. `${cwd}/config.json` is used if not specified.

# Examples
See [configs](https://github.com/HT4w5/nyaago/tree/main/configs).

# Log
Logging configs.
```json
{
    "log": {
        "access": "nyaago.log",
        "log_level": "info",
        "json": false
    }
}
```

|Key|Description|Default|Type|
|:--|:--|:--:|:--:|
|access|Path to log file. Logs to stdout if empty. Turns off logging if set to "none".|""|string|
|log_level|Sets log level. Levels: "debug", "info", "warn", "error", "none"|"error"|string|
|json|Log in JSON.|false|bool|

# Analyzer
Configs for traffic analyzer.
```json
{
    "analyzer": {
        "record_ttl": "2h",
        "leak_rate": "10MB",
        "capacity": "4GB",
        "filter_mode": "include-exclude",
        "include": [
            {
                "url_regex": "^/.*"
            }
        ],
        "exclude": [
            {
                "url_regex": "^/api/.*"
            },
            {
                "prefix": "10.0.0.0/8"
            }
        ],
        "cache": {
            "shards": 1024,
            "clean_interval": "5m",
            "rps": 10,
            "max_size": "1GB"
        }
    }
}
```

|Key|Description|Default|Type|
|:--|:--|:--:|:--:|
|record_ttl|Store duration of a client record. Supported units: s, m, h.|"2h"|string|
|leak_rate|Bucket leak rate. Supported units: B, kB, MB, GB, TB, PB.|"10MB"|string|
|capacity|Bucket capacity. Supported units: B, kB, MB, GB, TB, PB.|"6GB"|string|
|filter_mode|Request filter mode. Supported modes: "none", "include-only", "exclude-only", "include-exclude", "exclude-include"|"none"|string|
|include|Include request filters.|[]|[]RequestFilter|
|exclude|Exclude request filters.|[]|[]RequestFilter|
|cache|Analyzer cache config.|N/A|CacheConfig|
- RequestFilter:
  |Key|Description|Default|Type|
  |:--|:--|:--:|:--:|
  |url_regex|Regex for matching request URL.|""|string|
  |prefix|Prefix for matching request client IP.|""|string|

- CacheConfig:
  |Key|Description|Default|Type|
  |:--|:--|:--:|:--:|
  |shards|Number of cache shards, value must be a power of two. See [bigcache](https://pkg.go.dev/github.com/allegro/bigcache#Config).|1024|int|
  |clean_interval|Interval between removing expired records. See [bigcache](https://pkg.go.dev/github.com/allegro/bigcache#Config).|"5m"|string|
  |rps|Estimated requests per second. Used only to calculate initial size for cache shards. See [bigcache](https://pkg.go.dev/github.com/allegro/bigcache#Config).|10|int|
  |max_size|Max cache size. Must be larger than 1MB. See [bigcache](https://pkg.go.dev/github.com/allegro/bigcache#Config).|"1GB"|string|

# Ingress
Config for web server log ingress.
```json
{
    "ingress": {
        "method": "syslog",
        "syslog": {
            "transport": "udp",
            "listen_addr": "0.0.0.0:514"
        },
        "tail": {
            "path": "/path/to/nginx.log",
            "poll": false
        },
        "format": "nginxjson"
    }
}
```
|Key|Description|Default|Type|
|:--|:--|:--:|:--:|
|method|Ingress method. Supported methods: "tail", "syslog".|""|string|
|syslog|Syslog config.|N/A|SyslogConfig|
|tail|Tail config.|N/A|TailConfig|
|format|Ingress log format. Supported formats: "nginxjson".|""|string|

- SyslogConfig:
  |Key|Description|Default|Type|
  |:--|:--|:--:|:--:|
  |transport|Transport protocol for syslog. Supported protocols: "tcp", "udp", "unixgram".|"udp"|string|
  |listen_addr|Syslog server listen address.|"0.0.0.0:514"|string|

- TailConfig:
  |Key|Description|Default|Type|
  |:--|:--|:--:|:--:|
  |path|Path to web server log file.|""|string|
  |poll|Poll for file changes instead of using the default inotify. See [tail](https://pkg.go.dev/github.com/nxadm/tail#Config).|false|bool|

# IPList
ACL rule store configs.
```json
{
    "ip_list": {
        "entry_ttl": "30m",
        "export_prefix_length": {
            "ipv4": 24,
            "ipv6": 64
        }
    }
}
```
|Key|Description|Default|Type|
|:--|:--|:--:|:--:|
|entry_ttl|Store duration of an ACL record. Supported units: s, m, h.|"30m"|string|
|export_prefix_length.ipv4|Prefix length to apply on a target IPv4.|24|int|
|export_prefix_length.ipv6|Prefix length to apply on a target IPv6.|64|int|

# Egress
ACL rule file generation configs.
```json
{
    "egress": {
        "interval": "5m",
        "path": "/path/to/nyaago_limit.conf",
        "format": "nginx",
        "post_exec": [
            {
                "tag": "nginx-reload",
                "cmd": "docker",
                "cwd": "/path/to/cwd",
                "args": [
                    "exec",
                    "service-nginx",
                    "nginx",
                    "-s",
                    "reload"
                ]
            }
        ]
    }
}
```
|Key|Description|Default|Type|
|:--|:--|:--:|:--:|
|interval|Rule file write interval. Supported units: s, m, h.|"5m"|string|
|path|Path to file to be written.|""|string|
|format|ACL file format. Supported formats: "nginx".|""|string|
|post_exec|Post-exec configs. Executed in order.|[]|[]PostExecConfig|

- PostExecConfig:
  |Key|Description|Default|Type|
  |:--|:--|:--:|:--:|
  |tag|Tag of action.|""|string|
  |cmd|Action command.|""|string|
  |args|Command arguments.|[]|[]string|
  |cwd|Working directory.|""|string|

# API
API configs.
```json
{
    "api": {
        "listen_addr": "0.0.0.0:8580"
    }
}
```
|Key|Description|Default|Type|
|:--|:--|:--:|:--:|
|listen_addr|Listen address.|"0.0.0.0:8580"|string|
