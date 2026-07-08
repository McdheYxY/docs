# Source: https://gogs.io/api-reference/users/add-email-addresses

Add email addresses

cURL

```
curl --request POST \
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

POST

/

user

/

emails

Add email addresses

cURL

```
curl --request POST \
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

[​](https://gogs.io/api-reference/users/add-email-addresses#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

application/json

[​](https://gogs.io/api-reference/users/add-email-addresses#body-emails)

emails

string<email>\[\]

required

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/users/add-email-addresses#response-items-email)

email

string<email>

[​](https://gogs.io/api-reference/users/add-email-addresses#response-items-verified)

verified

boolean

[​](https://gogs.io/api-reference/users/add-email-addresses#response-items-primary)

primary

boolean

[List email addresses](https://gogs.io/api-reference/users/list-email-addresses) [Delete email addresses](https://gogs.io/api-reference/users/delete-email-addresses)

⌘I