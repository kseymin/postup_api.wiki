# DB 구조

ID | DESCRIPTION | NAME | CARD_ID

INTEGER | STRING | STRING | INTEGER

# 메소드

## 기본 CRUD 메소드

### CREATE

// Create

url: @PostMapping("/making")

param : name , contents , card_id (String, String, Integer)

return : CardContent

### READ

// find all Cardcontent

url: @GetMapping("/findall")

param : none

return : List<CardContent>

// find one 

url : @PostMapping("/id")

param : id (Integer)

return : Cardcontent
 


### UPDATE

//update

url: @PostMapping("/update"), @PutMapping("/update")

param : id ,name ,contents (Integer , String ,String)

return : CardContent


### DELETE

//delete

url: @DeleteMapping("/id")

param : id 

return : CardContent

***

# 추가 메소드

// find datas by CardContent  해당하는 카드컨텐츠 가 가지고있는 모든 데이터들 가져오기

url:    @PostMapping("/datas/id")

param: id (Integer)(cardcontent_id 테이블아이디)

return : List<Data>    


