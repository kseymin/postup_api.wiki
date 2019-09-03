# DB 구조

ID | DESCRIPTION | NAME | LIST_ID

INTEGER | STRING | STRING | INTEGER


# 메소드

## 기본 CRUD 메소드



## CRETAE

**//Create **

url: @PostMapping("/making")

param : name,description , list_id (String, String, integer)

return: card

## READ

**// find all card **

url : @GetMapping("/findall")

param : none

return: List<Card>


**// find one card**

url : @PostMapping("/id")

param : id (integer)

return : card 


## UPDATE

**//update**

url : @PostMapping("/update"), @PutMapping("/update")

param: id , name ,description (Integer, String ,String)

return: card

## DELETE

**//delete**

url: @DeleteMapping("/id")

param: id (Integer)

return : card


***


# 추가메소드

**//Find cardcontents by  card_id 카드가 가지고있는 카드콘텐츠 모두를 얻어오는 메소드**

url: @PostMapping("/cardcontents/id")

param: id (Integer) (Card_id 값)

return : List<Cardcontent>

