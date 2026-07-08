# Source: https://gogs.io/api-reference/issues/create-a-comment

Create a comment

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/comments \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "body": "<string>"
}
'
```

201

```
{
  "id": 123,
  "html_url": "<string>",
  "user": {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  },
  "body": "<string>",
  "created_at": "2023-11-07T05:31:56Z",
  "updated_at": "2023-11-07T05:31:56Z"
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

issues

/

{index}

/

comments

Create a comment

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/comments \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "body": "<string>"
}
'
```

201

```
{
  "id": 123,
  "html_url": "<string>",
  "user": {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  },
  "body": "<string>",
  "created_at": "2023-11-07T05:31:56Z",
  "updated_at": "2023-11-07T05:31:56Z"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/create-a-comment#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/create-a-comment#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/create-a-comment#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/create-a-comment#parameter-index)

index

string

required

Issue index

#### Body

application/json

[​](https://gogs.io/api-reference/issues/create-a-comment#body-body)

body

string

required

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/issues/create-a-comment#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/create-a-comment#response-html-url)

html\_url

string

[​](https://gogs.io/api-reference/issues/create-a-comment#response-user)

user

object

Show child attributes

[​](https://gogs.io/api-reference/issues/create-a-comment#response-body)

body

string

[​](https://gogs.io/api-reference/issues/create-a-comment#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/issues/create-a-comment#response-updated-at)

updated\_at

string<date-time>

[List comments on an issue](https://gogs.io/api-reference/issues/list-comments-on-an-issue) [List comments in a repository](https://gogs.io/api-reference/issues/list-comments-in-a-repository)

⌘I