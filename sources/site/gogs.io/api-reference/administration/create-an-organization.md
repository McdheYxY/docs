# Source: https://gogs.io/api-reference/administration/create-an-organization

Create an organization

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/users/{username}/orgs \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "username": "<string>",
  "full_name": "<string>",
  "description": "<string>",
  "website": "<string>",
  "location": "<string>"
}
'
```

201

```
{
  "id": 123,
  "username": "<string>",
  "full_name": "<string>",
  "avatar_url": "<string>",
  "description": "<string>",
  "website": "<string>",
  "location": "<string>"
}
```

POST

/

admin

/

users

/

{username}

/

orgs

Create an organization

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/users/{username}/orgs \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "username": "<string>",
  "full_name": "<string>",
  "description": "<string>",
  "website": "<string>",
  "location": "<string>"
}
'
```

201

```
{
  "id": 123,
  "username": "<string>",
  "full_name": "<string>",
  "avatar_url": "<string>",
  "description": "<string>",
  "website": "<string>",
  "location": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/create-an-organization#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/create-an-organization#parameter-username)

username

string

required

Username

#### Body

application/json

[​](https://gogs.io/api-reference/administration/create-an-organization#body-username)

username

string

required

[​](https://gogs.io/api-reference/administration/create-an-organization#body-full-name)

full\_name

string

[​](https://gogs.io/api-reference/administration/create-an-organization#body-description)

description

string

[​](https://gogs.io/api-reference/administration/create-an-organization#body-website)

website

string

[​](https://gogs.io/api-reference/administration/create-an-organization#body-location)

location

string

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/administration/create-an-organization#response-id)

id

integer

[​](https://gogs.io/api-reference/administration/create-an-organization#response-username)

username

string

[​](https://gogs.io/api-reference/administration/create-an-organization#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/administration/create-an-organization#response-avatar-url)

avatar\_url

string

[​](https://gogs.io/api-reference/administration/create-an-organization#response-description)

description

string

[​](https://gogs.io/api-reference/administration/create-an-organization#response-website)

website

string

[​](https://gogs.io/api-reference/administration/create-an-organization#response-location)

location

string

[Create a repository for a user](https://gogs.io/api-reference/administration/create-a-repository-for-a-user) [Create a team](https://gogs.io/api-reference/administration/create-a-team)

Ctrl+I