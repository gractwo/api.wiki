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
    "Name": string,
    "Desc": string,
    "Img": string,
    "DevBadge": bool,
    "AssignedUser": snowflake
  }, {...}
]
```

### /images
Response:
```ts
[
  {
    "Title": string,
    "Description": string,
    "Data": timestamp w/ timezone,
    "Place": string,
    "Link": string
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
 "Splash": string
}
```