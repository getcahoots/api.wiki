![Cahoots.pw - Architecture](http://germantil.de/~cyph/architecture.png)

## RESTful API

Endpoint: `https://api.cahoots.pw/v1`

### Persons

#### `GET /persons`

Will return an array with all persons.

##### Response example

```cjson
[
    {
        "name": "Claus Kleber",
        "info": "http://de.wikipedia.org/wiki/Claus_Kleber",
        "cahoots": [
            {
                "organization": "6f5d0bdd2bd5b2d158cf60b0d89f51e059e85b05",
                "source": "https://de.wikipedia.org/wiki/Claus_Kleber#Leben"
            },
            {
                "organization": "d8870d0a214850fa4a3e3442dd7f27fbd7bf5b90",
                "source": "https://de.wikipedia.org/wiki/Claus_Kleber#Leben"
            },
            {
                "organization": "9813021f500c688e6a91d01dee718bc7ed8953ab",
                "source": "https://www.securityconference.de/veranstaltungen/munich-security-conference/msc-2010/teilnehmer/",
                "role": "Teilnehmer"
            }
        ],
        "modified": 1424620211,
        "created": 1424620211,
        "id": "03f633535c5980522c92ccd8a6fbe07849458232"
    },
    {
        "name": "Matthias Krupa",
        "info": "http://web.archive.org/web/20130409015817/http://www.buildingeurope.eu/de/referenten/matthias-krupa.120/",
        "cahoots": [
            {
                "organization": "bbfcae626df3755c2f03e5c4d37039e884248e27",
                "source": "http://web.archive.org/web/20130409015817/http://www.buildingeurope.eu/de/referenten/matthias-krupa.120/"
            }
        ],
        "modified": 1424620211,
        "created": 1424620211,
        "id": "05842c3695aa0c9b579338a6d930ed1c70d1c412"
    },
    // ...
]
```

#### `GET /persons/:id`

Will return one person dataset (by a given id).

##### Response example

```json
    {
        "name": "Matthias Krupa",
        "info": "http://web.archive.org/web/20130409015817/http://www.buildingeurope.eu/de/referenten/matthias-krupa.120/",
        "cahoots": [
            {
                "organization": "bbfcae626df3755c2f03e5c4d37039e884248e27",
                "source": "http://web.archive.org/web/20130409015817/http://www.buildingeurope.eu/de/referenten/matthias-krupa.120/"
            }
        ],
        "modified": 1424620211,
        "created": 1424620211,
        "id": "05842c3695aa0c9b579338a6d930ed1c70d1c412"
    }
```
#### `POST /persons`

Will create a new person entry.

##### Example: Request body

```json
{
    "name": "André König",
    "info": "http://andrekoenig.info",
    "cahoots": [
        {"organization": "58b1a1a19a4365df2fa509092cd6567192306699", "source": "http://cahoots.pw/team", "role": "Software Engineer"}
    ]
}
```

##### Example: Response body

```json
{
    "id": "a70ac98f6379aca6e45a602ece8d9c28",
    "name": "André König",
    "info": "http://andrekoenig.info",
    "cahoots": [
        {"organization": "58b1a1a19a4365df2fa509092cd6567192306699", "source": "http://cahoots.pw/team", "role": "Software Engineer"}
    ]
}
```

### Organizations

#### `GET /organizations`

Returns all _organizations_.

##### Response example

```cjson
[
    {
        "name": "Industriellenvereinigung (IV)",
        "info": "http://de.wikipedia.org/wiki/Industriellenvereinigung",
        "modified": 1424615619,
        "created": 1424615619,
        "id": "0257e9918a24e15c7b217c6bb9ddd95a1bbaba53"
    },
    {
        "name": "Trilaterale Kommission",
        "info": "http://de.wikipedia.org/wiki/Trilaterale_Kommission",
        "modified": 1424615619,
        "created": 1424615619,
        "id": "0341875b60fb5f9a5cf0ecfa00cb0a4750a2d54c"
    },
    {
        "name": "European Council on Foreign Relations",
        "info": "http://de.wikipedia.org/wiki/Stiftung_Pro_Justitia",
        "modified": 1424615619,
        "created": 1424615619,
        "id": "05bd4a8b94df122fcd88b49ecc231337e864c91b"
    },
    // ...
]
```

#### `GET /organizations/:id`

Returns an _organization_ by a given id.

##### Response example

```json
    {
        "name": "Valdai Discussion Club",
        "info": "http://en.wikipedia.org/wiki/Valdai_International_Discussion_Club",
        "id": "16025162581bd47bb1b8acab725e42c16f75c840"
    }
```

#### `GET /organizations?ids=id0,id1`

Returns multiple _organizations_ by id.

##### Response example

`GET /organizations?ids=16025162581bd47bb1b8acab725e42c16f75c840,02d9ea1d2e5a25b58c6919785af2544b144e2eb5`

```json
[
    {
        "name": "Valdai Discussion Club",
        "info": "http://en.wikipedia.org/wiki/Valdai_International_Discussion_Club",
        "id": "16025162581bd47bb1b8acab725e42c16f75c840"
    },
    {
        "name": "Stiftung Pro Justitia",
        "info": "http://de.wikipedia.org/wiki/Stiftung_Pro_Justitia",
        "id": "02d9ea1d2e5a25b58c6919785af2544b144e2eb5"
    }
]
```
#### `POST /organizations`

Will create a new organization entry.

##### Example: Request body

```json
{
    "name": "Cahoots",
    "info": "http://cahoots.pw"
}
```

##### Example: Response body

```json
{
    "id": "58b1a1a19a4365df2fa509092cd6567192306699",
    "name": "Cahoots",
    "info": "http://cahoots.pw"
}
```