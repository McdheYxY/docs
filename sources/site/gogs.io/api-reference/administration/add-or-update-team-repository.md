# Source: https://gogs.io/api-reference/administration/add-or-update-team-repository

Add or update team repository

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/repos/{reponame} \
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

repos

/

{reponame}

Add or update team repository

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/repos/{reponame} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/add-or-update-team-repository#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/add-or-update-team-repository#parameter-teamid)

teamid

string

required

Team ID

[​](https://gogs.io/api-reference/administration/add-or-update-team-repository#parameter-reponame)

reponame

string

required

Repository name

#### Response

204

Team repository has been updated.

[Remove team membership](https://gogs.io/api-reference/administration/remove-team-membership) [Remove team repository](https://gogs.io/api-reference/administration/remove-team-repository)

⌘I