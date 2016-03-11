# snutt
SNU Timetable

## APIs
All urls have `/api/` prefix
### POST auth/login_local/
name | description | example
---- | ---- | ----
id | 유저 아이디 | snutt
password | 비밀번호 | abcd

#### Output
Token

### POST search_query/
name | description | example
---- | ---- | ----
year | 연도 | 2016
semester | 학기 (1, S, 2, W가 아닌 1, 2, 3, 4) | 1
title | |
credit | |
professor | |
department | |
time | |

#### Output
JSON of lectures

### GET :year/:semester/update_time/
### GET :year/:semester/
### GET tables/
### POST tables/
### GET tables/:id/
### POST tables/:id/lecture/
###