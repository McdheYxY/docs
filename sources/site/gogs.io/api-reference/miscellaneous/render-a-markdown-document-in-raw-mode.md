# Source: https://gogs.io/api-reference/miscellaneous/render-a-markdown-document-in-raw-mode

Render a Markdown document in raw mode

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/markdown/raw \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: text/plain' \
  --data '<string>'
```

200

```
"<string>"
```

POST

/

markdown

/

raw

Render a Markdown document in raw mode

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/markdown/raw \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: text/plain' \
  --data '<string>'
```

200

```
"<string>"
```

#### Authorizations

[​](https://gogs.io/api-reference/miscellaneous/render-a-markdown-document-in-raw-mode#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

text/plain

The body is of type `string`.

#### Response

200

text/html

Rendered HTML

The response is of type `string`.

[Render a Markdown document](https://gogs.io/api-reference/miscellaneous/render-a-markdown-document) [Get a tree](https://gogs.io/api-reference/miscellaneous/get-a-tree)

⌘I