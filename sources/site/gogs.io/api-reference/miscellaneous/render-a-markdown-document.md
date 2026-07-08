# Source: https://gogs.io/api-reference/miscellaneous/render-a-markdown-document

Render a Markdown document

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/markdown \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "text": "<string>",
  "context": "<string>"
}
'
```

200

```
"<string>"
```

POST

/

markdown

Render a Markdown document

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/markdown \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "text": "<string>",
  "context": "<string>"
}
'
```

200

```
"<string>"
```

#### Authorizations

[​](https://gogs.io/api-reference/miscellaneous/render-a-markdown-document#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

application/json

[​](https://gogs.io/api-reference/miscellaneous/render-a-markdown-document#body-text)

text

string

required

[​](https://gogs.io/api-reference/miscellaneous/render-a-markdown-document#body-context)

context

string

Repository context URL

#### Response

200

text/html

Rendered HTML

The response is of type `string`.

[Remove team repository](https://gogs.io/api-reference/administration/remove-team-repository) [Render a Markdown document in raw mode](https://gogs.io/api-reference/miscellaneous/render-a-markdown-document-in-raw-mode)

⌘I