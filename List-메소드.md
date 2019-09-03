# DB 구조

ID | NAME | BOARD_ID

INTEGER| String|INTEGER

# 유의 사항


자바의 컬렉션인 리스트와 현재 디비의 리스트를 구분하기위해 

엔티티 의 리스트는 entity.list 로 표현 하겠습니다.




# 메소드

## CRUD 메소드

### CRETAE

url: @PostMapping("/making")

param : board_id , name (Integer, string)

return : entity.list

### READ

**// Find all List 모든 리스트 가져오기**

url : @GetMapping("/findall")

param : none

return : List<entity.List>

**//find one entity.list by list_id**

url: @PostMapping("/id")

param: id (Integer)

return :entity.list


### UPDATE

**//update**

url : @PostMapping("/update")
      @PutMapping("/update")

param : id , name (Integer, String)

return : entity.list

### DELETE

**//delete**

url : @DeleteMapping("/id")

param : id (Integer)

return : entity.list

## 추가 메소드

**//find card to list_id 리스트가 가지고있는 카드 모두 가져오기**

url: @PostMapping("/cards/id")

param : id (Integer) (list 의 테이블 아이디 값)

return: List<Card>

