# 1.jpa n+1문제

상황: 자유게시판 글 목록을 조회시 게시글과 관련된 회원 + 좋아요 댓글의 내용이 계속 나오는 상황

n+1문제를 방지를 하기 위해서 기본적으로 언급이 되는 것은 

1.fetch를 Lazy로 선언하기. 

2.ToString.Exclude를 사용하기.

3.@JosonIgnore를 사용하기.


->위 3가지의 방법으로는 해당 문제를 해결을 하지 못했다.

 그래서 찾아보던 중에 query dsl에서 나와 있는 쿼리에 fetchJoin()을 적용을 하기로 했다.

->사용하기 전의 쿼리의 사진

```
id: DESC
direction:DESC
prop:id
orderByExpression:board.id
Hibernate: 
    select
        board0_.id as id1_0_,
        board0_.created_time as created_2_0_,
        board0_.updated_time as updated_3_0_,
        board0_.board_author as board_au4_0_,
        board0_.board_contents as board_co5_0_,
        board0_.board_title as board_ti6_0_,
        board0_.file_group_id as file_gro7_0_,
        board0_.useridx as useridx10_0_,
        board0_.pass_wd as pass_wd8_0_,
        board0_.read_count as read_cou9_0_ 
    from
        tbl_board board0_ 
    order by
        board0_.id desc limit ?
Hibernate: 
    select
        member0_.id as id1_9_0_,
        member0_.created_time as created_2_9_0_,
        member0_.updated_time as updated_3_9_0_,
        member0_.member_name as member_n4_9_0_,
        member0_.password as password5_9_0_,
        member0_.role as role6_9_0_,
        member0_.user_addr1 as user_add7_9_0_,
        member0_.user_addr2 as user_add8_9_0_,
        member0_.user_age as user_age9_9_0_,
        member0_.user_email as user_em10_9_0_,
        member0_.user_gender as user_ge11_9_0_,
        member0_.user_id as user_id12_9_0_,
        member0_.user_phone as user_ph13_9_0_ 
    from
        tbl_user member0_ 
    where
        member0_.id=?
Hibernate: 
    select
        likes0_.board_id as board_id2_5_0_,
        likes0_.id as id1_5_0_,
        likes0_.id as id1_5_1_,
        likes0_.board_id as board_id2_5_1_,
        likes0_.useridx as useridx3_5_1_ 
    from
        tbl_like likes0_ 
    where
        likes0_.board_id=?
Hibernate: 
    select
        likes0_.board_id as board_id2_5_0_,
        likes0_.id as id1_5_0_,
        likes0_.id as id1_5_1_,
        likes0_.board_id as board_id2_5_1_,
        likes0_.useridx as useridx3_5_1_ 
    from
        tbl_like likes0_ 
    where
        likes0_.board_id=?
Hibernate: 
    select
        likes0_.board_id as board_id2_5_0_,
        likes0_.id as id1_5_0_,
        likes0_.id as id1_5_1_,
        likes0_.board_id as board_id2_5_1_,
        likes0_.useridx as useridx3_5_1_ 
    from
        tbl_like likes0_ 
    where
        likes0_.board_id=?
Hibernate: 
    select
        likes0_.board_id as board_id2_5_0_,
        likes0_.id as id1_5_0_,
        likes0_.id as id1_5_1_,
        likes0_.board_id as board_id2_5_1_,
        likes0_.useridx as useridx3_5_1_ 
    from
        tbl_like likes0_ 
    where
        likes0_.board_id=?
Hibernate: 
    select
        likes0_.board_id as board_id2_5_0_,
        likes0_.id as id1_5_0_,
        likes0_.id as id1_5_1_,
        likes0_.board_id as board_id2_5_1_,
        likes0_.useridx as useridx3_5_1_ 
    from
        tbl_like likes0_ 
    where
        likes0_.board_id=?
id: DESC
direction:DESC
prop:id
orderByExpression:board.id
Hibernate: 
    select
        count(board0_.id) as col_0_0_ 
    from
        tbl_board board0_ 
    order by
        board0_.id desc limit ?
```

