# APIs
모든 API url 앞에는 `/api/` prefix
***
## POST auth/register_local/
페이스북이 아닌 로컬 계정으로 회원가입합니다.

name | description | example
---- | ---- | ----
id | 유저 아이디 | `'snutt'`
password | 비밀번호 | `'abcd'`

### Output
200 코드와 함께
```
ok
```
다시 로그인하여 토큰을 받아야합니다.

***
## POST auth/login_local/
페이스북이 아닌 로컬 계정으로 로그인합니다.

name | description | example
---- | ---- | ----
id | 유저 아이디 | `'snutt'`
password | 비밀번호 | `'abcd'`

### Output
Token

***
## POST search_query/
강의를 검색합니다. `tags/:year/:semester/`로부터 교과 구분, 학점, 학년, 강사, 학과, 교양영역 정보를 받아올 수 있습니다. input의 각 member는 AND 연산이고 time_mask를 제외한 member 안의 원소들은 OR 연산입니다.

member | description | example
---- | ---- | ----
year | 연도 | `2016`
semester | 학기 ('1', 'S', '2', 'W'가 아닌 1, 2, 3, 4) | `1`
title | Optional. 강의명. 정규표현식을 통해 유사한 강의명을 모두 검색합니다. | `"수학 및 연습 1"` or `"수및연1"`
classification | Optional. 교과 구분 배열 | `["전필", "전선"]`
credit | Optional. 학점 배열 | `[2, 3]`
academic_year | Optional. 학년 배열 | `["3학년", "4학년"]`
instructor | Optional. 강사 배열 | `["하순회", "엄현상"]`
department | Optional. 학과 배열 | `["컴퓨터공학부", "국어교육과"]`
category | Optional. 교양영역 배열 | `["문화와 예술", "체육"]`
time_mask | Optional. 시간 검색. 32bit signed int 6개의 배열을 받습니다. 각 entry는 30bit 길이의 non-negative numeric bitmask입니다. 첫번째 원소가 월요일이고 마지막 원소는 토요일입니다. MSB가 0교시이며 2bit가 1시간입니다. **Exact match가 아닌 해당 mask 안에 있는 강의를 검색합니다.**| 화요일과 목요일, 각 13교시부터 1시간 동안 진행할 때 `[0, 12, 0, 12, 0, 0]`
### Sample Input
```json
{
    "year":2016,실
    "semester":1,
    "title":"공연실1"
}
```

