## GET user/info
유저 정보를 반환합니다.
### Output (Example)
```json
{
  "isAdmin": false,
  "regDate": "2016-08-06T04:38:10.852Z",
  "notificationCheckedAt": "2016-08-06T04:38:10.852Z",
  "email": "abcd@gmail.com"
}
```
***
## POST user/attach_fb
페이스북 계정을 연결합니다.
### Input

Name | Description | Example
---- | ----------- | -------
fb_name | 페이스북 이름 | `"John"`
fb_token | 페이스북 Access 토큰 |

### Output
갱신된 토큰을 반환합니다.
```json
{
  "token": "..."
}
```
***
## POST user/detach_fb
기존 페이스북 계정 연동을 해제합니다. ID 계정이 아니라면 해제할 수 없습니다.

### Output
갱신된 토큰을 반환합니다.
```json
{
  "token": "..."
}
```

***
## GET user/status_fb
페이스북 계정 연동 상태를 반환합니다.

### Output
```json
{
  "name": "John Smith",
  "attached": true
}
```