# Source: https://gogs.io/api-reference/webhooks/edit-a-hook

Edit a hook

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/hooks/{id} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "config": {
    "url": "<string>",
    "content_type": "<string>",
    "secret": "<string>"
  },
  "events": [
    "<string>"
  ],
  "active": true
}
'
```

200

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

PATCH

/

repos

/

{owner}

/

{repo}

/

hooks

/

{id}

Edit a hook

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/hooks/{id} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "config": {
    "url": "<string>",
    "content_type": "<string>",
    "secret": "<string>"
  },
  "events": [
    "<string>"
  ],
  "active": true
}
'
```

200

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

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#parameter-id)

id

string

required

Hook ID

#### Body

application/json

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#body-config)

config

object

required

Show child attributes

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#body-events)

events

string\[\]

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#body-active)

active

boolean

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#response-id)

id

integer

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#response-type)

type

enum<string>

Available options:

`gogs`,

`slack`,

`discord`,

`dingtalk`

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#response-events)

events

string\[\]

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#response-active)

active

boolean

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#response-config)

config

object

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/webhooks/edit-a-hook#response-updated-at)

updated\_at

string<date-time>

[Create a hook](https://gogs.io/api-reference/webhooks/create-a-hook) [Delete a hook](https://gogs.io/api-reference/webhooks/delete-a-hook)

⌘I