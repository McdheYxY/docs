# Source: https://gogs.io/api-reference/administration/list-all-members-of-a-team

List all members of a team

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/members \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  }
]
```

GET

/

admin

/

teams

/

{teamid}

/

members

List all members of a team

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/members \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/list-all-members-of-a-team#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/list-all-members-of-a-team#parameter-teamid)

teamid

string

required

Team ID

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/administration/list-all-members-of-a-team#response-items-id)

id

integer

[​](https://gogs.io/api-reference/administration/list-all-members-of-a-team#response-items-username)

username

string

[​](https://gogs.io/api-reference/administration/list-all-members-of-a-team#response-items-login)

login

string

Alias of username for GitHub API compatibility

[​](https://gogs.io/api-reference/administration/list-all-members-of-a-team#response-items-full-name)

full\_name

string

[​](https://gogs.io/api-reference/administration/list-all-members-of-a-team#response-items-email)

email

string<email>

[​](https://gogs.io/api-reference/administration/list-all-members-of-a-team#response-items-avatar-url)

avatar\_url

string

[Create a team](https://gogs.io/api-reference/administration/create-a-team) [Add team membership](https://gogs.io/api-reference/administration/add-team-membership)

⌘I