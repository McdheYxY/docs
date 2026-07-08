# Source: https://gogs.io/api-reference/organizations/list-user-organizations

List user organizations

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/orgs \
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

users

/

{username}

/

orgs

List user organizations

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/orgs \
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

[​](https://gogs.io/api-reference/organizations/list-user-organizations#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/organizations/list-user-organizations#parameter-username)

username

string

required

Username

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/organizations/list-user-organizations#response-items-id)

id

integer

[​](https://gogs.io/api-reference/organizations/list-user-organizations#response-items-username)

username

string

[​](https://gogs.io/api-reference/organizations/list-user-organizations#response-items-full-name)

full\_name

string

[​](https://gogs.io/api-reference/organizations/list-user-organizations#response-items-avatar-url)

avatar\_url

string

[​](https://gogs.io/api-reference/organizations/list-user-organizations#response-items-description)

description

string

[​](https://gogs.io/api-reference/organizations/list-user-organizations#response-items-website)

website

string

[​](https://gogs.io/api-reference/organizations/list-user-organizations#response-items-location)

location

string

[List your organizations](https://gogs.io/api-reference/organizations/list-your-organizations) [Get an organization](https://gogs.io/api-reference/organizations/get-an-organization)

⌘I