query dsl로 작성한 게시글 목록

```
 @Override
 public Page<BoardDto.BoardResponseDto> boardList(Pageable pageable) {
        QBoard qBoard = QBoard.board;
     
        List<BoardDto.BoardResponseDto>result = jpaQueryFactory
                .select(new QBoardDto_BoardResponseDto(qBoard))
                .from(qBoard)
                .orderBy(getAllOrderSpecifiers(pageable.getSort()).toArray(OrderSpecifier[]::new))
                .limit(pageable.getPageSize())
                .offset(pageable.getOffset())
                .distinct()
                .fetch();

        Integer totalCount = jpaQueryFactory
                .select(QBoard.board.count())
                .from(QBoard.board)
                .orderBy(getAllOrderSpecifiers(pageable.getSort()).toArray(OrderSpecifier[]::new))
                .limit(pageable.getPageSize())
                .offset(pageable.getOffset())
                .distinct()
                .fetch()
                .size();

        return new PageImpl<>(result,pageable,totalCount);
    }
```

# 2.해결 방안

1.fetchjoin()을 활용을 해서 불필요한 데이터를 가져오기.

2.@BatchSize()를 활용해서 @OneToMany어노테이션과 관련된 객체의 쿼리를 줄이기.

우선 1번부터 시작을 하면 이러하다.

fetchjoin():조인을 하는 대상 데이터를 즉시 로딩하는 메서드이다. 보통은 @ManyToOne어노테이션이 붙어 있으면 fetchjoin()으로 한다.

변경된 소스

```
@Override
public Page<BoardDto.BoardResponseDto> boardList(Pageable pageable) {
        QBoard qBoard = QBoard.board;
        QMember qMember = QMember.member;
        QLike qLike = QLike.like;
	  
        List<BoardDto.BoardResponseDto>result = jpaQueryFactory
                .select(new QBoardDto_BoardResponseDto(qBoard))
                .from(qBoard)
                .join(qBoard.member,qMember).fetchJoin()
                .limit(pageable.getPageSize())
                .offset(pageable.getOffset())
                .distinct()
                .fetch();

        Integer totalCount = jpaQueryFactory
                .select(QBoard.board.count())
                .from(QBoard.board)
                .limit(pageable.getPageSize())
                .offset(pageable.getOffset())
                .distinct()
                .fetch()
                .size();

        return new PageImpl<>(result,pageable,totalCount);
}
```

위와같이 변경을 한뒤 실행을 하면 firstResult/maxResults specified with collection fetch; applying in memory!라는 경고문구가 나온다.

쿼리를 실행을 하는데는 정상적으로 나왔지만 메모리에 뭔가 문제가 있다라고 경고를 해서 찾아봤더니 fetchjoin()과 pagination을 같이 사용을 하면 

모든 데이터를 전부 가져와 메모리에서 걸러낸다는 의미이다. 이 경고를 해결하는 방법은 간단했다.

위에 있는 목록 쿼리에서 limit 와 offset을 없애면 된다.

수정후의 코드는 이러하다.
```
   @Override
    public Page<BoardDto.BoardResponseDto> boardList(Pageable pageable) {

        List<BoardDto.BoardResponseDto> boardList = new ArrayList<>();

        QBoard qBoard = QBoard.board;
        QMember qMember = QMember.member;
        QLike qLike = QLike.like;

        List<Board>result = jpaQueryFactory
                .select(qBoard)
                .from(qBoard)
                .join(qBoard.member,qMember).fetchJoin()
                .orderBy(getAllOrderSpecifiers(pageable.getSort()).toArray(OrderSpecifier[]::new))
                .distinct()
                .fetch();

        int totalCount = jpaQueryFactory
                .select(QBoard.board.count())
                .from(QBoard.board)
                .orderBy(getAllOrderSpecifiers(pageable.getSort()).toArray(OrderSpecifier[]::new))
                .limit(pageable.getPageSize())
                .offset(pageable.getOffset())
                .distinct()
                .fetch()
                .size();

        for (Board board : result) {
            BoardDto.BoardResponseDto responseDto = BoardDto.BoardResponseDto
                    .builder()
                    .id(board.getId())
                    .boardTitle(board.getBoardTitle())
                    .boardContents(board.getBoardContents())
                    .boardAuthor(board.getBoardAuthor())
                    .passWd(board.getPassWd())
                    .fileGroupId(board.getFileGroupId())
                    .readCount(board.getReadCount())
                    .createdTime(board.getCreatedTime())
                    .updatedTime(board.getUpdatedTime())
                    .build();

            boardList.add(responseDto);
        }

        return new PageImpl<>(boardList,pageable,totalCount);
	
	}
```

