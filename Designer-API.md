This page documents the API that is used by the LayoutBuddy frontend design tool.

***

Endpoint:
`https://layoutbuddy.com/api/designer`



## GET /config

Gives general information about the API and the version.

### Parameters:
id*: id of configuration
public_key*: public key of the client

### Example response:



## GET /domain

### Parameters:
domain*: the domain where the client is running in (e.g. demostore.layoutbuddy.com )
public_key*: public key of the client

### Example response:
```
{
	result: "success"
}
```