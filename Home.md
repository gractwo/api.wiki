# GRACTWO API WIKI

## V1 Endpoints

Path: `gractwo.pl/api/v1/*`

| Enpoint | description | active |
|  ---  | ---  |  ---  |
|/admincards|reutrn list of admin cards|yes|
|/images|return full image list|yes|
|/quotes|return full list of quotes|no|
|/splash|return random splash|yes|

### /admincards
Response:
```json
{
  "name": "string",
  "desc": "string",
  "img": "string",
  "devBadge": "bool",
  "assignedUser": "snowflake"
}
```

### /images
Response:
```json
[
 {
   "title": "string",
   "description": "string",
   "data": "timestamp with timezone",
   "place": "string",
   "link": "string"
 }
]
```

### /quotes
Response:
```diff
- temporerly suspanded
```
### /splash
Response:
```json
{
"splash": "string"
}
```