## GET /api/form/template/code/:formCode
Returns form template specified by `formCode`.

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
curl [--user token:key] http://try-server.labpipe.org:7777/api/form/template/code/example-form
```

### Example Response
```json
{
    "code": "example-form",
    "name": "Example Form",
    "template": {
        "title": "Example Form Template",
        "pages": [{
            "key": "p1",
            "title": "Page 1 Title",
            "navTitle": "P1 Nav",
            "requireValidForm": true,
            "order": 1,
            "questions": [{
                "key": "q1",
                "label": "Question 1",
                "controlType": "select",
                "required": true,
                "order": 1,
                "type": null,
                "pattern": null,
                "options": "__config::participant_id::prefix__",
                "helperText": "This is help text",
                "target": null,
                "multiple": false,
                "filter": []
            }, {
                "key": "q2",
                "label": "Question 2",
                "controlType": "input",
                "required": true,
                "order": 2,
                "type": "text",
                "pattern": "__config::participant_id::length__",
                "options": "",
                "helperText": "This is help text",
                "target": null,
                "multiple": false,
                "filter": []
            }],
            "formValidProcess": [{
                "processType": "concat",
                "dataField": "-::participant_id_prefix::participant_id_number",
                "newField": "participant_id"
            }, {
                "processType": "concat",
                "dataField": "-::p1::p2::--R::--RP",
                "newField": "sample_id"
            }]
        }, {
            "key": "p_file",
            "title": "File Upload",
            "navTitle": "File",
            "requireValidForm": true,
            "order": 3,
            "questions": [{
                "key": "file",
                "label": "Sample File",
                "controlType": "file",
                "required": false,
                "order": 1,
                "type": null,
                "pattern": null,
                "options": "",
                "helperText": "Select file to upload",
                "target": "file",
                "multiple": true,
                "filter": [{
                    "name": "HDF5 file",
                    "extensions": ["h5"]
                }]
            }],
            "formValidProcess": []
        }]
    },
    "url": "/api/record/add",
    "study_code": "example-study",
    "instrument_code": "R",
    "notification_style": "ADMIN_ONLY",
    "notification_subject": "Notification email subject"
}
```

## GET /api/form/template/study/:studyCode/instrument/:instrumentCode
Returns list of form templates specified by `studyCode` and `instrumentCode`.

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
curl [--user token:key] http://try-server.labpipe.org:7777/api/form/template/study/example-study/instrument/R
```

### Example Response
```json
[{
    "code": "example-form",
    "name": "Example Form",
    "template": {
        "title": "Example Form Template",
        "pages": [{
            "key": "p1",
            "title": "Page 1 Title",
            "navTitle": "P1 Nav",
            "requireValidForm": true,
            "order": 1,
            "questions": [{
                "key": "q1",
                "label": "Question 1",
                "controlType": "select",
                "required": true,
                "order": 1,
                "type": null,
                "pattern": null,
                "options": "__config::participant_id::prefix__",
                "helperText": "This is help text",
                "target": null,
                "multiple": false,
                "filter": []
            }, {
                "key": "q2",
                "label": "Question 2",
                "controlType": "input",
                "required": true,
                "order": 2,
                "type": "text",
                "pattern": "__config::participant_id::length__",
                "options": "",
                "helperText": "This is help text",
                "target": null,
                "multiple": false,
                "filter": []
            }],
            "formValidProcess": [{
                "processType": "concat",
                "dataField": "-::participant_id_prefix::participant_id_number",
                "newField": "participant_id"
            }, {
                "processType": "concat",
                "dataField": "-::p1::p2::--R::--RP",
                "newField": "sample_id"
            }]
        }, {
            "key": "p_file",
            "title": "File Upload",
            "navTitle": "File",
            "requireValidForm": true,
            "order": 3,
            "questions": [{
                "key": "file",
                "label": "Sample File",
                "controlType": "file",
                "required": false,
                "order": 1,
                "type": null,
                "pattern": null,
                "options": "",
                "helperText": "Select file to upload",
                "target": "file",
                "multiple": true,
                "filter": [{
                    "name": "HDF5 file",
                    "extensions": ["h5"]
                }]
            }],
            "formValidProcess": []
        }]
    },
    "url": "/api/record/add",
    "study_code": "example-study",
    "instrument_code": "R",
    "notification_style": "ADMIN_ONLY",
    "notification_subject": "Notification email subject"
}]
```