# Source: https://gogs.io/api-reference/repositories/delete-a-repository

Delete a repository

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo} \
  --header 'Authorization: <api-key>'
```

DELETE

/

repos

/

{owner}

/

{repo}

Delete a repository

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/delete-a-repository#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/delete-a-repository#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/delete-a-repository#parameter-repo)

repo

string

required

Repository name

#### Response

204

The resource has been successfully deleted.

[Get a repository](https://gogs.io/api-reference/repositories/get-a-repository) [Edit issue tracker settings](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings)

⌘I