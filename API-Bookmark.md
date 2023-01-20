## GET /v1/bookmarks

관심강좌 조회

### Input (Example)

#### Query:
`?year=2023&semester=1`

name | description | example
---- | ---- | ----
year | 년도 | `2023`
semester | 학기 - 1(봄),2(여름),3(가을),4(겨울) | `1`

### Output (Example)
해당 학기 관심강좌 목록 반환
```json
{
    "year": 2023,
    "semester": 1,
    "lectures": [
        {
            "id": "63c152573ef71d00162f65d2",
            "academic_year": "1학년",
            "category": "창의와 융합",
            "class_time": "금(6-3)",
            "real_class_time": "금(14:00~16:50)",
            "class_time_json": [
                {
                    "id": "63c152573ef71d00162f65d3",
                    "day": 4.0,
                    "place": "83-401",
                    "startTime": "14:00",
                    "endTime": "16:50",
                    "length": 3.0,
                    "startPeriod": 6.0
                }
            ],
            "class_time_mask": [0, 0, 0, 0, 258048, 0, 0],
            "classification": "교양",
            "credit": 1,
            "department": "기초교육원",
            "instructor": "",
            "lecture_number": "003",
            "quota": 20,
            "remark": "권리와 가치 * 지도교수 미정으로 수강제한",
            "course_number": "054.003",
            "course_title": "학생자율세미나"
        }
    ]
}
```


***
## POST /v1/bookmarks/lecture
강의를 관심강좌 지정합니다. 해당 강의학기 관심강좌에 추가됩니다.

### body
name | description | example
---- | ---- | ----
lecture_id | 강좌 아이디 | `63c152573ef71d00162f65cf`

### Output
`200 empty`

### 에러
- 강의 존재하지 않음: 404, errorcode: 0x4003
- 이미 관심강좌 처리된 경우: 에러처리하지 않고 200 반환 (중복등록 되지 않음)

***
## DELETE /v1/bookmarks/lecture
강의를 관심강좌에서 삭제합니다. 해당 강의학기 관심강좌에서 삭제됩니다.

### body
name | description | example
---- | ---- | ----
lecture_id | 강좌 아이디 | `63c152573ef71d00162f65cf`

### Output
`200 empty`

### 에러
- 강의 존재하지 않음: 404, errorcode: 0x4003
- 관심강좌로 등록되지 않은 경우: 에러처리하지 않고 200 반환
