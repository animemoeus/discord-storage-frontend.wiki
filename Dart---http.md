### Upload File From URL

---

```dart
var request = http.MultipartRequest('POST', Uri.parse('https://discord-storage.animemoe.us/upload-from-url/'));
request.fields.addAll({
  'filename': 'file.zip',
  'url': 'https://file-examples-com.github.io/uploads/2017/02/zip_5MB.zip'
});


http.StreamedResponse response = await request.send();

if (response.statusCode == 200) {
  print(await response.stream.bytesToString());
}
else {
  print(response.reasonPhrase);
}
```

### Result
```json
{
    "id": "919823988035825664",
    "filename": "file.zip",
    "size": 5452018,
    "url": "https://cdn.discordapp.com/attachments/858938620425404426/919823988035825664/file.zip",
    "proxy_url": "https://media.discordapp.net/attachments/858938620425404426/919823988035825664/file.zip",
    "content_type": "application/zip"
}
```

---

### Upload File From Path

---

```dart
var request = http.MultipartRequest('POST', Uri.parse('https://discord-storage.animemoe.us/upload-from-file/'));
request.fields.addAll({
  'filename': 'waifu.jpg'
});
request.files.add(await http.MultipartFile.fromPath('file', '/C:/Users/arter/Downloads/94563629_p0.png'));

http.StreamedResponse response = await request.send();

if (response.statusCode == 200) {
  print(await response.stream.bytesToString());
}
else {
  print(response.reasonPhrase);
}
```

### Result
```json
{
    "id": "919826057434112010",
    "filename": "waifu.jpg",
    "size": 644318,
    "url": "https://cdn.discordapp.com/attachments/858938620425404426/919826057434112010/waifu.jpg",
    "proxy_url": "https://media.discordapp.net/attachments/858938620425404426/919826057434112010/waifu.jpg",
    "width": 1414,
    "height": 1000,
    "content_type": "image/png"
}
```