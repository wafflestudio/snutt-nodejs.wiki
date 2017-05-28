# APIs

## Authentication
헤더에 다음 정보를 추가하여야 합니다.

name | description
---- | ----
x-access-apikey | app마다 주어지는 고유한 api key입니다. 서버 관리자에게 문의 바람. `/terms_of_service`, `/privacy_policy`, `/member`를 제외한 api에 필수
x-access-token | 로그인 시 주어지는 토큰입니다. `/terms_of_service`, `/privacy_policy`, `/member`, `/colors`, `/course_books`, `/search_query`, `/tags`, `/app_version`을 제외한 api에 필수입니다.

에러 발생 시 `errcode`를 반환합니다.

```json
{
  "errcode": 8193,
  "message": "Failed to authenticate token."
}
```

***
## GET terms_of_service/
이용약관

### Output
HTML

***
## GET privacy_policy/
개인정보취급방침

### Output
HTML

***
## GET member/
개발자 정보

### Output
HTML

***
## GET colors/
**Deprecated**: `legacy` 색상 목록을 불러옵니다.

### Output
```json
{
  "message": "ok",
  "colors": [
    { "fg": "#2B8728", "bg": "#B6F9B2"},
    { "fg": "#45B2B8", "bg": "#BFF7F8"},
    { "fg": "#1579C2", "bg": "#94E6FE"},
    { "fg": "#A337A1", "bg": "#F6B5F5"},
    { "fg": "#B8991B", "bg": "#FFF49A"},
    { "fg": "#BA313B", "bg": "#FFB2BC"},
    { "fg": "#649624", "bg": "#DAF9B2"},
    { "fg": "#5249D7", "bg": "#DBD9FD"},
    { "fg": "#E27B35", "bg": "#FFDAB7"}
  ],
  "names": ["초록색", "하늘색", "파랑색", "보라색",
    "노랑색", "빨강색", "라임색", "남색", "오렌지색"]
}
```
***
## GET colors/:colorName
색상 목록을 불러옵니다. 현재 구현된 색상은 다음과 같습니다.
* legacy
* pastel : `legacy`와 같음
* vivid9_ios

### Output of `legacy`
```json
{
  "message": "ok",
  "colors": [
    { "fg": "#2B8728", "bg": "#B6F9B2"},
    { "fg": "#45B2B8", "bg": "#BFF7F8"},
    { "fg": "#1579C2", "bg": "#94E6FE"},
    { "fg": "#A337A1", "bg": "#F6B5F5"},
    { "fg": "#B8991B", "bg": "#FFF49A"},
    { "fg": "#BA313B", "bg": "#FFB2BC"},
    { "fg": "#649624", "bg": "#DAF9B2"},
    { "fg": "#5249D7", "bg": "#DBD9FD"},
    { "fg": "#E27B35", "bg": "#FFDAB7"}
  ],
  "names": ["초록색", "하늘색", "파랑색", "보라색",
    "노랑색", "빨강색", "라임색", "남색", "오렌지색"]
}
```
해당하는 이름의 색상 목록을 찾을 수 없을 경우 COLORLIST_NOT_FOUND 오류 번호를 반환.

***
## POST auth/request_temp/
임시 계정을 발급합니다.

### Output
```json
{
  "token" : "..."
}
```

***
## POST auth/register_local/
페이스북이 아닌 로컬 계정으로 회원가입합니다.

ID 룰은 `/^[a-z0-9]{4,32}$/i`, 패스워드 룰은 `/^(?=.*\d)(?=.*[a-z])\S{6,20}$/i`입니다.

name | description | example
---- | ---- | ----
id | 유저 아이디 | `snutt`
password | 비밀번호 | `abc1234`
email | 이메일 (optional) | 'snutt@gmail.com'

### Output
200 코드와 함께
```json
{
  "message" : "ok",
  "token" : "..."
}
```

***
## POST auth/login_local/
페이스북이 아닌 로컬 계정으로 로그인합니다.  
`application/x-www-form-urlencoded` 콘텐트 타입을 이용합니다.

name | description | example
---- | ---- | ----
id | 유저 아이디 | `snutt`
password | 비밀번호 | `abc1234`

### Output
```json
{
  "token" : "..."
}
```
***
## POST auth/login_fb/
페이스북 계정으로 로그인합니다. 계정이 존재하지 않는다면 새 계정을 생성합니다.

name | description | example
---- | ---- | ----
fb_id | 페이스북 id |
fb_token | Access token |

### Output
```json
{
  "token" : "..."
}
```