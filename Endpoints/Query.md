More query APIs are being added.

## GET /api/query/list/all
Returns all records.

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
curl [--user username:password] http://try-server.labpipe.org:7777/api/query/list/all
```

### Example Response
```json
[{
    "form_code": "test",
    "study_code": "EMBER",
    "instrument_code": "PTR",
    "p_visit_type": {
        "visit_type": true
    },
    "p_basic": {
        "participant_id_prefix": "AAA",
        "participant_id_number": "1234",
        "participant_id": "AAA-1234"
    },
    "p_file": {
        "file": [
            "/data/EMBER-GGH0000-1A-R-RP@828bf45816124b4fa16aeab6dd4edda6.h5"
        ]
    },
    "uploaded_by": "bo.zhao",
    "created": "2019-07-10T12:51:07.149980"
}]
```