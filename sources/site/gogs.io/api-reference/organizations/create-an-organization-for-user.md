# Source: https://gogs.io/api-reference/organizations/create-an-organization-for-user

Create an organization

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/user/orgs \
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

user

/

orgs

Create an organization

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/user/orgs \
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

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

application/json

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#body-username)

username

string

required

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#body-full-name)

full\_name

string

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#body-description)

description

string

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#body-website)

website

string

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#body-location)

location

string

#### Response

201

application/json

Organization created successfully.

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#response-id)

id

integer

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#response-username)

username

string

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#response-avatar-url)

avatar\_url

string

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#response-description)

description

string

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#response-website)

website

string

[​](https://gogs.io/api-reference/organizations/create-an-organization-for-user#response-location)

location

string

[Create a public key](https://gogs.io/api-reference/users/create-a-public-key) [List your organizations](https://gogs.io/api-reference/organizations/list-your-organizations)

⌘I