2번의 해결책으로는 @BatchSize가 있다.

우선 @BatchSize는 연관 엔티티를 조회를 할때 sql의 in절을 활용해서 조회를 하는 어노테이션이다.

사용하는 방법은 전역적으로 설정파일에 설정하는 방식과 어노테이션을 활용해서 세부적으로 정하는 방법이 있다.
```
    @BatchSize(size = 100)
    @OneToMany(mappedBy = "board",fetch = FetchType.LAZY,cascade = CascadeType.ALL)
    @JsonIgnore
    private Set<Like> likes = new LinkedHashSet<>();
```
이렇게 어노테이션을 설정을 하면 연관된 엔티티를 조회할 때 지정된 size만큼 SQL의 IN절을 사용해서 조회한다.
그렇다고 size의 숫자를 크게 지정을 하면 데이터베이스의 성능에 문제가 있기에 100~1000까지로 숫자를 정해서
하도록 하자.

이렇게 지정을 하고 난뒤에 쿼리를 조회를 하면 이렇다.

```
id: DESC
direction:DESC
prop:id
orderByExpression:board.id
Hibernate: 
    select
        distinct board0_.id as id1_0_0_,
        member1_.id as id1_9_1_,
        board0_.created_time as created_2_0_0_,
        board0_.updated_time as updated_3_0_0_,
        board0_.board_author as board_au4_0_0_,
        board0_.board_contents as board_co5_0_0_,
        board0_.board_title as board_ti6_0_0_,
        board0_.file_group_id as file_gro7_0_0_,
        board0_.useridx as useridx10_0_0_,
        board0_.pass_wd as pass_wd8_0_0_,
        board0_.read_count as read_cou9_0_0_,
        member1_.created_time as created_2_9_1_,
        member1_.updated_time as updated_3_9_1_,
        member1_.member_name as member_n4_9_1_,
        member1_.password as password5_9_1_,
        member1_.role as role6_9_1_,
        member1_.user_addr1 as user_add7_9_1_,
        member1_.user_addr2 as user_add8_9_1_,
        member1_.user_age as user_age9_9_1_,
        member1_.user_email as user_em10_9_1_,
        member1_.user_gender as user_ge11_9_1_,
        member1_.user_id as user_id12_9_1_,
        member1_.user_phone as user_ph13_9_1_ 
    from
        tbl_board board0_ 
    inner join
        tbl_user member1_ 
            on board0_.useridx=member1_.id 
    order by
        board0_.id desc
id: DESC
direction:DESC
prop:id
orderByExpression:board.id
Hibernate: 
    select
        distinct count(board0_.id) as col_0_0_ 
    from
        tbl_board board0_ 
    order by
        board0_.id desc limit ?
Hibernate: 
    select
        likes0_.board_id as board_id2_5_1_,
        likes0_.id as id1_5_1_,
        likes0_.id as id1_5_0_,
        likes0_.board_id as board_id2_5_0_,
        likes0_.useridx as useridx3_5_0_ 
    from
        tbl_like likes0_ 
    where
        likes0_.board_id in (
            ?, ?, ?, ?, ?
        )
```
완전히 n+1을 해결을 할 수는 없지만 그래도 1+1식으로 쿼리를 만들어서 성능을 올릴 수 있게 되었다.
조회속도도 460ms에서 290ms로 전보다는 성능을 개선을 할 수 있게 되었다.


