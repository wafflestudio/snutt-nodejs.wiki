## GET tags/:year/:semester/update_time/
태그가 업데이트된 시각을 반환합니다. 클라이언트는 매번 태그를 조회하지 않고 업데이트 시각을 비교하여 필요할 때만 호출하여야 합니다.
### Output (Example)
```json
{
  "updated_at": 1459671122285
}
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
  "etc": [
    "E",
    "MO"
  ],
  "updated_at": 1459671122285
}
```