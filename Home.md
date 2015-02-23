![Cahoots.pw - Architecture](http://germantil.de/~cyph/architecture.png)

## RESTful API

Endpoint: `https://api.cahoots.pw/v1`

### Persons

#### `GET /persons`

Will return an array with all persons.

##### Response example

```json
[
    {
        "id": "43a9f7b8-cd19-4a36-a2e0-9a0c021fda15",
        "name": "Matthias Naß",
        "info": "http://de.wikipedia.org/wiki/Matthias_Na%C3%9F",
        "cahoots": [
            {"organization": "id-of-the-organization", "source": "proof-of-this-connection", "role": "the-role-in-this-organization"},
            {"organization": "id-of-the-organization", "source": "proof-of-this-connection", "role": "the-role-in-this-organization"}
        ]
    },
    {
        "id": "b8af43b6-5598-4c49-a6fa-28fecb3c6d21",
        "name": "Michael Thumann",
        "info": "http://de.wikipedia.org/wiki/Michael_Thumann",
        "cahoots": [
            {"organization": "id-of-the-organization", "source": "proof-of-this-connection", "role": "the-role-in-this-organization"},
            {"organization": "id-of-the-organization", "source": "proof-of-this-connection", "role": "the-role-in-this-organization"},
            {"organization": "id-of-the-organization", "source": "proof-of-this-connection", "role": "the-role-in-this-organization"},
            {"organization": "id-of-the-organization", "source": "proof-of-this-connection", "role": "the-role-in-this-organization"}
        ]
    }
]
```

#### `GET /persons/:id`

Will return one person dataset (by a given id).

##### Response example

```json
{
    "id": "43a9f7b8-cd19-4a36-a2e0-9a0c021fda15",
    "name": "Matthias Naß",
    "info": "http://de.wikipedia.org/wiki/Matthias_Na%C3%9F",
    "cahoots": [
        {"organization": "id-of-the-organization", "source": "proof-of-this-connection", "role": "the-role-in-this-organization"},
        {"organization": "id-of-the-organization", "source": "proof-of-this-connection", "role": "the-role-in-this-organization"}
    ]
}
```
#### `POST /persons`

Will create a new person entry.

##### Example: Request body

```json
{
    "name": "André König",
    "info": "http://andrekoenig.info"
}
```

##### Example: Response body

```json
{
    "id": "a70ac98f6379aca6e45a602ece8d9c28",
    "name": "André König",
    "info": "http://andrekoenig.info"
}
```

### Organizations

#### `GET /organizations`

Returns all _organizations_.

##### Response example

```json
[
    {
        "name": "Münchner Sicherheitskonferenz",
        "info": "http://de.wikipedia.org/wiki/M%C3%BCnchner_Sicherheitskonferenz",,
        "id": "00c17ecf89675b3dc18a8baf04f722377631c0c2"
    },
    {
        "name": "Stiftung Pro Justitia",
        "info": "http://de.wikipedia.org/wiki/Stiftung_Pro_Justitia",
        "id": "02d9ea1d2e5a25b58c6919785af2544b144e2eb5"
    },
    {
        "name": "Valdai Discussion Club",
        "info": "http://en.wikipedia.org/wiki/Valdai_International_Discussion_Club",
        "id": "16025162581bd47bb1b8acab725e42c16f75c840"
    }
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
    "name": "Hochschule Bremen",
    "info": "http://hs-bremen.de"
}
```

##### Example: Response body

```json
{
    "id": "6dbaddff3b93faca4653b8ed58b47fccb54227ff",
    "name": "Hochschule Bremen",
    "info": "http://hs-bremen.de"
}
```