## Usage
rp!archive `[number of messages]`

## Parameters
| Parameter name | Description | Optional? | Default |
|:--------------:| ----------- |:---------:|:-------:|
| `[number of messages]` | Number of messages to archive. | Yes | 250 |

## Description
Archives the last specified number of messages (defaults to 250 if not specified) in that channel to a file, and sends it. Useful if you've just had something exciting happen and want to archive it for later.

Non-admins are limited to 2000 messages per archive.