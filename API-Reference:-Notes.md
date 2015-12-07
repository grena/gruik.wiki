1. [List notes](#list-notes)
2. [Get a single note](#get-a-single-note)
3. [Create a note](#create-a-note)
4. [Edit a note](#edit-a-note)

## List notes


List a user's notes:

```
GET api/users/:username/notes
```

List the authenticated user's notes or if called anonymously, this will return all public notes:

```
GET api/notes
```

List all public notes:

```
GET api/notes/public
```

###### Response header

```
Status: 200 OK
Link: <https://gruik.io/api/resource?page=2>; rel="next",
      <https://gruik.io/api/resource?page=5>; rel="last"
```

###### Response

```json
[
  {
    "url": "https://gruik.io/api/notes/e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
    "id": "e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
    "title": "My first hello world",
    "content": "#Hello world!",
    "owner": {
      "username": "gruikos",
      "id": "e4cb8cb6-9ac6-11e5-8f09-d43d7ef32719",
      "url": "https://gruik.io/api/users/gruikos",
      "html_url": "https://gruik.io/gruikos",
      "notes_url": "https://gruik.io/api/users/gruikos/notes",
      "public_notes": 13,
      "created_at": "2008-01-14T04:33:35Z",
      "updated_at": "2008-01-14T04:33:35Z"
    },
    "html_url": "https://gruik.io/notes/e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
    "created_at": "2010-04-14T02:15:15Z",
    "updated_at": "2011-06-20T11:34:15Z"
  }
]
```

## Get a single note

```
GET api/notes/:id
```

###### Response header

```
Status: 200 OK
```

###### Response

```json
{
  "url": "https://gruik.io/api/notes/e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
  "id": "e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
  "title": "My first hello world",
  "content": "#Hello world!",
  "owner": {
    "username": "gruikos",
    "id": "e4cb8cb6-9ac6-11e5-8f09-d43d7ef32719",
    "url": "https://gruik.io/api/users/gruikos",
    "html_url": "https://gruik.io/gruikos",
    "notes_url": "https://gruik.io/api/users/gruikos/notes",
    "public_notes": 13,
    "created_at": "2008-01-14T04:33:35Z",
    "updated_at": "2008-01-14T04:33:35Z"
  },
  "html_url": "https://gruik.io/notes/e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
  "created_at": "2010-04-14T02:15:15Z",
  "updated_at": "2011-06-20T11:34:15Z"
}
```

## Create a note

```
POST /gists
```

###### Input

| **Name**  | **Type** | **Description**                               |
|-----------|----------|-----------------------------------------------|
| `content` | `string` | **Required.** The markdown content of the note. |
| `title`   | `string` | Title of the note.                            |

If no `title` is provided, title will be the unique UUID that will be generated on creation.

```json
{
  "content": "#First chapter",
  "title": "My small note"
}
```

###### Response header

```
Status: 201 Created
Location: https://gruik.io/api/notes/e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719
```

###### Response

```json
{
  "url": "https://gruik.io/api/notes/e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
  "id": "e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
  "title": "My small note",
  "content": "#First chapter",
  "owner": {
    "username": "gruikos",
    "id": "e4cb8cb6-9ac6-11e5-8f09-d43d7ef32719",
    "url": "https://gruik.io/api/users/gruikos",
    "html_url": "https://gruik.io/gruikos",
    "notes_url": "https://gruik.io/api/users/gruikos/notes",
    "public_notes": 13,
    "created_at": "2008-01-14T04:33:35Z",
    "updated_at": "2008-01-14T04:33:35Z"
  },
  "html_url": "https://gruik.io/notes/e4cz8cb6-az3r-11e5-gr3n-d43d7ef32719",
  "created_at": "2010-04-14T02:15:15Z",
  "updated_at": "2011-06-20T11:34:15Z"
}
```

## Edit a note

Work in progress section :wrench: 