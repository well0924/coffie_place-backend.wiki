# 1.문제상황 

자유게시판에서 상세조회 페이지에서 이전글/다음글을 보여주는 기능을 만드는 중에서 repository에 만들어 놓은 쿼리에서 실행을 할 때 데이터 베이스 상에서 쿼리를 작성해서 실행을 하면 정상적으로 작동이 되었지만 실행을 하면 에러가 발생

![Image](https://github.com/well0924/coffie_placeVol.02/assets/89343159/b3bf1834-5ff8-463e-8f67-fe7483f8172c)

No converter found capable of converting from type 
[org.springframework.data.jpa.repository.query.AbstractJpaQuery$TupleConverter$TupleBackedMap] to type [com.example.coffies_vol_02.board.domain.dto.response.BoardNextPreviousDto]

# 2.원인

jpa 쿼리는 보통 맵핑된 엔티티 인스턴스를 결과로 실행을 하지만 네이티브쿼리를 사용하면 결과를 Object를 반환한다.

# 3.해결책

1.해당 게시글을 조회하는 Dto를 인터페이스로 변경

![Image](https://github.com/well0924/coffie_placeVol.02/assets/89343159/76f54745-933c-41b3-b1c1-eb615e39adb6)

2.쿼리를 작성시 컬럼에 별칭을 넣기.

![Image](https://github.com/well0924/coffie_placeVol.02/assets/89343159/24218730-9f2c-40d6-86fd-73be09062a49)




