# Source: https://gogs.io/api-reference/issues/edit-a-comment

Edit a comment

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/comments/{id} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "body": "<string>"
}
'
```

200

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

PATCH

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

/

{id}

Edit a comment

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/comments/{id} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "body": "<string>"
}
'
```

200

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

[​](https://gogs.io/api-reference/issues/edit-a-comment#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/edit-a-comment#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/edit-a-comment#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/edit-a-comment#parameter-index)

index

string

required

Issue index

[​](https://gogs.io/api-reference/issues/edit-a-comment#parameter-id)

id

string

required

Comment ID

#### Body

application/json

[​](https://gogs.io/api-reference/issues/edit-a-comment#body-body)

body

string

required

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/edit-a-comment#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/edit-a-comment#response-html-url)

html\_url

string

[​](https://gogs.io/api-reference/issues/edit-a-comment#response-user)

user

object

Show child attributes

[​](https://gogs.io/api-reference/issues/edit-a-comment#response-body)

body

string

[​](https://gogs.io/api-reference/issues/edit-a-comment#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/issues/edit-a-comment#response-updated-at)

updated\_at

string<date-time>

[List comments in a repository](https://gogs.io/api-reference/issues/list-comments-in-a-repository) [Delete a comment](https://gogs.io/api-reference/issues/delete-a-comment)

⌘I