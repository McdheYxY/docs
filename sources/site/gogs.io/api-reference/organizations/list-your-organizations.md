# Source: https://gogs.io/api-reference/organizations/list-your-organizations

List your organizations

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/orgs \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "username": "<string>",
    "full_name": "<string>",
    "avatar_url": "<string>",
    "description": "<string>",
    "website": "<string>",
    "location": "<string>"
  }
]
```

GET

/

user

/

orgs

List your organizations

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/orgs \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "username": "<string>",
    "full_name": "<string>",
    "avatar_url": "<string>",
    "description": "<string>",
    "website": "<string>",
    "location": "<string>"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/organizations/list-your-organizations#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Response

200 - application/json

Success

[​](https://gogs.io/api-reference/organizations/list-your-organizations#response-items-id)

id

integer

[​](https://gogs.io/api-reference/organizations/list-your-organizations#response-items-username)

username

string

[​](https://gogs.io/api-reference/organizations/list-your-organizations#response-items-full-name)

full\_name

string

[​](https://gogs.io/api-reference/organizations/list-your-organizations#response-items-avatar-url)

avatar\_url

string

[​](https://gogs.io/api-reference/organizations/list-your-organizations#response-items-description)

description

string

[​](https://gogs.io/api-reference/organizations/list-your-organizations#response-items-website)

website

string

[​](https://gogs.io/api-reference/organizations/list-your-organizations#response-items-location)

location

string

[Create an organization](https://gogs.io/api-reference/organizations/create-an-organization-for-user) [List user organizations](https://gogs.io/api-reference/organizations/list-user-organizations)

⌘I