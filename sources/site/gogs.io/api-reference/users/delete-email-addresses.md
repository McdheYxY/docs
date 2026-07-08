# Source: https://gogs.io/api-reference/users/delete-email-addresses

Delete email addresses

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/user/emails \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "emails": [
    "jsmith@example.com"
  ]
}
'
```

DELETE

/

user

/

emails

Delete email addresses

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/user/emails \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "emails": [
    "jsmith@example.com"
  ]
}
'
```

#### Authorizations

[​](https://gogs.io/api-reference/users/delete-email-addresses#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

application/json

[​](https://gogs.io/api-reference/users/delete-email-addresses#body-emails)

emails

string<email>\[\]

required

#### Response

204

The resource has been successfully deleted.

[Add email addresses](https://gogs.io/api-reference/users/add-email-addresses) [List followers of a user](https://gogs.io/api-reference/users/list-followers-of-a-user)

Ctrl+I