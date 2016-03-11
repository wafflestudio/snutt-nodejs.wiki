# APIs
모든 API url 앞에는 `/api/` prefix
***
## POST auth/login_local/
로그인합니다.

name | description | example
---- | ---- | ----
id | 유저 아이디 | `'snutt'`
password | 비밀번호 | `'abcd'`

### Output
Token

***
## POST search_query/
강의를 검색합니다.

name | description | example
---- | ---- | ----
year | 연도 | `2016`
semester | 학기 ('1', 'S', '2', 'W'가 아닌 1, 2, 3, 4) | `1`
title | 강의명 | `'수학 및 연습 1'`
credit | 학점 | `3`
professor | 강사 | `'하순회'`
department | 학과 | `'컴퓨터공학부'`
time | 시간 | 아래 참고
```JSON
{
  "day": 0,
  "start": 3,
  "len": 1.5,
  "place": "003-104"
},
{
  "day": 2,
  "start": 3,
  "len": 1.5,
  "place": "003-104"
}
```

### Output
JSON of lectures
***
## GET tags/:year/:semester/update_time/
태그가 업데이트된 시각을 반환합니다. 클라이언트는 response 전체를 string으로 저장한 후 exact match로 비교하는 것이 권장됩니다.
### Output (Example)
```
Mon Feb 29 2016 13:18:38 GMT+0900 (KST)
```
***
## GET tags/:year/:semester/
태그의 전체 목록을 반환합니다.
### Output
정렬된 태그 목록을 반환합니다.
```JSON
{
  "classification": [
    "교양",
    "전공",
    "전선",
    "..."
  ],
  "department": [
    "건설환경공학부",
    "건축학과",
    "..."
  ],
  "academic_year": [
    "1학년",
    "2학년",
    "석사",
    "..."
  ],
  "credit": [
    "1학점",
    "2학점",
    "..."
  ],
  "instructor": [
    "문봉길",
    "하순회",
    "..."
  ]
}
```
## GET tables/
유저가 가진 테이블 목록을 반환합니다.
### OUTPUT (Example)
``` JSON
[
  {
    "year": 2016,
    "semester": 1,
    "title": "나의 시간표",
    "_id": "56d40a486adb94bf3dc47eb2"
  },
  {
    "year": 2016,
    "semester": 1,
    "title": "나의 시간표(copy)",
    "_id": "56d40bf01bfb7d233f82b074"
  }
]
```
## POST tables/
테이블을 새로 생성합니다.

name | description | example
---- | ---- | ----
year | 연도 | `2016`
semester | 학기 | `4`
title | 테이블 이름 | `'나의 테이블'`

### Output (Example)
```JSON
{
  "year": 2016,
  "semester": 1,
  "title": "나의 테이블",
  "_id": "56d40a486adb94bf3dc47eb2"
}
```
에러 발생시 500
## GET tables/:id/
## DELETE tables/:id/
***
## POST tables/:id/copy/
테이블을 복사하고 복사된 테이블의 id를 반환합니다.
***
## PUT tables/:id/
테이블의 타이틀을 업데이트합니다.

name | description | example
---- | ---- | ----
title | 새 테이블 이름 | `'나의 테이블'`
블
### Output
JSON of updated timetable

## POST tables/:id/lecture/
## PUT tables/:id/lecture/
## DELETE tables/:id/lecture/
## POST tables/:id/lectures/