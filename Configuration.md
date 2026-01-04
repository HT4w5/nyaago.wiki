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