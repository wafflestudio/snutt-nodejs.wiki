## GET /v1/bookmarks

관심강좌 조회

### Input (Example)
Query: `?year=2023&semester=1`

### Output (Example)
해당 학기 관심강좌 목록 반환
```json
{
    "year": 2023,
    "semester": 1,
    "lectures": [
        {
            "id": "63c152573ef71d00162f65cf",
            "academic_year": "1학년",
            "category": "창의와 융합",
            "class_time": "",
            "real_class_time": "",
            "class_time_json": [],
            "class_time_mask": [
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "classification": "교양",
            "credit": 2,
            "department": "기초교육원",
            "instructor": "김형렬",
            "lecture_number": "002",
            "quota": 1,
            "remark": "인성교육에 대한 대안적 접근 연구",
            "course_number": "054.002",
            "course_title": "학생자율연구 2"
        }
    ]
}
```