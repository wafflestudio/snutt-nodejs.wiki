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
* vivid_ios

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