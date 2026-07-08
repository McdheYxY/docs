# Source: https://gogs.io/api-reference/administration/delete-a-user

Delete a user

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/admin/users/{username} \
  --header 'Authorization: <api-key>'
```

DELETE

/

admin

/

users

/

{username}

Delete a user

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/admin/users/{username} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/delete-a-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/delete-a-user#parameter-username)

username

string

required

Username

#### Response

204

The resource has been successfully deleted.

[Edit an existing user](https://gogs.io/api-reference/administration/edit-an-existing-user) [Create a public key for a user](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user)

⌘I