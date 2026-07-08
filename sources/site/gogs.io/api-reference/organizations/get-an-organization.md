# Source: https://gogs.io/api-reference/organizations/get-an-organization

Get an organization

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/orgs/{orgname} \
  --header 'Authorization: <api-key>'
```

200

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

GET

/

orgs

/

{orgname}

Get an organization

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/orgs/{orgname} \
  --header 'Authorization: <api-key>'
```

200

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

[​](https://gogs.io/api-reference/organizations/get-an-organization#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/organizations/get-an-organization#parameter-orgname)

orgname

string

required

Organization name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/organizations/get-an-organization#response-id)

id

integer

[​](https://gogs.io/api-reference/organizations/get-an-organization#response-username)

username

string

[​](https://gogs.io/api-reference/organizations/get-an-organization#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/organizations/get-an-organization#response-avatar-url)

avatar\_url

string

[​](https://gogs.io/api-reference/organizations/get-an-organization#response-description)

description

string

[​](https://gogs.io/api-reference/organizations/get-an-organization#response-website)

website

string

[​](https://gogs.io/api-reference/organizations/get-an-organization#response-location)

location

string

[List user organizations](https://gogs.io/api-reference/organizations/list-user-organizations) [Edit an organization](https://gogs.io/api-reference/organizations/edit-an-organization)

Ctrl+I