# Overview
Nyaago is a per-IP rate limiter for web servers. It follows web server logs and record rate of each IP with a leaky bucket algorithm. Upon bucket overflow, the IP prefix and a corresponding rate limit will be added to a list. The list will be periodically exported to a web server config file meanwhile triggering a post-exec action which can be configured by the user.

# Support Matrix
|Web server|Ingress parser|Egress fmt|Overall|
|:--|:--:|:--:|:--:|
|[Nginx](https://github.com/HT4w5/nyaago/wiki/Setup#nginx)|Y|Y|Y|

# Index

- [Setup](https://github.com/HT4w5/nyaago/wiki/Setup)
- [Configuration reference](https://github.com/HT4w5/nyaago/wiki/Configuration-Reference)
- [API reference](https://github.com/HT4w5/nyaago/wiki/API-Reference)
