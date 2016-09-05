## GET course_books/
현재 서버에 입력된 수강편람 목록을 불러옵니다.

강의 검색은 search query를 이용하세요.

### Output (Example)
목록을 가장 최근학기 순으로 반환.
```json
[
  {
    "_id": "578ce7342d083d87714004bc",
    "semester": 4,
    "year": 2015
  },
  {
    "_id": "57919b05747bb52e6af67eac",
    "semester": 3,
    "year": 2015
  }
]
```

## GET course_books/recent
가장 최근 학기의 수강편람을 불러옵니다.

### Output (Example)
```json
{
  "_id": "578ce7342d083d87714004bc",
  "semester": 4,
  "year": 2015
}
```