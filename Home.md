![Cahoots.pw - Architecture](https://raw.githubusercontent.com/akoenig/cahoots-backend/docs/architecture.png?token=AANujkKwSHjQ7V4mNCezdRbCFj_PmaR-ks5UnUVcwA%3D%3D)

## RESTful API

### `GET /persons`

Will return an array with all persons who has at least one `cahoots` relation.

#### Response

```json
[
    {
        "id": "<uuid>",
        "name": "The person's name",
        "name_info": "<url>"
    },
    ...
]
```

### `GET /persons/:id`

Will return one person dataset (by a given id).

#### Response

```json
    {
        "id": "<uuid>",
        "name": "The person's name",
        "name_info": "<url>"
    }
```