# DB 와 엔티티

현 프로젝트는 Hibernate를 이용하여 제작하였기때문에 VO,DTO,DAO를 모두 Entity 클래스로 만들었습니다.

그래서 이후 문서들은 DB테이블, 엔티티 등을 혼용하여 설명할 것입니다.


# 트렐로 와 비교하여 디비 테이블 설명

현 프로젝트는 트렐로를 기본으로 만들었기때문에 아래와 같은 사진으로 테이블명을 생성하였습니다.


![](https://github.com/kseymin/postup_api/blob/master/Readme_img/PostUp_%EC%84%A4%EB%AA%85.png)

# 전체 DB ERD

![](https://github.com/kseymin/postup_api/blob/master/Readme_img/erd_%EB%85%BC%EB%A6%AC%EB%AA%A8%EB%8D%B8_v0.1.png)


더 자세한 DB 테이블을 보고싶다면

프로그램을 실행하고

_**http://localhost:8080/h2-console/**_

접속 후  jdbc url:jdbc:h2:mem:testdb   ,  name : sa 

로 접속해서 확인 가능 합니다.

## 중요 참고 사항

User / Board / List / Card / CardContent / data

각 엔티티는 앞선 순서대로 부모의 역할을 하며 보드 없이는 리스트 를 만들 수없으며

리스트 없이 카드 를 만들수 없는 참조 형태로 만들어져 있습니다.


