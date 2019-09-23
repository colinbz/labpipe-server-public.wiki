More record APIs are being added.

## GET /api/record/add
Returns HTTP `200 OK` if record is saved successfully.

### Resource Information

**Response formats**

Text

**Requires authentication?**

Yes, requires user authentication.

Read more about [access control configuration](https://github.com/colin-bz/labpipe-server-public/wiki/Access-Control).

### Parameters

Not required.

### Example Request
```bash
curl --user username:password -d '{json}' http://try-server.labpipe.org:7777/api/record/add
```

### Example Response
| Status | Message |
| :--- | :--- |
| `200` |  |
| `500` | Record cannot be saved. |
| `401` | Unauthorised. Invalid authentication credentials in request. |