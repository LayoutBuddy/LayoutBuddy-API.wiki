This page documents the API that is used by the LayoutBuddy frontend design tool.

***

Endpoint:
`https://layoutbuddy.com/api/designer`

All parameters are passed as json payload in the POST body.
Public key for authentication is passed as "Authentication" header.

Possible responses

Error (400, 401, 403, 500)
```
{
  "result": "error",
  "message": "Error description"
}
```

Success (200)
```
{
  "result": "success"
}
```


## GET /index

Gives general information about the API and the version.

### Parameters:
none


***


## POST /config

Gives details about the product / configuration

### Headers:
**Authentication** (required): public key

### Parameters:
**id** (required): id of configuration

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/config \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -d '{"id": "77125"}'
```

### Example response:
```
{

}
```

***


## POST /domain

Verfies the domain for the particular user

### Headers:
**Authentication** (required): public key

### Parameters:
**domain** (required): the domain where the client is running in (e.g. demostore.layoutbuddy.com )

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/domain \
  -H 'Authentication: d7e64e440b67ce441841ffb19348ea0b2afe10d1' \
  -d '{"domain": "mvp-space.com"}'
```

### Example response:
```
{
	result: "success"
}
```

***


## POST /load

Returns the xml of a layout, that should be opened by the editor

### Headers:
**Authentication** (required): public key

### Parameters:
**uid** (required): the unique ID of the layout (passed via embed code)

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/load \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -d '{"uid": "il4plaithj"}'
```

### Example response:
```
{
	result: "success",
	xml: "..."
}
```

***


## POST /save

Saves the xml of a layout and returns a unique layout id (uid)

### Headers:
**Authentication** (required): public key

### Parameters:
**xml** (required): the actual layout definition

**base64jpg** (required): a preview of the canvase as base64 encoded jpg (dataToUrl)

**domain** (required): the domain from where the layout has been designed

**currency** (required): the currency as ISO 3 code

**price** (required): the price of the total product (to be verfied on the server)

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/save \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -d '{
"domain": "test.com",
"base64jpg": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ...9oADAMBAAIRAxEAPwD/AD/6AP/Z",
"xml":"<layout />",
"currency": "EUR",
"price":"19.99"
}'
```

### Example response:
```
{
	result: "success",
	uid: "il4plaithj"
}
```

***


## POST /upload

Uploads an image, that will be processed by the server and returns a small version for layouting

### Headers:
**Authentication** (required): public key

### Parameters (NOT AS JSON PAYLOAD, BUT POST PARAM):
**type** (required): the file type (jpg, png, pdf)

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/upload \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -F file=@DEMOFILE.jpg \
  -F type=jpg
```

### Example response:
```
{
	"result": "success",
	"scalefactor": 4.5,
	"original": "pictures/upload/org2/m/f/mfar4wjt2zba9jbb05xf.jpg",
	"preview": "pictures/upload/prv2/m/f/mfar4wjt2zba9jbb05xf.jpg",
	"path": "https://s3-eu-west-1.amazonaws.com/tool.layoutbuddy.com/"
}
```