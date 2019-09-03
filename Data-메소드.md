# DB 구조

ID | DATA_URI | NAME | CARDCONTENT_ID

INTEGER | STRING | STRING | INTEGER

--> 데이터(문서,이미지등)는 서버에 저장하고 DB에는 저장한 데이터의 uri를 저장한다.

# 유의 사항

다른 엔티티들과는 다르게 편의를 위해 json이 아닌 형식으로 데이터를 보내는 메소드가있다

해당 하는 메소드는 따로 적어두겠습니다.

# 메소드
## CRUD 메소드

### CRETAE

//upload data

url : @PostMapping("/upload")

param : (not json /path parameter) cc_id , file ( Integer , File)
(해당하는 카드컨텐츠id, 저장할 데이터 Multiparf타입)

return : Data


### READ

**//Data Downlod to view **

// 링크형식으로 사용하기위해 만들어둔 메소드

// 사용 예시 : http://localhost:8080/data/download/PostUp_img_sample.png

url:    @GetMapping("/download/{filename:.+}")

param: (not json /path parameter) filename (String)

return : 해당하는 파일    

**// Data download **

url: @PostMapping("/download")

param : id (integer)

return : 해당하는 파일  


### UPDATE

-->삭제하고 다시만들어야한다.

### DELETE

**//delete**

url: @DeleteMapping("/id")

param: id (String)

return : Data

