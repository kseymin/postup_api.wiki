# DB 구조

ID | name | Description

Integer|String|string

# 메소드 설명

**//create Team**

url:    @PostMapping("/making")

param: name,description (String*)

return: team

**//search Team by id**

url: @PostMapping("/id")

param : id (Integer)

return: team

**//delete team**

url: @DeleteMapping("/id")

param: id (Integer)

return : team
 
**//update**

url : @PostMapping("/update")
      @PutMapping("/update")

param: id , name ,description (integer, string, string)

return : team