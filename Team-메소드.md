# DB 구조

ID | name | Description

Integer|String|string

# 메소드

## CRUD 메소드

### CRETAE

**//create Team**

url:    @PostMapping("/making")

param: name,description (String*)

return: team

### READ

**// find whole Team 모든 팀 정보 가져오기**

url: @GetMapping("/findall")

param: none

return : List<Team>


**//find Team by id**

url: @PostMapping("/id")

param : id (Integer)

return: team

### UPDATE

**//update**

url : @PostMapping("/update")
      @PutMapping("/update")

param: id , name ,description (integer, string, string)

return : team

### DELETE

**//delete team**

url: @DeleteMapping("/id")

param: id (Integer)

return : team
 
