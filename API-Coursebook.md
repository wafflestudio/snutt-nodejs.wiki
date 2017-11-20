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

**_유저가 로그인되어있다면 [[https://github.com/wafflestudio/snutt/wiki/API-Timetable#get-tablesrecent]]를 사용하기 바랍니다._**

### Output (Example)
```json
{
  "_id": "578ce7342d083d87714004bc",
  "semester": 4,
  "year": 2015
}
```

## GET course_books/official
sugang.snu.co.kr의 강의계획서 주소를 얻습니다.

### Input (Example)
Query: `?year=2017&semester=1&course_number=4190.210&lecture_number=001`

### Output (Example)
```json
{
  "url": "http://sugang.snu.ac.kr/sugang/cc/cc103.action?openSchyy=2017&openShtmFg=U000200001&openDetaShtmFg=U000300001&sbjtCd=4190.210&ltNo=001&sbjtSubhCd=000"
}
```