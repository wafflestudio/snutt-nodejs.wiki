
errcode| decimal | error name   | description
------ | ------- | ------------ | -----------
0x0000 | 0    | SERVER_FAULT | 서버 측의 오류입니다.
0x1001 | 4097 | NO_FB_ID_OR_TOKEN | FB ID 혹은 FB TOKEN이 주어지지 않았습니다.
0x1002 | 4098 | NO_YEAR_OR_SEMESTER | 연도 혹은 학기가 주어지지 않았습니다.
0x1003 | 4099 | NOT_ENOUGH_TO_CREATE_TIMETABLE | 연도, 학기, 혹은 Timetable 이름이 주어지지 않았습니다.
0x1004 | 4100 | NO_LECTURE_INPUT | 강의 객체가 주어지지 않았습니다.
0x1005 | 4101 | NO_LECTURE_ID | 강의 객체에 id 속성이 없습니다.
0x1006 | 4102 | ATTEMPT_TO_MODIFY_IDENTITY | Course number 혹은 lecture number는 수정할 수 없습니다.
0x1007 | 4103 | NO_TIMETABLE_TITLE | Timetable 이름이 주어지지 않았습니다.
0x1008 | 4104 | NO_REGISTRATION_ID | Registration ID가 주어지지 않았습니다.
0x1009 | 4105 | INVALID_TIMEMASK | Timemask가 json과 맞지 않거나 올바르지 않습니다.
0x100A | 4106 | INVALID_COLOR | Color 문자열이 올바른 hex 색상이 아닙니다. 올바른 색상) `"#FFFFFF"`
0x100B | 4107 | NO_LECTURE_TITLE | Lecture에 title을 넣어주세요.
0x2000 | 8192 | WRONG_API_KEY | API key가 올바르지 않습니다.
0x2001 | 8193 | NO_USER_TOKEN | 로그인이 필요하지만 user token이 주어지지 않았습니다.
0x2002 | 8194 | WRONG_USER_TOKEN | 잘못된 user token입니다.
0x2003 | 8195 | NO_ADMIN_PRIVILEGE | Admin 권한이 없습니다.
0x2004 | 8196 | WRONG_ID | 찾을 수 없는 ID입니다.
0x2005 | 8197 | WRONG_PASSWORD | 잘못된 password입니다.
0x2006 | 8198 | WRONG_FB_TOKEN | 잘못된 페이스북 token입니다.
0x2007 | 8199 | UNKNOWN_APP | (deprecated) 알 수 없는 app입니다.
0x3000 | 12288 | INVALID_ID | 조건에 맞지 않는 ID입니다. (api 설명 참조)
0x3001 | 12289 | INVALID_PASSWORD | 조건에 맞지 않는 password입니다. (api 설명 참조)
0x3002 | 12290 | DUPLICATE_ID | 이미 해당 ID가 존재합니다.
0x3003 | 12291 | DUPLICATE_TIMETABLE_TITLE | 이미 해당 이름의 타임테이블이 존재합니다.
0x3004 | 12292 | DUPLICATE_LECTURE | 이미 해당 course number와 lecture number의 강의가 존재합니다.
0x3005 | 12293 | ALREADY_LOCAL_ACCOUNT | 이미 ID와 password가 등록되어 있습니다.
0x3006 | 12294 | ALREADY_FB_ACCOUNT | 이미 연결된 페이스북 계정이 있습니다.
0x3007 | 12295 | NOT_LOCAL_ACCOUNT | 등록된 ID와 password가 없습니다.
0x3008 | 12296 | NOT_FB_ACCOUNT | 연결된 페이스북 계정이 없습니다.
0x3009 | 12297 | FB_ID_WITH_SOMEONE_ELSE | 이 FB ID는 다른 계정에 연결되어 있습니다.
0x300A | 12298 | WRONG_SEMESTER | 강의와 timetable의 학기가 맞지 않습니다.
0x300B | 12299 | NOT_CUSTOM_LECTURE | 강의가 custom lecture가 아닙니다.
0x300C | 12300 | LECTURE_TIME_OVERLAP | 강의 시간이 서로 겹칩니다.
0x300D | 12301 | IS_CUSTOM_LECTURE | 강의가 custom lecture입니다.
0x300E | 12302 | USER_HAS_NO_FCM_KEY | (서버 내부 전용) 유저에게 등록된 fcm key가 없습니다.
0x4000 | 16384 | TAG_NOT_FOUND | Tag를 찾을 수 없습니다.
0x4001 | 16385 | TIMETABLE_NOT_FOUND | Timetable을 찾을 수 없습니다.
0x4002 | 16386 | LECTURE_NOT_FOUND | Lecture를 찾을 수 없습니다.
0x4003 | 16387 | REF_LECTURE_NOT_FOUND | 편람 상의 lecture를 찾을 수 없습니다.
0x4004 | 16388 | USER_NOT_FOUND | (서버 내부 전용) 유저를 찾을 수 없습니다.
0x4005 | 16389 | COLORLIST_NOT_FOUND | 색상 목록을 찾을 수 없습니다.