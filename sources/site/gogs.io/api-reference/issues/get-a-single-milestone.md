# Source: https://gogs.io/api-reference/issues/get-a-single-milestone

Get a single milestone

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/milestones/{id} \
  --header 'Authorization: <api-key>'
```

200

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

GET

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

Get a single milestone

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/milestones/{id} \
  --header 'Authorization: <api-key>'
```

200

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

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#parameter-id)

id

string

required

Milestone ID

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#response-state)

state

enum<string>

Available options:

`open`,

`closed`

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#response-title)

title

string

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#response-description)

description

string

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#response-open-issues)

open\_issues

integer

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#response-closed-issues)

closed\_issues

integer

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#response-closed-at-one-of-0)

closed\_at

string<date-time> | null

[​](https://gogs.io/api-reference/issues/get-a-single-milestone#response-due-on-one-of-0)

due\_on

string<date-time> | null

[Create a milestone](https://gogs.io/api-reference/issues/create-a-milestone) [Edit a milestone](https://gogs.io/api-reference/issues/edit-a-milestone)

⌘I