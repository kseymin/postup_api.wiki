# User DB 구조

ID | USERID | NAME | PWD | EMAIL |IMG_URL

Long| String|String |String|String|String

로 구성되어있습니다.

# 메소드

**//Create**

url: @PostMapping("/making")

param: user_id,pwd,email,name   (string)

return: user

**//Read all**


url :   @GetMapping("/findall")

param: none

return : 리스트 형식의 유저

**//Read one**

url : @PostMapping("/id")

param: id  (테이블 id long)

return: user

**//user serach by user_id**

url:    @PostMapping("/user_id")

param : user_id  (string)

return : user

**//find board by user**

url:    @PostMapping("/boards/id")

param : id (long)  

return : List<board> (리스트 형식의 보드)

**//change User info**

url: @PutMapping("/update")

param : id,password,email,name  (long, String *)

return : (바뀐) user


**//change User password**

url:    @PostMapping("/change_password")

param: id,password (long,string)    

return : (바뀐) 유저

**//addTeam**

url:    @PostMapping("/addteam")

param: id, team_id (long,integer) (user테이블아이디,팀테이블아이디)    

return : 유저


**//find belong teams**

url:    @PostMapping("/findteam")

param : id (long)    

return : 리스트 형태의 해당하는 팀 

**//Delete user**

url:   @DeleteMapping("/id")

param: id (long)

return : (삭제한) 유저

** //userid check **

url:    @PostMapping("/check")

param: user_id (String)

return : 중복되면 False 를 준다. 중복안되면 True


** //Login check and throw User **

url:    @PostMapping("/login_user")

param: user_id, password (string*)

return :    유저 / 문제가있을 시 Error

