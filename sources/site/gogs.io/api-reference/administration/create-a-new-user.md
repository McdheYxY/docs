# Source: https://gogs.io/api-reference/administration/create-a-new-user

Create a new user

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/users \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "username": "<string>",
  "email": "jsmith@example.com",
  "source_id": 123,
  "login_name": "<string>",
  "full_name": "<string>",
  "password": "<string>",
  "send_notify": true
}
'
```

201

```
{
  "id": 123,
  "username": "<string>",
  "login": "<string>",
  "full_name": "<string>",
  "email": "jsmith@example.com",
  "avatar_url": "<string>"
}
```

POST

/

admin

/

users

Create a new user

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/users \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "username": "<string>",
  "email": "jsmith@example.com",
  "source_id": 123,
  "login_name": "<string>",
  "full_name": "<string>",
  "password": "<string>",
  "send_notify": true
}
'
```

201

```
{
  "id": 123,
  "username": "<string>",
  "login": "<string>",
  "full_name": "<string>",
  "email": "jsmith@example.com",
  "avatar_url": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/create-a-new-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

application/json

[​](https://gogs.io/api-reference/administration/create-a-new-user#body-username)

username

string

required

[​](https://gogs.io/api-reference/administration/create-a-new-user#body-email)

email

string<email>

required

[​](https://gogs.io/api-reference/administration/create-a-new-user#body-source-id)

source\_id

integer

[​](https://gogs.io/api-reference/administration/create-a-new-user#body-login-name)

login\_name

string

[​](https://gogs.io/api-reference/administration/create-a-new-user#body-full-name)

full\_name

string

[​](https://gogs.io/api-reference/administration/create-a-new-user#body-password)

password

string

[​](https://gogs.io/api-reference/administration/create-a-new-user#body-send-notify)

send\_notify

boolean

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/administration/create-a-new-user#response-id)

id

integer

[​](https://gogs.io/api-reference/administration/create-a-new-user#response-username)

username

string

[​](https://gogs.io/api-reference/administration/create-a-new-user#response-login)

login

string

Alias of username for GitHub API compatibility

[​](https://gogs.io/api-reference/administration/create-a-new-user#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/administration/create-a-new-user#response-email)

email

string<email>

[​](https://gogs.io/api-reference/administration/create-a-new-user#response-avatar-url)

avatar\_url

string

[List teams of an organization](https://gogs.io/api-reference/organizations/list-teams-of-an-organization) [Edit an existing user](https://gogs.io/api-reference/administration/edit-an-existing-user)

⌘I