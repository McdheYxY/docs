# Source: https://gogs.io/api-reference/repositories/mirror-sync

Mirror sync

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/mirror-sync \
  --header 'Authorization: <api-key>'
```

POST

/

repos

/

{owner}

/

{repo}

/

mirror-sync

Mirror sync

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/mirror-sync \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/mirror-sync#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/mirror-sync#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/mirror-sync#parameter-repo)

repo

string

required

Repository name

#### Response

202

Mirror sync has been queued.

[Edit issue tracker settings](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings) [List branches](https://gogs.io/api-reference/repositories/list-branches)

⌘I