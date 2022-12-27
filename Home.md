# GRACTWO API DOCS

## V1 Endpoints

Path: `gractwo.pl/api/v1/[endpoint]`

|enpoint       |active? |description                                      |
|---           |---     | ---                                             |
|/splash       |✅      |returns a random splashtext                      |
|/admincards   |✅      |returns a list of admincard data                 |
|/images       |✅      |returns a list of gallery images for gractwo.pl  |
|/quotes       |❌      |returns a list of quotes                         |

### /splash
Response:
```ts
{
  "Id": string;               // ID
  "Splash": string;           // text content (eg: "decymalizacja człowieka")
}
```

### /admincards
Response:
```ts
[
  {
    "Id": string;             // ID
    "Name": string;           // user name
    "Desc": string;           // user description (short)
    "Img": string;            // direct url to an image
    "DevBadge": bool;         // whether user should have a dev badge visible
    "AssignedUser": string;   // discord snowflake
  }, {...}
]
```

### /images
Response:
```ts
[
  {
    "Id": string;             // ID
    "Title": string;          // title of a given image
    "Description": string;    // description of a given image
    "Date": string;           // datetime w/ timezone (eg: "2022-02-25T10:23:54Z")
    "Place": string;          // place of photo capture (eg: "Poznań")
    "Link": string;           // direct url to an image
  }, {...}
]
```

### /quotes
Response:
```diff
- in development
```