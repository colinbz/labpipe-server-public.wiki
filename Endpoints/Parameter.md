## GET /api/parameter/name/:paramName
Returns parameter specified by `paramName`.

### Resource Information

**Response formats**

JSON

**Requires authentication?**

Optional [HTTP Basic Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization)

Read more about [access control configuration](https://github.com/colin-bz/labpipe-server-public/wiki/Access-Control).

### Parameters

No additional parameter required.

### Example Request
```bash
curl [--user username:password] http://try-server.labpipe.org:7777/api/form/template/code/example-form
```

### Example Response
```json
[{
    "code": "GGH",
    "name": "Leicester Glenfield Hospital",
    "type": []
}, {
    "code": "LRI",
    "name": "Leicester Royal Infirmary",
    "type": []
}]
```