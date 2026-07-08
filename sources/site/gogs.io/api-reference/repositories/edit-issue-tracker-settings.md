# Source: https://gogs.io/api-reference/repositories/edit-issue-tracker-settings

Edit issue tracker settings

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issue-tracker \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "enable_issues": true,
  "enable_external_tracker": true,
  "external_tracker_url": "<string>",
  "tracker_url_format": "<string>"
}
'
```

PATCH

/

repos

/

{owner}

/

{repo}

/

issue-tracker

Edit issue tracker settings

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issue-tracker \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "enable_issues": true,
  "enable_external_tracker": true,
  "external_tracker_url": "<string>",
  "tracker_url_format": "<string>"
}
'
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings#parameter-repo)

repo

string

required

Repository name

#### Body

application/json

[​](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings#body-enable-issues)

enable\_issues

boolean

[​](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings#body-enable-external-tracker)

enable\_external\_tracker

boolean

[​](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings#body-external-tracker-url)

external\_tracker\_url

string

[​](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings#body-tracker-url-format)

tracker\_url\_format

string

[​](https://gogs.io/api-reference/repositories/edit-issue-tracker-settings#body-tracker-issue-style)

tracker\_issue\_style

enum<string>

Available options:

`numeric`,

`alphanumeric`

#### Response

204

Settings updated successfully.

[Delete a repository](https://gogs.io/api-reference/repositories/delete-a-repository) [Mirror sync](https://gogs.io/api-reference/repositories/mirror-sync)

⌘I