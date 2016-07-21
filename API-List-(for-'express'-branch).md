# APIs
모든 API url 앞에는 `/api/` prefix

## Authentication
헤더에 다음 정보를 추가하여야 합니다.

name | description
---- | ---- | ----
x-access-apikey | app마다 주어지는 고유한 api key입니다. 서버 관리자에게 문의하세요. 모든 api에 필수입니다.
x-access-token | 로그인 시 주어지는 토큰입니다. 일부 api entry에는 필수가 아닙니다.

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
    "year":2016,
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

### Output
유저가 가진 테이블 목록을 반환합니다.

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
유저가 가진 테이블 목록을 반환합니다.

실패시 500 상태 코드와 함께
```
delete timetable failed
```
***
## POST tables/:id/copy/
테이블을 복사합니다.
### Output
유저가 가진 테이블 목록을 반환합니다.

같은 이름의 테이블이 존재하는 등의 발생시 500
***
## PUT tables/:id/
테이블의 타이틀을 업데이트합니다.

name | description | example
---- | ---- | ----
title | 새 테이블 이름 | `'나의 테이블'`
### Output
유저가 가진 테이블 목록을 반환합니다.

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
삽입된 lecture가 포함된 테이블 객체를 반환합니다.

실패시 에러 상태코드(404, 500)와 함께 해당하는 에러메세지 출력
***
## PUT tables/:table_id/lecture/:lecture_id
테이블에 있는 강의를 업데이트합니다.

### Input
업데이트할 강의의 JSON. 강의 JSON 전체가 아닌 업데이트하고자 하는 일부 요소만을 포함합니다. course_number와 lecture_number는 수정할 수 없으며 에러가 반환됩니다.
### Output트
업데이트된 lecture가 포함된 테이블 객체를 반환합니다.
실패시 에러 상태코드(404, 500)와 함께 해당하는 에러메세지 출력
***
## DELETE tables/:table_id/lecture/:lecture_id
테이블에서 강의를 삭제합니다.
### Output
삭제된 lecture가 있던 현재 테이블 객체를 반환합니다.

실패시 에러 상태코드(404, 500)와 함께 해당하는 에러메세지 출력

***
## GET notification/
현재 유저의 알림 목록을 반환합니다.

### URL Parameter
name | description | example
---- | ---- | ----
limit | (Optional) 가져올 알림 개수 | `20` (default)
offset | (Optional) 오프셋 (for paging) | `0` (default)
explicit | (Optional) 값에 관계없이 set되면 마지막 알림 체크 시간을 업데이트합니다(Unread count를 업데이트). 값이 주어지지 않으면 업데이트하지 않습니다. | `1`
### Output (Example)
```json
[
  {
    "_id": "5790dde848c19cee16668b24",
    "message": "'Test Timetable' 시간표의 '공연예술의 이해' 강의가 업데이트 되었습니다.",
    "created_at": "2016-07-21T14:36:24.322Z",
    "detail": {
      "lecture": {
        "course_title": "공연예술의 이해",
        "lecture_number": "001",
        "course_number": "042.023",
        "after": {
          "updated_at": 1469111784316,
          "course_title": "공연예술의 으미"
        },
        "before": {
          "course_title": "공연예술의 이해"
        }
      },
      "timetable_id": "578cdf57b805556d5e4f4d71"
    },
    "type": 2,
    "user_id": "578cb77b81d0bdfe3aef888f",
    "__v": 0
  },
  {
    "_id": "5790dde848c19cee16668b23",
    "message": "2015년도 겨울학기 수강 편람이 업데이트 되었습니다.",
    "created_at": "2016-07-21T14:36:24.306Z",
    "detail": {
      "updated": [
        {
          "course_title": "공연예술의 이해",
          "lecture_number": "001",
          "course_number": "042.023",
          "after": {
            "course_title": "공연예술의 으미"
          },
          "before": {
            "course_title": "공연예술의 이해"
          }
        }
      ],
      "removed": [],
      "created": []
    },
    "type": 1,
    "user_id": null,
    "__v": 0
  },
  {
    "_id": "5790de76756a8da1171269c4",
    "message": "'Test Timetable' 시간표의 '공연예술의 으미' 강의가 폐강되었습니다.",
    "created_at": "2016-07-21T14:38:46.786Z",
    "detail": {
      "lecture": {
        "course_title": "공연예술의 으미",
        "lecture_number": "001",
        "course_number": "042.023"
      },
      "timetable_id": "578cdf57b805556d5e4f4d71"
    },
    "type": 2,
    "user_id": "578cb77b81d0bdfe3aef888f",
    "__v": 0
  },
  {
    "_id": "5790de76756a8da1171269c3",
    "message": "2015년도 겨울학기 수강 편람이 업데이트 되었습니다.",
    "created_at": "2016-07-21T14:38:46.772Z",
    "detail": {
      "updated": [],
      "removed": [
        {
          "course_title": "공연예술의 으미",
          "lecture_number": "001",
          "course_number": "042.023"
        }
      ],
      "created": []
    },
    "type": 1,
    "user_id": null,
    "__v": 0
  }
]
```
`detail` 속성은 type에 따라 다른 구조를 가집니다. (나중에 더 자세히..)

***
## GET notification/count
현재 유저가 읽지 않은 알림의 개수를 반환합니다.

### Output (Example)
개수만 정수로 반환
```
7
```
