|Aa 기능|Method|URL|request|response|
|:--:|:--:|:----:|:--------:|:----:|
|Todo 생성|POST|/api/todos|{ title : 'String', content : 'String' }| 등록된 Todo Success성공코드|
|Todo 전체 조회|Get|/api/todos| | 등록된 모든 Todo 정보와 Ok코드|
|Todo 단 건 조회|Get|/api/todos/{id}| | 선택된 Todo 정보와 Todo에 있는 모든 Comment 정보 OK코드|
|Todo 수정|PUT|/api/todos/{id}| { title : 'String', content : 'String' } | 수정된 Todo 정보와 OK코드|
|Todo 삭제|DELETE|/api/todos/{id}| |OK코드|
|Comment 생성|POST|/api/todos/{id}| { comment : 'String' } |생성된 Comment정보와 Success코드|
|Comment 수정|PUT|/api/todos/{id}/{comment-id}| { comment : 'String'}  | 수정된 Comment 정보와 OK 코드|
|Comment 삭제|DELETE|/api/todos/{id}/{comment-id}|  |OK코드|
|회원 가입| POST | /api/members/signup| { account : 'string', password : 'String'} | 회원정보와 OK코드|
|로그인| POST | /api/members/login| { account : 'string', password : 'String'} | JWT 토큰과 OK코드|
