![Cahoots.pw - Architecture](http://germantil.de/~cyph/architecture.png)

## RESTful API

### Persons

#### `GET /persons`

Will return an array with all persons who has at least one `cahoots` relation.

##### Response example

```json
[
    {
        "id": "43a9f7b8-cd19-4a36-a2e0-9a0c021fda15",
        "name": "Matthias Naß",
        "name_info": "http://de.wikipedia.org/wiki/Matthias_Na%C3%9F",
    },
    {
        "id": "b8af43b6-5598-4c49-a6fa-28fecb3c6d21",
        "name": "Michael Thumann",
        "name_info": "http://de.wikipedia.org/wiki/Michael_Thumann",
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
    "name_info": "http://de.wikipedia.org/wiki/Matthias_Na%C3%9F",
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
    "_id": "8127899a-a987-4a08-975d-273220a95f6c",
    "_rev": "1-a70ac98f6379aca6e45a602ece8d9c28",
    "name": "André König",
    "info": "http://andrekoenig.info"
}
```

### Cahoots

#### `GET /cahoots?personId=<id>`

Returns all _cahoots_ by a given `personId` (as an array).

##### Response example

```json
[
    {
        "name": "Transatlantic Academy",
        "more_info": "http://de.wikipedia.org/wiki/Transatlantic_Academy",
        "src": "http://web.archive.org/web/20140503154513/http://www.transatlanticacademy.org/user/78"
    },
    {
        "name": "Institut für Auslandsbeziehungen",
        "more_info": "http://de.wikipedia.org/wiki/Aspen_Institut",
        "src": "http://web.archive.org/web/20140503162745/http://www.ifa.de/website/suche.html?tx_indexedsearch[sword]=NA%C3%9F&tx_indexedsearch[sections]=0&tx_indexedsearch[submit_button]=Search&search=Suchen"
    },
    {
        "name": "Atlantik-Brücke",
        "more_info": "http://de.wikipedia.org/wiki/Atlantik-Br%C3%BCcke",
        "src": "http://www.atlantik-bruecke.org/service/dokumente/jahresbericht-2008-2009.pdf"
    },
    {
        "name": "(Teilnehmer) Bilderberg Konferenz",
        "more_info": "https://en.wikipedia.org/wiki/Bilderberg_Group",
        "src": "http://web.archive.org/web/20140825160809/https://www.lobbycontrol.de/2007/05/vor-g8-bilderberg-elitentreffen-in-istanbul/"
    }
]
```

