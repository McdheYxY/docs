# Source: https://gogs.io/api-reference/webhooks/list-hooks

List hooks

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/hooks \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "events": [
      "<string>"
    ],
    "active": true,
    "config": {},
    "created_at": "2023-11-07T05:31:56Z",
    "updated_at": "2023-11-07T05:31:56Z"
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

hooks

List hooks

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/hooks \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "events": [
      "<string>"
    ],
    "active": true,
    "config": {},
    "created_at": "2023-11-07T05:31:56Z",
    "updated_at": "2023-11-07T05:31:56Z"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/webhooks/list-hooks#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/webhooks/list-hooks#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/webhooks/list-hooks#parameter-repo)

repo

string

required

Repository name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/webhooks/list-hooks#response-items-id)

id

integer

[​](https://gogs.io/api-reference/webhooks/list-hooks#response-items-type)

type

enum<string>

Available options:

`gogs`,

`slack`,

`discord`,

`dingtalk`

[​](https://gogs.io/api-reference/webhooks/list-hooks#response-items-events)

events

string\[\]

[​](https://gogs.io/api-reference/webhooks/list-hooks#response-items-active)

active

boolean

[​](https://gogs.io/api-reference/webhooks/list-hooks#response-items-config)

config

object

[​](https://gogs.io/api-reference/webhooks/list-hooks#response-items-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/webhooks/list-hooks#response-items-updated-at)

updated\_at

string<date-time>

[List releases](https://gogs.io/api-reference/releases/list-releases) [Create a hook](https://gogs.io/api-reference/webhooks/create-a-hook)

⌘I