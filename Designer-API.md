This page documents the API that is used by the LayoutBuddy frontend design tool.

***

Endpoint:
`https://layoutbuddy.com/api/designer`

All parameters for "GET" are passed as url query params, e.g.
`https://layoutbuddy.com/api/designer/config?id=77125&public_key=a02e31a9b2fa1484f6d398fc70f3afa9`


## GET /config

Gives general information about the API and the version.

### Parameters:
**id** (required): id of configuration

**public_key** (required): public key of the client

### Example response:
```
{

}
```


## GET /domain

### Parameters:
**domain** (required): the domain where the client is running in (e.g. demostore.layoutbuddy.com )

**public_key** (required): public key of the client

### Example response:
```
{
	result: "success"
}
```