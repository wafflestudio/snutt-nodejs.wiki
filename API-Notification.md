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
