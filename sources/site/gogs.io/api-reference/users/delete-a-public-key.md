# Source: https://gogs.io/api-reference/users/delete-a-public-key

Delete a public key

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/user/keys/{id} \
  --header 'Authorization: <api-key>'
```

DELETE

/

user

/

keys

/

{id}

Delete a public key

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/user/keys/{id} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/users/delete-a-public-key#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/delete-a-public-key#parameter-id)

id

string

required

Key ID

#### Response

204

The resource has been successfully deleted.

[Get a single public key](https://gogs.io/api-reference/users/get-a-single-public-key) [List your public keys](https://gogs.io/api-reference/users/list-your-public-keys)

⌘I