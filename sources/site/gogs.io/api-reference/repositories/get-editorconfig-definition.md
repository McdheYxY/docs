# Source: https://gogs.io/api-reference/repositories/get-editorconfig-definition

Get editorconfig definition

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/editorconfig/{filename} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "charset": "<string>",
  "indent_style": "<string>",
  "indent_size": "<string>",
  "end_of_line": "<string>"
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

editorconfig

/

{filename}

Get editorconfig definition

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/editorconfig/{filename} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "charset": "<string>",
  "indent_style": "<string>",
  "indent_size": "<string>",
  "end_of_line": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/get-editorconfig-definition#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/get-editorconfig-definition#parameter-owner)

owner

string

required

Owner of the repository

[​](https://gogs.io/api-reference/repositories/get-editorconfig-definition#parameter-repo)

repo

string

required

Name of the repository

[​](https://gogs.io/api-reference/repositories/get-editorconfig-definition#parameter-filename)

filename

string

required

Filename to get the editorconfig definition for

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/get-editorconfig-definition#response-charset)

charset

string

[​](https://gogs.io/api-reference/repositories/get-editorconfig-definition#response-indent-style)

indent\_style

string

[​](https://gogs.io/api-reference/repositories/get-editorconfig-definition#response-indent-size)

indent\_size

string

[​](https://gogs.io/api-reference/repositories/get-editorconfig-definition#response-end-of-line)

end\_of\_line

string

[Edit wiki settings](https://gogs.io/api-reference/repositories/edit-wiki-settings) [List collaborators](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators)

⌘I