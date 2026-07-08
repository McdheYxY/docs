# Source: https://gogs.io/api-reference/administration/remove-team-membership

Remove team membership

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/members/{username} \
  --header 'Authorization: <api-key>'
```

DELETE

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

Remove team membership

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/members/{username} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/remove-team-membership#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/remove-team-membership#parameter-teamid)

teamid

string

required

Team ID

[​](https://gogs.io/api-reference/administration/remove-team-membership#parameter-username)

username

string

required

Username

#### Response

204

The resource has been successfully deleted.

[Add team membership](https://gogs.io/api-reference/administration/add-team-membership) [Add or update team repository](https://gogs.io/api-reference/administration/add-or-update-team-repository)

Ctrl+I