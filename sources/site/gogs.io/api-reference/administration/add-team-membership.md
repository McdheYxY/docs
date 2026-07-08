# Source: https://gogs.io/api-reference/administration/add-team-membership

Add team membership

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/members/{username} \
  --header 'Authorization: <api-key>'
```

PUT

/

admin

/

teams

/

{teamid}

/

members

/

{username}

Add team membership

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/members/{username} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/add-team-membership#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/add-team-membership#parameter-teamid)

teamid

string

required

Team ID

[​](https://gogs.io/api-reference/administration/add-team-membership#parameter-username)

username

string

required

Username

#### Response

204

Team membership has been updated.

[List all members of a team](https://gogs.io/api-reference/administration/list-all-members-of-a-team) [Remove team membership](https://gogs.io/api-reference/administration/remove-team-membership)

⌘I