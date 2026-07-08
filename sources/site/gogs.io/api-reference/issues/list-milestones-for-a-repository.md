# Source: https://gogs.io/api-reference/issues/list-milestones-for-a-repository

List milestones for a repository

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/milestones \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "title": "<string>",
    "description": "<string>",
    "open_issues": 123,
    "closed_issues": 123,
    "closed_at": "2023-11-07T05:31:56Z",
    "due_on": "2023-11-07T05:31:56Z"
  }
]
```

GET

/

repos

/

{owner}

/

{repo}

/

milestones

List milestones for a repository

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/milestones \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "title": "<string>",
    "description": "<string>",
    "open_issues": 123,
    "closed_issues": 123,
    "closed_at": "2023-11-07T05:31:56Z",
    "due_on": "2023-11-07T05:31:56Z"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#parameter-repo)

repo

string

required

Repository name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#response-items-id)

id

integer

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#response-items-state)

state

enum<string>

Available options:

`open`,

`closed`

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#response-items-title)

title

string

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#response-items-description)

description

string

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#response-items-open-issues)

open\_issues

integer

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#response-items-closed-issues)

closed\_issues

integer

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#response-items-closed-at-one-of-0)

closed\_at

string<date-time> | null

[​](https://gogs.io/api-reference/issues/list-milestones-for-a-repository#response-items-due-on-one-of-0)

due\_on

string<date-time> | null

[Remove a label from an issue](https://gogs.io/api-reference/issues/remove-a-label-from-an-issue) [Create a milestone](https://gogs.io/api-reference/issues/create-a-milestone)

⌘I