### Sample Output
```json
[
  {
    "year": 2016,
    "semester": 1,
    "classification": "전선",
    "department": "전기·정보공학부",
    "academic_year": "3학년",
    "course_number": "400.320",
    "lecture_number": "001",
    "course_title": "공학연구의 실습 1",
    "credit": 1,
    "class_time": "토(1-2)",
    "instructor": "이혁재",
    "quota": 20,
    "enrollment": 4,
    "remark": "",
    "category": "",
    "_id": "576e4c63448362ae249e73e6",
    "class_time_mask": [
      0,
      0,
      0,
      0,
      0,
      251658240
    ],
    "class_time_json": [
      {
        "day": 5,
        "start": 1,
        "len": 2,
        "place": "301-103",
        "_id": "576e4c63448362ae249e73e7"
      }
    ],
    "__v": 0
  },
  {
    "year": 2016,
    "semester": 1,
    "classification": "전선",
    "department": "컴퓨터공학부",
    "academic_year": "3학년",
    "course_number": "400.320",
    "lecture_number": "002",
    "course_title": "공학연구의 실습 1",
    "credit": 1,
    "class_time": "화(13-1)/목(13-1)",
    "instructor": "이제희",
    "quota": 15,
    "enrollment": 11,
    "remark": "®컴퓨터공학부 및 제2전공생만 수강가능",
    "category": "",
    "_id": "576e4c63448362ae249e73e8",
    "class_time_mask": [
      0,
      12,
      0,
      12,
      0,
      0
    ],
    "class_time_json": [
      {
        "day": 1,
        "start": 13,
        "len": 1,
        "place": "302-308",
        "_id": "576e4c63448362ae249e73ea"
      },
      {
        "day": 3,
        "start": 13,
        "len": 1,
        "place": "302-308",
        "_id": "576e4c63448362ae249e73e9"
      }
    ],
    "__v": 0
  }
]
```
***
## GET tags/:year/:semester/update_time/
태그가 업데이트된 시각을 반환합니다. 클라이언트는 매번 태그를 조회하지 않고 업데이트 시각을 비교하여 필요할 때만 호출하여야 합니다.
### Output (Example)
```
1459671122285
```
***
## GET tags/:year/:semester/
태그의 전체 목록을 반환합니다. 클라이언트는 매번 태그를 조회하지 않고, `tags/:year/:semester/update_time/`로부터 업데이트 시각을 비교하여 필요할 때만 호출하여야 합니다.
### Output
정렬된 태그 목록과 업데이트 시각을 반환합니다.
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
  ],
  "category": [
    "과학적 사고와 실험",
    "문화와 예술",
    "..."
  ],
  "updated_at": 1459671122285
}
```
***
## GET tables/
유저가 가진 테이블 목록을 반환합니다.
### OUTPUT (Example)
``` JSON
[
  {
    "year": 2016,
    "semester": 1,
    "title": "나의 시간표",
    "_id": "56d40a486adb94bf3dc47eb2",
    "updated_at": "2016-06-30T07:56:03.324Z"
  },
  {
    "year": 2016,
    "semester": 1,
    "title": "나의 시간표(copy)",
    "_id": "56d40bf01bfb7d233f82b074",
    "updated_at": "2016-07-01T08:01:06.648Z"
  }
]
```
***
## POST tables/
테이블을 새로 생성합니다.

name | description | example
---- | ---- | ----
year | 연도 | `2016`
semester | 학기 | `4`
title | 테이블 이름 | `'나의 테이블'`

### Output (Example)
생성된 테이블 id 반환
```
56d40a486adb94bf3dc47eb2
```
같은 이름의 테이블이 존재하는 등의 발생시 500
***
## GET tables/:id/
해당 테이블의 정보를 반환합니다.
### Output
```JSON
{
  "year": 2016,
  "semester": 1,
  "title": "나의 시간표",
  "_id": "56d40a486adb94bf3dc47eb2",
  "lecture_list": [
    "..."
  ],
  "updated_at": "2016-07-01T08:01:06.648Z"
}
```
***
## DELETE tables/:id/
해당 테이블을 삭제합니다.
### Output
```
ok
```
실패시 500 상태 코드와 함께
```
delete timetable failed
```
***
## POST tables/:id/copy/
테이블을 복사하고 복사된 테이블의 id를 반환합니다.
### Output (Example)
```
56d40a486adb94bf3dc47eb2
```
같은 이름의 테이블이 존재하는 등의 발생시 500
***
## PUT tables/:id/
테이블의 타이틀을 업데이트합니다.

name | description | example
---- | ---- | ----
title | 새 테이블 이름 | `'나의 테이블'`
### Output
업데이트된 테이블의 _id

실패시 500 상태 코드와 함께
```
update timetable title failed
```
***
## POST tables/:id/lecture/
테이블에 강의를 삽입합니다.

name | description | example
---- | ---- | ----
lecture | json object of lecture to add |
### Output
삽입된 lecture의 JSON Object

실패시 에러 상태코드(404, 500)와 함께 해당하는 에러메세지 출력
***
## PUT tables/:table_id/lecture/:lecture_id
테이블에 있는 강의를 업데이트합니다.

### Input
업데이트할 강의의 JSON. 강의 JSON 전체가 아닌 업데이트하고자 하는 일부 요소만을 포함합니다. course_number와 lecture_number는 수정할 수 없으며 에러가 반환됩니다.
### Output
업데이트된 lecture object
실패시 에러 상태코드(404, 500)와 함께 해당하는 에러메세지 출력
***
## DELETE tables/:id/lecture/
테이블에서 강의를 삭제합니다.

name | description | example
---- | ---- | ----
lecture_id | 삭제할 강의의 `_id`| `'56d40a486adb94bf3dc47eb2'`
### Output
```
ok
```
실패시 에러 상태코드(404, 500)와 함께 해당하는 에러메세지 출력