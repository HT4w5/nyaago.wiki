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
|record_ttl|Store duration of a client record. Possible units: s, m, h.|"2h"|string|
|leak_rate|Bucket leak rate. Possible units: B, kB, MB, GB, TB, PB.|"10MB"|string|
|capacity|Bucket capacity. Possible units: B, kB, MB, GB, TB, PB.|"6GB"|string|
|filter_mode|Request filter mode. Possible modes: "none", "include-only", "exclude-only", "include-exclude", "exclude-include"|"none"|string|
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
  |max_size|Max cache size. Must be larger than  See [bigcache](https://pkg.go.dev/github.com/allegro/bigcache#Config).|"1GB"|string|