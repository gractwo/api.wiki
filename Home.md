# GRACTWO API DOCS

## V1 Endpoints

Path: `gractwo.pl/api/v1/*`

| enpoint | description | active? |
|  ---  | ---  |  ---  |
|/admincards|returns a list of admincard data|true|
|/images|returns a list of gallery images for gractwo.pl|true|
|/quotes|returns a list of quotes|false|
|/splash|returns a random splashtext|true|

### /admincards
Response:
```ts
[
  {
    "name": string,
    "desc": string,
    "img": string,
    "devBadge": bool,
    "assignedUser": snowflake
  }, {...}
]
```

### /images
Response:
```ts
[
  {
    "title": string,
    "description": string,
    "data": timestamp w/ timezone,
    "place": string,
    "link": string
  }, {...}
]
```

### /quotes
Response:
```diff
- temporarily suspended
```
### /splash
Response:
```ts
{
 "splash": string
}
```