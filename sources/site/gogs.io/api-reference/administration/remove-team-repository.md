# Source: https://gogs.io/api-reference/administration/remove-team-repository

Remove team repository

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/repos/{reponame} \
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

repos

/

{reponame}

Remove team repository

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/admin/teams/{teamid}/repos/{reponame} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/remove-team-repository#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/remove-team-repository#parameter-teamid)

teamid

string

required

Team ID

[​](https://gogs.io/api-reference/administration/remove-team-repository#parameter-reponame)

reponame

string

required

Repository name

#### Response

204

The resource has been successfully deleted.

[Add or update team repository](https://gogs.io/api-reference/administration/add-or-update-team-repository) [Render a Markdown document](https://gogs.io/api-reference/miscellaneous/render-a-markdown-document)

⌘I