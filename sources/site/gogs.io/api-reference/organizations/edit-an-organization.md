# Source: https://gogs.io/api-reference/organizations/edit-an-organization

Edit an organization

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/orgs/{orgname} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "full_name": "<string>",
  "description": "<string>",
  "website": "<string>",
  "location": "<string>"
}
'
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

PATCH

/

orgs

/

{orgname}

Edit an organization

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/orgs/{orgname} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "full_name": "<string>",
  "description": "<string>",
  "website": "<string>",
  "location": "<string>"
}
'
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

[​](https://gogs.io/api-reference/organizations/edit-an-organization#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/organizations/edit-an-organization#parameter-orgname)

orgname

string

required

Organization name

#### Body

application/json

[​](https://gogs.io/api-reference/organizations/edit-an-organization#body-full-name)

full\_name

string

[​](https://gogs.io/api-reference/organizations/edit-an-organization#body-description)

description

string

[​](https://gogs.io/api-reference/organizations/edit-an-organization#body-website)

website

string

[​](https://gogs.io/api-reference/organizations/edit-an-organization#body-location)

location

string

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/organizations/edit-an-organization#response-id)

id

integer

[​](https://gogs.io/api-reference/organizations/edit-an-organization#response-username)

username

string

[​](https://gogs.io/api-reference/organizations/edit-an-organization#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/organizations/edit-an-organization#response-avatar-url)

avatar\_url

string

[​](https://gogs.io/api-reference/organizations/edit-an-organization#response-description)

description

string

[​](https://gogs.io/api-reference/organizations/edit-an-organization#response-website)

website

string

[​](https://gogs.io/api-reference/organizations/edit-an-organization#response-location)

location

string

[Get an organization](https://gogs.io/api-reference/organizations/get-an-organization) [List teams of an organization](https://gogs.io/api-reference/organizations/list-teams-of-an-organization)

⌘I