# Source: https://gogs.io/api-reference/webhooks/create-a-hook

Create a hook

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/hooks \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "config": {
    "url": "<string>",
    "secret": "<string>"
  },
  "events": [
    "push"
  ],
  "active": false
}
'
```

201

```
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
```

POST

/

repos

/

{owner}

/

{repo}

/

hooks

Create a hook

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/hooks \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "config": {
    "url": "<string>",
    "secret": "<string>"
  },
  "events": [
    "push"
  ],
  "active": false
}
'
```

201

```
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
```

#### Authorizations

[​](https://gogs.io/api-reference/webhooks/create-a-hook#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/webhooks/create-a-hook#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/webhooks/create-a-hook#parameter-repo)

repo

string

required

Repository name

#### Body

application/json

[​](https://gogs.io/api-reference/webhooks/create-a-hook#body-type)

type

enum<string>

required

Available options:

`gogs`,

`slack`,

`discord`,

`dingtalk`

[​](https://gogs.io/api-reference/webhooks/create-a-hook#body-config)

config

object

required

Show child attributes

[​](https://gogs.io/api-reference/webhooks/create-a-hook#body-events)

events

string\[\]

[​](https://gogs.io/api-reference/webhooks/create-a-hook#body-active)

active

boolean

default:false

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/webhooks/create-a-hook#response-id)

id

integer

[​](https://gogs.io/api-reference/webhooks/create-a-hook#response-type)

type

enum<string>

Available options:

`gogs`,

`slack`,

`discord`,

`dingtalk`

[​](https://gogs.io/api-reference/webhooks/create-a-hook#response-events)

events

string\[\]

[​](https://gogs.io/api-reference/webhooks/create-a-hook#response-active)

active

boolean

[​](https://gogs.io/api-reference/webhooks/create-a-hook#response-config)

config

object

[​](https://gogs.io/api-reference/webhooks/create-a-hook#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/webhooks/create-a-hook#response-updated-at)

updated\_at

string<date-time>

[List hooks](https://gogs.io/api-reference/webhooks/list-hooks) [Edit a hook](https://gogs.io/api-reference/webhooks/edit-a-hook)

⌘I