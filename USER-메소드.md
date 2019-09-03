# User DB 구조

ID | USERID | NAME | PWD | EMAIL |IMG_URL

Long| String|String |String|String|String

로 구성되어있습니다.

# 메소드

## CRUD 메소드

### CRETAE

**//Create**

url: @PostMapping("/making")

param: user_id,pwd,email,name   (string)

return: user

### READ

**//Read all 모든 유저 정보 가져오기**


url :   @GetMapping("/findall")

param: none

return : List<User>

**//Read one**

url : @PostMapping("/id")

param: id  (테이블 id long)

return: user

**//find user by user_id user의 아이디로 유저정보 가져오기**

url:    @PostMapping("/user_id")

param : user_id  (string)

return : user

### UPDATE

**//change User info**

url: @PutMapping("/update")

param : id,password,email,name  (long, String *)

return : (바뀐) user

### DELETE

**//Delete user**

url:   @DeleteMapping("/id")

param: id (long)

return : (삭제한) user


***

## 추가 메소드

### 유저 관련

**//find board by user**

url:    @PostMapping("/boards/id")

param : id (long)  

return : List<board> (리스트 형식의 보드)


**//change User password**

url:    @PostMapping("/change_password")

param: id,password (long,string)    

return : (바뀐) user

** //userid check **

url:    @PostMapping("/check")

param: user_id (String)

return : 중복되면 False 를 준다. 중복안되면 True


** //Login check  **

url:    @PostMapping("/login_user")

param: user_id, password (string*)

return :    유저 / 문제가있을 시 Error


### 팀 관련

**//addTeam**

url:    @PostMapping("/addteam")

param: id, team_id (long,integer) (user테이블아이디,팀테이블아이디)    

return : User


**//find belong teams**

url:    @PostMapping("/findteam")

param : id (long)    

return : List<Team>



