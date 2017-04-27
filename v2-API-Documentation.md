This page describes the whole JSON REST API. All the endpoints are located under `/api/v2/`.

# Authentication

All the endpoints are protected behind JWT authentication. You first will need to create a session by using the following endpoint:

## `POST /api/v2/sessions/`

Creates a session JSON web token signed by the application. With `/api/v2/streams`, these are the only unprotected endpoint for a configured application (note that `/api/v2/streams` require a valid JWT with the stream as well).

### Required body

```
username: (string) a valid username
password: (string) password for the user
```

### Response

```
username: (string) logged in username
_id:      (id)     logged in user
token:    (string) signed JSON webtoken to use in Authorization header
```

## Usage

To authorize your user, you need to provide an `Authorization` header like this:

```
Authorization: Bearer <session_token>
```

# Artists

(protected, authorization required)

## `GET /api/v2/artists`

### Params

```
sort:      (string?) optionally sort by field specified by this value.
direction: (string?) sort order for the sort field. Either `asc` or `desc`
limit:     (number?) maximum amount of artists to return. Max and default is 500.
name:      (string?) show only artists with matching name
_id:       (id?)     show only artist with this id
```

### Response

```
[
  _id:  (id)     artist's db id
  name: (string) artist's name
]
```

## `GET /api/v2/artists/:id`

### URL param

```
id: artist database id to look for
```
### Response

```
_id:  (id)     artist's db id
name: (string) artist's name
```

