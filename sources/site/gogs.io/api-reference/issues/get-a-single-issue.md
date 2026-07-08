# Source: https://gogs.io/api-reference/issues/get-a-single-issue

Get a single issue

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "id": 123,
  "number": 123,
  "title": "<string>",
  "body": "<string>",
  "user": {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  },
  "labels": [
    {
      "id": 123,
      "name": "<string>",
      "color": "<string>",
      "url": "<string>"
    }
  ],
  "assignee": {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  },
  "milestone": {
    "id": 123,
    "title": "<string>",
    "description": "<string>",
    "open_issues": 123,
    "closed_issues": 123,
    "closed_at": "2023-11-07T05:31:56Z",
    "due_on": "2023-11-07T05:31:56Z"
  },
  "comments": 123,
  "pull_request": {},
  "created_at": "2023-11-07T05:31:56Z",
  "updated_at": "2023-11-07T05:31:56Z"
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

issues

/

{index}

Get a single issue

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "id": 123,
  "number": 123,
  "title": "<string>",
  "body": "<string>",
  "user": {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  },
  "labels": [
    {
      "id": 123,
      "name": "<string>",
      "color": "<string>",
      "url": "<string>"
    }
  ],
  "assignee": {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  },
  "milestone": {
    "id": 123,
    "title": "<string>",
    "description": "<string>",
    "open_issues": 123,
    "closed_issues": 123,
    "closed_at": "2023-11-07T05:31:56Z",
    "due_on": "2023-11-07T05:31:56Z"
  },
  "comments": 123,
  "pull_request": {},
  "created_at": "2023-11-07T05:31:56Z",
  "updated_at": "2023-11-07T05:31:56Z"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/get-a-single-issue#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/get-a-single-issue#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/get-a-single-issue#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/get-a-single-issue#parameter-index)

index

string

required

Issue index

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-number)

number

integer

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-state)

state

enum<string>

Available options:

`open`,

`closed`

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-title)

title

string

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-body)

body

string

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-user)

user

object

Show child attributes

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-labels)

labels

object\[\]

Show child attributes

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-assignee-one-of-0)

assignee

object | null

Show child attributes

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-milestone-one-of-0)

milestone

object | null

Show child attributes

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-comments)

comments

integer

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-pull-request-one-of-0)

pull\_request

object | null

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/issues/get-a-single-issue#response-updated-at)

updated\_at

string<date-time>

[Create an issue](https://gogs.io/api-reference/issues/create-an-issue) [Edit an issue](https://gogs.io/api-reference/issues/edit-an-issue)

⌘I