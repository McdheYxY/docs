# Source: https://gogs.io/api-reference/administration/create-a-team

Create a team

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/orgs/{orgname}/teams \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>",
  "description": "<string>",
  "permission": "read"
}
'
```

201

```
{
  "id": 123,
  "name": "<string>",
  "description": "<string>"
}
```

POST

/

admin

/

orgs

/

{orgname}

/

teams

Create a team

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/orgs/{orgname}/teams \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>",
  "description": "<string>",
  "permission": "read"
}
'
```

201

```
{
  "id": 123,
  "name": "<string>",
  "description": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/create-a-team#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/create-a-team#parameter-orgname)

orgname

string

required

Organization name

#### Body

application/json

[​](https://gogs.io/api-reference/administration/create-a-team#body-name)

name

string

required

[​](https://gogs.io/api-reference/administration/create-a-team#body-description)

description

string

[​](https://gogs.io/api-reference/administration/create-a-team#body-permission)

permission

enum<string>

default:read

Available options:

`read`,

`write`,

`admin`

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/administration/create-a-team#response-id)

id

integer

[​](https://gogs.io/api-reference/administration/create-a-team#response-name)

name

string

[​](https://gogs.io/api-reference/administration/create-a-team#response-description)

description

string

[​](https://gogs.io/api-reference/administration/create-a-team#response-permission)

permission

enum<string>

Available options:

`read`,

`write`,

`admin`,

`owner`

[Create an organization](https://gogs.io/api-reference/administration/create-an-organization) [List all members of a team](https://gogs.io/api-reference/administration/list-all-members-of-a-team)

⌘I