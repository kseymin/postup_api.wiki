# DB 구조

ID | DESCRIPTION | NAME | USER_ID

INTEGER | STRING | STRING | LONG

(USER_ID는 유저 테이블의 테이블 아이디)

# 메소드

**// Find All board **

url : @GetMapping("/findall")

param : none

return : list<board>

**// Create board**

url :  @PostMapping("/making")

param : user_id , name, description (Long , String ,String)    

return : board

**//Find one board**

url : @PostMapping("/id")

param : id  (integer)

return : board

**// Find all board  by User id  해당하는 유저의 보드 모두 가져오기**

url: @PostMapping("/findbyuser")

param : user_id (Long)

return : List<Board>


**//find list by board   보드안에 리스트 모두 가져오기**

url: @PostMapping("/lists/id")

param : id (integer) (board_id 값)

return : List <entity.List>

**//update board**

url : @PostMapping("/update")

param: id , name ,description (Integer , String , String)   

return : (바뀐) board

**//delete board**

url:    @DeleteMapping("/id")
 
param : id (Integer)

return : board