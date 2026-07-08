# Source: https://gogs.io/api-reference/issues/delete-a-milestone

Delete a milestone

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/milestones/{id} \
  --header 'Authorization: <api-key>'
```

DELETE

/

repos

/

{owner}

/

{repo}

/

milestones

/

{id}

Delete a milestone

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/milestones/{id} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/delete-a-milestone#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/delete-a-milestone#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/delete-a-milestone#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/delete-a-milestone#parameter-id)

id

string

required

Milestone ID

#### Response

204

The resource has been successfully deleted.

[Edit a milestone](https://gogs.io/api-reference/issues/edit-a-milestone) [Search for users](https://gogs.io/api-reference/users/search-for-users)

Ctrl+I