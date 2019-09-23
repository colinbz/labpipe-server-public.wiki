LabPipe Server controls access to APIs with role-based authentication.

* [Operator](#operator)
* [Access token]()
* [Role]()
* [API Role]()

The authentication process can use either operator username and password or access token and key as credentials.

## Operator

Operator authentication is for real user access control. Operator credentials can be used as login details for LabPipe Client.

| Parameter | Required | Format |
| :--- | :--- | :--- |
| name | Yes | `string` |
| password | Yes | `string` |
| username | No | `string` |
| email | Yes | `string` |
| projects | No | `string[]` |
| notification_group | No | `string[]` |
| roles | No | `string[]` |