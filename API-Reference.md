Here is the API reference.

# Users

1. [[Get a single user|get-a-single-user]]
2. [[Get the authenticated user|get-the-authenticated-user]]
3. [[Update the authenticated user|update-the-authenticated-user]]
4. [[Get all users|get-all-users]]

## Get a single user

```
GET api/users/:username
```

###### Response header

```
Status: 200 OK
```

###### Response

```json
{
  "username": "gruikos",
  "id": "e4cb8cb6-9ac6-11e5-8f09-d43d7ef32719",
  "url": "https://gruik.io/api/users/gruikos",
  "html_url": "https://gruik.io/gruikos",
  "notes_url": "https://gruik.io/api/users/gruikos/notes",
  "public_notes": 13,
  "created_at": "2008-01-14T04:33:35Z",
  "updated_at": "2008-01-14T04:33:35Z"
}
```

## Get the authenticated user

```
GET api/user
```

###### Response header

```
Status: 200 OK
```

###### Response

```json
{
  "username": "gruikos",
  "id": "e4cb8cb6-9ac6-11e5-8f09-d43d7ef32719",
  "url": "https://gruik.io/api/users/gruikos",
  "html_url": "https://gruik.io/gruikos",
  "notes_url": "https://gruik.io/api/users/gruikos/notes",
  "email": "gruikos@gruik.io",
  "public_notes": 13,
  "created_at": "2008-01-14T04:33:35Z",
  "updated_at": "2008-01-14T04:33:35Z",
  "private_notes": 5
}
```

## Update the authenticated user

## Get all users

# Notes