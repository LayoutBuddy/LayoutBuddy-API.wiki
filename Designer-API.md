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
Detailed explanation
[https://docs.google.com/document/d/1BIE8o3YxFpPZ6hxvp4azXf5E47Z6sPpPPZtYP9XCBHM/edit](https://docs.google.com/document/d/1BIE8o3YxFpPZ6hxvp4azXf5E47Z6sPpPPZtYP9XCBHM/edit)
```
{
    "addons": {
        "advertisement": {
            "active": true,
            "original": "https://tool.layoutbuddy.com/media/users/sponsor_image/919906b03eb1e41020f7f862493e9e78.jpg",
            "preview": "https://tool.layoutbuddy.com/media/users/sponsor_image/919906b03eb1e41020f7f862493e9e78-s.jpg",
            "discount": 10
        },
        "extlink": {
            "active": false,
            "label": " Size Chart",
            "url": "asd"
        },
        "eyelets": {
            "active": true,
            "fixed": "0",
            "margin": 2.5,
            "pdfmarker": true,
            "price": 1
        },
        "hollowseam": {
            "active": true,
            "pdfmarker": true,
            "price": 6,
            "seam_allowance": 18
        },
        "infobar": {
            "active": true
        },
        "materials": {
            "item_0": {
                "labels": {
                    "en_US": "Banner Light (550g/qm)"
                },
                "shortcut": "BL",
                "price": 22.95,
                "fixedprices": {
                    "item_0": null,
                    "item_1": null
                },
                "selected": "1"
            },
            "item_1": {
                "labels": {
                    "en_US": "Banner Heavy (700g/qm)"
                },
                "shortcut": "BH",
                "price": 27.95,
                "fixedprices": {
                    "item_0": null,
                    "item_1": null
                }
            },
            "item_2": {
                "labels": {
                    "en_US": "Mesh (Netzplane 320g/qm)"
                },
                "shortcut": "BM",
                "price": 24.95,
                "fixedprices": {
                    "item_0": null,
                    "item_1": null
                }
            }
        },
        "options": {
            "set_0": {
                "item_0": {
                    "labels": {
                        "en_US": "No data check"
                    },
                    "shortcut": "ND",
                    "price": 0,
                    "qmprice": 0,
                    "selected": "1"
                },
                "item_1": {
                    "labels": {
                        "en_US": "With data check"
                    },
                    "shortcut": "WD",
                    "price": 10,
                    "qmprice": 0
                }
            }
        },
        "strengthening": {
            "active": true,
            "pdfmarker": true,
            "price": 1.5,
            "seam_allowance": 4
        }
    },
    "clips": {
        "colors": {
            "default": "#ffffff",
            "palette": {
                "item_0": {
                    "name": "Dunkel",
                    "value": "#7a2427",
                    "cmyk": null
                },
                "item_1": {
                    "name": "Mittel",
                    "value": "#d3212a",
                    "cmyk": null
                },
                "item_2": {
                    "name": "Hell",
                    "value": "#fb4558",
                    "cmyk": null
                },
                "item_3": {
                    "name": "Pastell",
                    "value": "#ff9fae",
                    "cmyk": null
                },
                "item_4": {
                    "name": "Weiss",
                    "value": "#ffffff",
                    "cmyk": null
                }
            },
            "type": "1"
        }
    },
    "images": {
        "clips": {
            "active": true,
            "highlight": false
        },
        "fotolia": {
            "active": true,
            "basetag": "strand",
            "max_credits": 12,
            "price": 9.99,
            "qualitycheck": false
        },
        "optimal_dpi": 80,
        "upload": {
            "active": true,
            "formats": {
                "jpg": true,
                "pdf": true,
                "png": true
            }
        }
    },
    "result": {
        "calculation": {
            "basePrice": 10,
            "minX": 50,
            "minY": 50,
            "setupPrice": 5,
            "stepX": 25,
            "stepY": 25,
            "type": "linear"
        },
        "quantity": {
            "active": true,
            "images_calculate_once": true,
            "maximum": 99999,
            "selected": 1,
            "tierprice": {
                "item_0": {
                    "quantity": 5,
                    "discount": 5
                },
                "item_1": {
                    "quantity": 10,
                    "discount": 10
                }
            },
            "tierpricetype": "qty",
            "fixedvalues": false
        }
    },
    "templates": {
        "colors": {
            "default": "#ffffff",
            "palette": {
                "item_0": {
                    "name": "Dunkel",
                    "value": "#7a2427",
                    "cmyk": null
                },
                "item_1": {
                    "name": "Mittel",
                    "value": "#d3212a",
                    "cmyk": null
                },
                "item_2": {
                    "name": "Hell",
                    "value": "#fb4558",
                    "cmyk": null
                },
                "item_3": {
                    "name": "Pastell",
                    "value": "#ff9fae",
                    "cmyk": null
                },
                "item_4": {
                    "name": "Weiss",
                    "value": "#ffffff",
                    "cmyk": null
                }
            },
            "transparent": false,
            "type": "1"
        },
        "gallery": {
            "active": true,
            "items": {
                "item_0": "a9594500a1",
                "item_1": "cabdd0e43d",
                "item_2": "79f4ee0c7d",
                "item_3": "6d2279bbcd",
                "item_4": "53d2abca88",
                "item_5": "408883ef82"
            }
        },
        "instant": {
            "scale": false
        },
        "sizes": {
            "customsize": true,
            "formats": {
                "item_0": {
                    "width": 85.4,
                    "height": 203,
                    "labels": {
                        "en_US": "(85,40 x 203,00)"
                    }
                },
                "item_1": {
                    "width": 100,
                    "height": 150,
                    "labels": {
                        "en_US": "(100,00 x 150,00)"
                    }
                }
            },
            "height": 100,
            "maxHeight": 17000,
            "maxWidth": 12000,
            "minHeight": 20,
            "minWidth": 20,
            "nolandscape": false,
            "showdin": true,
            "sizestep": 0.01,
            "width": 200
        }
    },
    "text": {
        "colors": {
            "default": "#ffffff",
            "palette": {
                "item_0": {
                    "name": "Dunkel",
                    "value": "#7a2427",
                    "cmyk": null
                },
                "item_1": {
                    "name": "Mittel",
                    "value": "#d3212a",
                    "cmyk": null
                },
                "item_2": {
                    "name": "Hell",
                    "value": "#fb4558",
                    "cmyk": null
                },
                "item_3": {
                    "name": "Pastell",
                    "value": "#ff9fae",
                    "cmyk": null
                },
                "item_4": {
                    "name": "Weiss",
                    "value": "#ffffff",
                    "cmyk": null
                }
            },
            "type": "1"
        },
        "fonts": {
            "enableall": true,
            "enabled": ""
        },
        "max_size": 1000,
        "min_size": 0
    },
    "settings": {
        "shippingpage_url": "/lieferung/",
        "language_default": "en_US",
        "currency_code": "EUR",
        "currency_symbol": "€",
        "currencies": {
            "AUD": "AU$",
            "DKK": "Dkr",
            "EEK": "Ekr",
            "EUR": "€",
            "ISK": "Ikr",
            "CAD": "CA$",
            "LVL": "Ls",
            "MAD": "MAD",
            "MXN": "MXN",
            "NOK": "Nkr",
            "GBP": "£",
            "BRL": "R$",
            "RUB": "RUB",
            "ILS": "₪",
            "SEK": "SEK",
            "CHF": "Fr.",
            "SKK": "Sk",
            "CZK": "Kč",
            "USD": "$",
            "PLN": "zł"
        },
        "clipslightbackground": true
    }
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

Returns the layoutJSON of a layout, that should be opened by the editor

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
	layoutJSON: "..."
}
```

***


## POST /save

Saves the xml of a layout and returns a unique layout id (uid)

### Headers:
**Authentication** (required): public key

### Parameters:
**layoutJSON** (required): the actual layout definition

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
"layoutJSON":"...",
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


***


## POST /fotoliasearch

Returns a list of results of images for q query from fotola

### Headers:
**Authentication** (required): public key

### Parameters:

**configId** (required): the configuration ID

**language** (required): the language code (e.g. "en_US")

**query** (required): the search query

**offset** (required): the paging offset

**category** (optional): a category ID to limit the query to (leave empty for all categories)

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/fotoliasearch \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -d '{"language": "en_US", "configId": 77125, "query": "beach", "offset": 0}'
```

### Example response:
```
{
    "result": "success",
    "data": {
        "count": 2577212,
        "items": [
            {
                "id": 163812214,
                "label": "Strand Dünen - Panorama",
                "thumbnail": "https://t1.ftcdn.net/jpg/01/63/81/22/110_F_163812214_qx8B4uVt5E1wbSkrN9jTunMcJwHiGQ6x.jpg",
                "preview": "https://t1.ftcdn.net/jpg/01/63/81/22/400_F_163812214_qx8B4uVt5E1wbSkrN9jTunMcJwHiGQ6x.jpg",
                "license": "XL",
                "price": 10
            },
            {
                "id": 165604948,
                "label": "Beautiful happy slender woman at sea",
                "thumbnail": "https://t2.ftcdn.net/jpg/01/65/60/49/110_F_165604948_0NsXG8KGWEkYElOMXsncQQlFcyDIBXs2.jpg",
                "preview": "https://t2.ftcdn.net/jpg/01/65/60/49/400_F_165604948_0NsXG8KGWEkYElOMXsncQQlFcyDIBXs2.jpg",
                "license": "XL",
                "price": 10
            },
            {
                "id": 122827044,
                "label": "Festival Event Party with Hipster People Blurred Background",
                "thumbnail": "https://t1.ftcdn.net/jpg/01/22/82/70/110_F_122827044_LSxvWrDHRSSwETHmhMboUzdanyjtNN2Y.jpg",
                "preview": "https://t1.ftcdn.net/jpg/01/22/82/70/400_F_122827044_LSxvWrDHRSSwETHmhMboUzdanyjtNN2Y.jpg",
                "license": "XL",
                "price": 10
            },
            {
                "id": 164646695,
                "label": "african penguin on Boulders beach in Cape Town, South Africa",
                "thumbnail": "https://t1.ftcdn.net/jpg/01/64/64/66/110_F_164646695_4wQ40W0gI70n3WCvuwuzsHlibr18OvhJ.jpg",
                "preview": "https://t1.ftcdn.net/jpg/01/64/64/66/400_F_164646695_4wQ40W0gI70n3WCvuwuzsHlibr18OvhJ.jpg",
                "license": "XL",
                "price": 10
            }
        ]
    }
}
```

***




## POST /fotoliadetails

Returns details for a fotolia image

### Headers:
**Authentication** (required): public key

### Parameters:

**language** (required): the language code (e.g. "en_US")

**imageId** (required): the ID of the fotolia image

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/fotoliadetails \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -d '{"language": "en_US", "imageId": 163812214}'
```

### Example response:
```
{
    "result": "success",
    "data": {
        "id": 163812214,
        "preview": "http://t1.ftcdn.net/jpg/01/63/81/22/400_F_163812214_qx8B4uVt5E1wbSkrN9jTunMcJwHiGQ6x.jpg",
        "title": "Strand Dünen - Panorama",
        "creator_name": "ExQuisine",
        "keywords": [
            "nordsee",
            "ostsee",
            "düne",
            "sand",
            "gras",
            "reisen",
            "beschaulichkeit",
            "sandstrand",
            "seegras",
            "sommer",
            "sommerferien",
            "stranden",
            "gull",
            "vogel",
            "tourismus",
            "urlaub",
            "straßen",
            "düne",
            "entspannung",
            "erholung",
            "urlaub",
            "gesundheit",
            "hintergrund",
            "küste",
            "meer",
            "ocean view",
            "strandkorb",
            "landschaft",
            "wind",
            "camping",
            "naturschutz",
            "naturschutzgebiet",
            "kur",
            "kurort"
        ],
        "extended": 1,
        "extended_price": 100,
        "license": "XL",
        "price": 10,
        "height": 1800,
        "width": 6000
    }
}
```

***



## POST /fotoliacategories

Returns details for a fotolia image

### Headers:
**Authentication** (required): public key

### Parameters:

**language** (required): the language code (e.g. "en_US")

**category** (optional): a category ID to get subcategories (leave empty for root)

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/fotoliacategories \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -d '{"language": "en_US"}'
```

### Example response:
```
{
    "result": "success",
    "data": [
        {
            "id": 1001000,
            "name": "City",
            "subcategories": 7
        },
        {
            "id": 1002000,
            "name": "Village",
            "subcategories": 0
        },
        {
            "id": 1003000,
            "name": "Countryside",
            "subcategories": 5
        },
        {
            "id": 1004000,
            "name": "Mountain",
            "subcategories": 6
        },
        {
            "id": 1005000,
            "name": "Island",
            "subcategories": 0
        },
        {
            "id": 1006000,
            "name": "Desert",
            "subcategories": 4
        },
        {
            "id": 1007000,
            "name": "Water",
            "subcategories": 9
        },
        {
            "id": 1008000,
            "name": "Sky",
            "subcategories": 4
        },
        {
            "id": 1009000,
            "name": "Underwater",
            "subcategories": 0
        },
        {
            "id": 1010000,
            "name": "Natural Landscape",
            "subcategories": 0
        },
        {
            "id": 1011000,
            "name": "Natural Disasters",
            "subcategories": 7
        },
        {
            "id": 1012000,
            "name": "Bird's Eye View",
            "subcategories": 0
        },
        {
            "id": 1100000,
            "name": "Other",
            "subcategories": 0
        }
    ]
}
```

***








## POST /clipscategories

Returns a list of clip categories

### Headers:
**Authentication** (required): public key

### Parameters:

**configId** (required): the configuration ID

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/clipscategories \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -d '{"configId": 77125}'
```

### Example response:
```
{
    "result": "success",
    "data": [
        {
            "name": "Home",
            "id": "313",
            "price": 0
        },
        {
            "name": "Interior",
            "id": "312",
            "price": 9.99
        }
    ]
}
```

***





## POST /clipspictures

Returns a list of pictures of a cagegory

### Headers:
**Authentication** (required): public key

### Parameters:

**category** (required): the category ID

### Example request:
```
curl -X POST \
  https://layoutbuddy.com/api/designer/clipspictures \
  -H 'Authentication: a02e31a9b2fa1484f6d398fc70f3afa9' \
  -d '{"category": 313}'
```

### Example response:
```
{
    "result": "success",
    "data": [
        {
            "isVector": false,
            "preview": "media/users/picture_filename/500/6147b916a4b6bd18f4c3b4bbe31f96bf.jpg",
            "thumbnail": "media/users/picture_filename/100/6147b916a4b6bd18f4c3b4bbe31f96bf.jpg",
            "original": "media/users/picture_filename/org/6147b916a4b6bd18f4c3b4bbe31f96bf.jpg",
            "label": "_MG_1060",
            "path": "https://tool.layoutbuddy.com/"
        },
        {
            "isVector": false,
            "preview": "media/users/picture_filename/500/920920fe1a546a606858676c241dda3d.jpg",
            "thumbnail": "media/users/picture_filename/100/920920fe1a546a606858676c241dda3d.jpg",
            "original": "media/users/picture_filename/org/920920fe1a546a606858676c241dda3d.jpg",
            "label": "_MG_1061",
            "path": "https://tool.layoutbuddy.com/"
        },
        {
            "isVector": false,
            "preview": "media/users/picture_filename/500/49f2bb459f2cc44e2a000a57abe84991.jpg",
            "thumbnail": "media/users/picture_filename/100/49f2bb459f2cc44e2a000a57abe84991.jpg",
            "original": "media/users/picture_filename/org/49f2bb459f2cc44e2a000a57abe84991.jpg",
            "label": "_MG_5379",
            "path": "https://tool.layoutbuddy.com/"
        },
        {
            "isVector": false,
            "preview": "media/users/picture_filename/500/43325358af456fb7bf13c94386758d3b.jpg",
            "thumbnail": "media/users/picture_filename/100/43325358af456fb7bf13c94386758d3b.jpg",
            "original": "media/users/picture_filename/org/43325358af456fb7bf13c94386758d3b.jpg",
            "label": "_MG_5382",
            "path": "https://tool.layoutbuddy.com/"
        }
    ]
}
```

***