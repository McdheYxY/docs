# Source: https://gogs.io/api-reference/organizations/list-teams-of-an-organization

List teams of an organization

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/orgs/{orgname}/teams \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "name": "<string>",
    "description": "<string>"
  }
]
```

GET

/

orgs

/

{orgname}

/

teams

List teams of an organization

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/orgs/{orgname}/teams \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "name": "<string>",
    "description": "<string>"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/organizations/list-teams-of-an-organization#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/organizations/list-teams-of-an-organization#parameter-orgname)

orgname

string

required

Organization name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/organizations/list-teams-of-an-organization#response-items-id)

id

integer

[​](https://gogs.io/api-reference/organizations/list-teams-of-an-organization#response-items-name)

name

string

[​](https://gogs.io/api-reference/organizations/list-teams-of-an-organization#response-items-description)

description

string

[​](https://gogs.io/api-reference/organizations/list-teams-of-an-organization#response-items-permission)

permission

enum<string>

Available options:

`read`,

`write`,

`admin`,

`owner`

[Edit an organization](https://gogs.io/api-reference/organizations/edit-an-organization) [Create a new user](https://gogs.io/api-reference/administration/create-a-new-user)

⌘I