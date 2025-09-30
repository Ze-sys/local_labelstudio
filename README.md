
Everything IS included in this folder to get started with labelstudio + local images
## For local labelstudio...
`pip install labelstudio && python start labelstudio`
create a project
upload images.json
# work around for CORS, I used
`python corsserver.py`
Images should show up on lablestudio

## For lablelstudio on remote machine..
Start the http server in the images folder
```bash
python3 -m http.server 8001
ngrok http 8001
```
Ngrok gives you a URL like https://abcd1234.ngrok.io

Then, the images.json file will look like
```json
[
  {"image": "https://abcd1234.ngrok.io/silver-salmon-swimming-istock-514063656-1600.jpg"},
  {"image": "https://abcd1234.ngrok.io/NorthstarWild-CaughtAlaskanSalmon_1200x.jpg"}
]
```

Upload this. It should point the remote lablestudio to your local files.

ngrok is not good for a permanent solution.
