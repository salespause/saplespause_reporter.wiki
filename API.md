# API
## BlackList
| Path | Description | Parameter |
| :--: | :---: | :--: |
| POST /black_lists | Create black list ブラックリストの作成 | home_id(int), name(string)　|
| POST /black_lists/:id/add | Add someone to black list ブラックリストに人を追加 | image or image_url(string) | 

### create
create black list

```console
$ curl http://localhost:3000/api/v1/black_lists?name=test &home_id=1
```

```json
{
  "success": true,
  "id": 1,
  "name": "test "
}
```

### add 
```console
$ http://localhost:3000/api/v1/black_lists/1/add + image_file
$ http://localhost:3000/api/v1/black_lists/1/add?image_url=http://funkisya.com/wp-content/uploads/2015/04/328.jpg
```

```json
{
  "success": true
}
```


## CapturedImage
| Path | Description | Parameter |
| :--: | :---: | :--: |
| POST /captured_images | Create captured image キャプチャの作成 | content　|
| GET /captured_images/:id/check | Check the person accoding to blacklist | black_list_id(int) | 


### POST /captured_images
```console
$ http://localhost:3000/api/v1/captured_images
```

```json
{
  "captured_image": {
    "id": 2,
    "image_url": "https://s3-ap-northeast-1.amazonaws.com/dev.notification-repoter/uploads/captured_image/content/2/akiko4.jpg",
    "face_id": "f3614691-9d0b-44d0-97ec-465e735e6cc4"
  }
}
```

### GET /captured_images/:id/check 
```console
$ http://localhost:3000/api/v1/captured_images/2/check?black_list_id=1
```

```json
{
  "result": {
    "id": 2,
    "is_valid": true,
    "image_url": "https://s3-ap-northeast-1.amazonaws.com/dev.notification-repoter/uploads/captured_image/content/2/akiko4.jpg",
    "face_id": "f3614691-9d0b-44d0-97ec-465e735e6cc4",
    "value": 0.66920954
  }
}
```