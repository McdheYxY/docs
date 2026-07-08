# Source: https://gogs.io/api-reference/repositories/create-or-update-a-file

Create or update a file

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/contents/{path} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "message": "<string>",
  "content": "<string>",
  "branch": "<string>"
}
'
```

201

```
{
  "content": {
    "encoding": "<string>",
    "size": 123,
    "name": "<string>",
    "path": "<string>",
    "content": "<string>",
    "sha": "<string>",
    "url": "<string>",
    "git_url": "<string>",
    "html_url": "<string>",
    "download_url": "<string>",
    "_links": {
      "git": "<string>",
      "self": "<string>",
      "html": "<string>"
    }
  },
  "commit": {
    "url": "<string>",
    "sha": "<string>",
    "html_url": "<string>",
    "commit": {
      "url": "<string>",
      "message": "<string>",
      "author": {
        "name": "<string>",
        "email": "<string>",
        "date": "<string>"
      },
      "committer": {
        "name": "<string>",
        "email": "<string>",
        "date": "<string>"
      },
      "tree": {
        "url": "<string>",
        "sha": "<string>"
      }
    },
    "author": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "committer": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "parents": [
      {
        "url": "<string>",
        "sha": "<string>"
      }
    ]
  }
}
```

PUT

/

repos

/

{owner}

/

{repo}

/

contents

/

{path}

Create or update a file

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/contents/{path} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "message": "<string>",
  "content": "<string>",
  "branch": "<string>"
}
'
```

201

```
{
  "content": {
    "encoding": "<string>",
    "size": 123,
    "name": "<string>",
    "path": "<string>",
    "content": "<string>",
    "sha": "<string>",
    "url": "<string>",
    "git_url": "<string>",
    "html_url": "<string>",
    "download_url": "<string>",
    "_links": {
      "git": "<string>",
      "self": "<string>",
      "html": "<string>"
    }
  },
  "commit": {
    "url": "<string>",
    "sha": "<string>",
    "html_url": "<string>",
    "commit": {
      "url": "<string>",
      "message": "<string>",
      "author": {
        "name": "<string>",
        "email": "<string>",
        "date": "<string>"
      },
      "committer": {
        "name": "<string>",
        "email": "<string>",
        "date": "<string>"
      },
      "tree": {
        "url": "<string>",
        "sha": "<string>"
      }
    },
    "author": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "committer": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "parents": [
      {
        "url": "<string>",
        "sha": "<string>"
      }
    ]
  }
}
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#parameter-owner)

owner

string

required

Owner of the repository

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#parameter-repo)

repo

string

required

Name of the repository

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#parameter-path)

path

string

required

Path of the file to create or update

#### Body

application/json

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#body-message)

message

string

required

Commit message

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#body-content)

content

string

required

Base64-encoded file content

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#body-branch)

branch

string

Branch to commit to. Defaults to the repository's default branch.

#### Response

201

application/json

File created or updated successfully.

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#response-content)

content

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/create-or-update-a-file#response-commit)

commit

object

Show child attributes

[Get contents](https://gogs.io/api-reference/repositories/get-contents) [List forks](https://gogs.io/api-reference/repositories/list-forks)

⌘I