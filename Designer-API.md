This page documents the API that is used by the LayoutBuddy frontend design tool.

***

Endpoint:
`https://layoutbuddy.com/api/designer`


## GET /config

Gives general information about the API and the version.

### Parameters:
id, public_key

### Example response:
```{
result: "success"`
}```

## GET /domain

### Parameters:
public_key, domain

### Example response:
`{`
`result: "success"`
`}`