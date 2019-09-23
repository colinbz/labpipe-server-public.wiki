## GET /api/general/connect/public
Returns HTTP `200 OK` if requesting client has access to public resources, otherwise HTTP `401 Unauthorized`.

### Resource Information

**Response formats**

Text

**Requires authentication?**

No

### Parameters

Not required.

### Example Request
```bash
curl http://try-server.labpipe.org:7777/api/general/connect/public
```

### Example Response
| Status | Message |
| :--- | :--- |
| `200` | Access to public resources authorised. |
| `401` | Unauthorised. Invalid authentication credentials in request. |

## GET /api/general/connect/auth
Returns HTTP `200 OK` if requesting client has access to resources that requires user authentication, otherwise HTTP `401 Unauthorized`.

### Resource Information

**Response formats**

Text

**Requires authentication?**

Yes

### Parameters

[HTTP Basic Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) is required in the request. Use operator `username` and `password` for user authentication. Find out more about how to [create operator on the server]().

### Example Request
```bash
curl --user username:password http://try-server.labpipe.org:7777/api/general/connect/auth
```

### Example Response
| Status | Message |
| :--- | :--- |
| `200` | Access to resources authorised with credentials. |
| `401` | Unauthorised. Invalid authentication credentials in request. |

## GET /api/general/connect/token
Returns HTTP `200 OK` if requesting client has access to resources that requires token authentication, otherwise HTTP `401 Unauthorized`.

### Resource Information

**Response formats**

Text

**Requires authentication?**

Yes

### Parameters

[HTTP Basic Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) is required in the request. Use access token `token` and `key` for token authentication. Find out more about how to [create access token on the server]().

### Example Request
```bash
curl --user token:key http://try-server.labpipe.org:7777/api/general/connect/token
```

### Example Response
| Status | Message |
| :--- | :--- |
| `200` | Access to resources authorised with token. |
| `401` | Unauthorised. Invalid authentication credentials in request. |


## GET /api/general/connect/auth
Returns HTTP `200 OK` if requesting client has access to resources that requires user authentication, otherwise HTTP `401 Unauthorized`.

### Resource Information

**Response formats**

Text

**Requires authentication?**

Yes

### Parameters

[HTTP Basic Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) is required in the request. Use operator `username` and `password` for user authentication. Find out more about how to [create operator on the server]().

### Example Request
```bash
curl --user username:password http://try-server.labpipe.org:7777/api/general/connect/auth
```

### Example Response
| Status | Message |
| :--- | :--- |
| `200` | Access to resources authorised with credentials. |
| `401` | Unauthorised. Invalid authentication credentials in request. |