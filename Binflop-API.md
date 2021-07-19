# Welcome to the Binflop API.

## [/documents] Documents
### POST [/] Upload file

Uploads a file

**Required parameters**
| Parameter | Description |
|:---- |:---- |
| data | the text to upload |

**Optional parameters**
| Parameter | Description |
|:---- |:---- |
| hide_ips | (bool) whether public IPs should be hidden. Defaults to false. |

**Example request**
```
import requests

url = 'https://bin.birdflop.com/documents'

data = {
    'data': 'This text, including this IP (12.34.56.78), will be uploaded',
    'hide_ips': 'true'
}

req = requests.post(url,data=data)
```

**Example response**
```
{"key":"nawitaraqa"}
```


***

You can access uploaded files by visiting the link provided by the key. The key should be concatenated to the end of https://bin.birdflop.com. For instance, an example script that provides a link after a POST request may look like:
```
import json

key = json.loads(req.text)['key']
print(f"https://bin.birdflop.com/{key}")
```