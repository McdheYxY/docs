# Source: https://gogs.io/api-reference/repositories/edit-wiki-settings

Edit wiki settings

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/wiki \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "enable_wiki": true,
  "allow_public_wiki": true,
  "enable_external_wiki": true,
  "external_wiki_url": "<string>"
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

wiki

Edit wiki settings

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/wiki \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "enable_wiki": true,
  "allow_public_wiki": true,
  "enable_external_wiki": true,
  "external_wiki_url": "<string>"
}
'
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/edit-wiki-settings#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/edit-wiki-settings#parameter-owner)

owner

string

required

Owner of the repository

[​](https://gogs.io/api-reference/repositories/edit-wiki-settings#parameter-repo)

repo

string

required

Name of the repository

#### Body

application/json

[​](https://gogs.io/api-reference/repositories/edit-wiki-settings#body-enable-wiki)

enable\_wiki

boolean

Whether to enable the wiki

[​](https://gogs.io/api-reference/repositories/edit-wiki-settings#body-allow-public-wiki)

allow\_public\_wiki

boolean

Whether the wiki is publicly accessible

[​](https://gogs.io/api-reference/repositories/edit-wiki-settings#body-enable-external-wiki)

enable\_external\_wiki

boolean

Whether to use an external wiki

[​](https://gogs.io/api-reference/repositories/edit-wiki-settings#body-external-wiki-url)

external\_wiki\_url

string

URL of the external wiki

#### Response

204

Wiki settings updated successfully.

[List all commits](https://gogs.io/api-reference/repositories/list-all-commits) [Get editorconfig definition](https://gogs.io/api-reference/repositories/get-editorconfig-definition)

⌘I