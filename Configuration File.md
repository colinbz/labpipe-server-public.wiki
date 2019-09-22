The configuration file uses standard INI  format, which has the following parameters:

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `server.port` | No | 4567 | The port LabPipe server runs on |
| `database.host` | No | localhost | MongoDB server address |
| `database.port` | No | 27017 | MongoDB server port |
| `database.name` | No |  | MongoDB database name |
| `database.user` | No |  | MongoDB server user |
| `database.pass` | No |  | MongoDB server password |
| `mail.host` | No | localhost | Email server address |
| `mail.port` | No | 25 | Email server port |
| `mail.user` | No |  | Email server user |
| `mail.pass` | No |  | Email server password |
| `mail.name` | No |  | Email notification sender name |
| `mail.addr` | No |  | Email notification sender email |
| `path.cache` | No | $HOME_DIR$/labpipe | Server cache directory path |

The configuration file is named as `config.ini` located at the running directory by default if not specified otherwise.