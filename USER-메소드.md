# User DB 구조

ID | USERID | NAME | PWD | EMAIL |IMG_URL
Long| String|String |String|String|String
로 구성되어있습니다.

# 메소드

**//Create**

url: @PostMapping("/making")

요청데이터:user_id,pwd,email,name   (string)

결과값: 유저

**//Read all**


url :   @GetMapping("/findall")

결과값 : 리스트 형식의 유저

**//Read one**

url : @PostMapping("/id")

요청데이터: id  (테이블 id long)

결과값: 유저

**//user serach by user_id**

url:    @PostMapping("/user_id")

요청데이터 : user_id  (string)

결과 : 유저

**//find board by user**

url:    @PostMapping("/boards/id")

요청데이터: id (long)  

결과 : 리스트 형식의 보드

**//change User info**

url: @PutMapping("/update")

요청데이터 : id,password,email,name  (long, String *)

결과 : (바뀐) 유저


**//change User password**

url:    @PostMapping("/change_password")

요청데이터: id,password (long,string)    

결과 : (바뀐) 유저

**//addTeam**

url:    @PostMapping("/addteam")

요청데이터: id, team_id (long,integer) (user테이블아이디,팀테이블아이디)    

결과 : 유저


**//find belong teams**

url:    @PostMapping("/findteam")

요청데이터 : id (long)    

결과 : 리스트 형태의 해당하는 팀 

**//Delete user**

url:   @DeleteMapping("/id")

요청 데이터: id (long)

결과 : (삭제한) 유저

** //userid check **

url:    @PostMapping("/check")

요청데이터: user_id (String)

결과 : 중복되면 False 를 준다. 중복안되면 True


** //Login check and throw User **

url:    @PostMapping("/login_user")

요청데이터: user_id, password (string*)

결과 :    유저 / 문제가있을 시 Error

