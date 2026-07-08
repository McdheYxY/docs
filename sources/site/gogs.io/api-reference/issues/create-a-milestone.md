# Source: https://gogs.io/api-reference/issues/create-a-milestone

Create a milestone

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/milestones \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "title": "<string>",
  "description": "<string>",
  "due_on": "2023-11-07T05:31:56Z"
}
'
```

201

```
{
  "id": 123,
  "title": "<string>",
  "description": "<string>",
  "open_issues": 123,
  "closed_issues": 123,
  "closed_at": "2023-11-07T05:31:56Z",
  "due_on": "2023-11-07T05:31:56Z"
}
```

POST

/

repos

/

{owner}

/

{repo}

/

milestones

Create a milestone

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/milestones \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "title": "<string>",
  "description": "<string>",
  "due_on": "2023-11-07T05:31:56Z"
}
'
```

201

```
{
  "id": 123,
  "title": "<string>",
  "description": "<string>",
  "open_issues": 123,
  "closed_issues": 123,
  "closed_at": "2023-11-07T05:31:56Z",
  "due_on": "2023-11-07T05:31:56Z"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/create-a-milestone#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/create-a-milestone#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/create-a-milestone#parameter-repo)

repo

string

required

Repository name

#### Body

application/json

[​](https://gogs.io/api-reference/issues/create-a-milestone#body-title)

title

string

required

[​](https://gogs.io/api-reference/issues/create-a-milestone#body-description)

description

string

[​](https://gogs.io/api-reference/issues/create-a-milestone#body-due-on)

due\_on

string<date-time>

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/issues/create-a-milestone#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/create-a-milestone#response-state)

state

enum<string>

Available options:

`open`,

`closed`

[​](https://gogs.io/api-reference/issues/create-a-milestone#response-title)

title

string

[​](https://gogs.io/api-reference/issues/create-a-milestone#response-description)

description

string

[​](https://gogs.io/api-reference/issues/create-a-milestone#response-open-issues)

open\_issues

integer

[​](https://gogs.io/api-reference/issues/create-a-milestone#response-closed-issues)

closed\_issues

integer

[​](https://gogs.io/api-reference/issues/create-a-milestone#response-closed-at-one-of-0)

closed\_at

string<date-time> | null

[​](https://gogs.io/api-reference/issues/create-a-milestone#response-due-on-one-of-0)

due\_on

string<date-time> | null

[List milestones for a repository](https://gogs.io/api-reference/issues/list-milestones-for-a-repository) [Get a single milestone](https://gogs.io/api-reference/issues/get-a-single-milestone)

Ctrl+I