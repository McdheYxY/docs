# Source: https://gogs.io/api-reference/users/list-email-addresses

List email addresses

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/emails \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "email": "jsmith@example.com",
    "verified": true,
    "primary": true
  }
]
```

GET

/

user

/

emails

List email addresses

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/emails \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "email": "jsmith@example.com",
    "verified": true,
    "primary": true
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/users/list-email-addresses#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Response

200 - application/json

Success

[​](https://gogs.io/api-reference/users/list-email-addresses#response-items-email)

email

string<email>

[​](https://gogs.io/api-reference/users/list-email-addresses#response-items-verified)

verified

boolean

[​](https://gogs.io/api-reference/users/list-email-addresses#response-items-primary)

primary

boolean

[Create an access token](https://gogs.io/api-reference/users/create-an-access-token) [Add email addresses](https://gogs.io/api-reference/users/add-email-addresses)

⌘I