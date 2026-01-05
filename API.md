# Overview
REST API reference for the Nyaago REST API.

## Version information
v1

## URI scheme
```
{base url}/v1
```
For example `http://localhost:8080/v1`

# Health check
### GET /ping
Ping check.
#### Responses
|Code|Message|DataType|
|:--|:--|:--|
|200|OK|Pong|

Example:
```json
{
    "msg": "pong"
}
```

# Records
### GET /records
Get all records in analyzer bucket.
#### Responses
|Code|Message|DataType|
|:--|:--|:--|
|200|OK|[]Record|

Example:
```json
[
    {
        "addr": "114.51.4.19",
        "bucket": "693.7MB"
    }
]
```

- Record:
  |Key|Description|Type|
  |:--|:--|:--|
  |addr|IP address of record.|string|
  |bucket|Bucket volume.|string|

# Rules
### GET /rules
Get all rules in rule store.
#### Responses
|Code|Message|DataType|
|:--|:--|:--|
|200|OK|[]Rule|

Example:
```json
[
    {
        "prefix": "114.51.4.0/24",
        "rate_limit": "3.971MB"
    }
]
```

- Rule:
  |Key|Description|Type|
  |:--|:--|:--|
  |prefix|IP prefix of rule.|string|
  |rate_limit|Rate limit per second.|string|