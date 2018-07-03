# EndPoint

### 로그인 & 회원가입 (/member)

| ROUTE	 | METHOD | DESCRIPTION |
| :-------- | :-------- | :-------- |
| /member | GET  | 아이디 리스트 |
| /member | POST | 회원가입(암호화) |
| /member/login| POST | 회원체크 |

###  지하철역 정보(/station)

| ROUTE	 | METHOD | DESCRIPTION |
| :-------- | :-------- | :-------- |
| /station/{line} | GET | 지하철정보 리스트 |

###  게시판(/board)

| ROUTE	 | METHOD | DESCRIPTION |
| :-------- | :-------- | :-------- |
| /board | GET  | 게시물 리스트 불러오기 |
| /board | POST| 게시물 등록 |
| /board | DELETE | 게시물 삭제 |
| /board/{scode}/{entryNum} | GET  | 게시물 불러오기 |
| /board/modify | POST | 게시물 수정 |
| /board/recommend | PUT | 게시물 수정 |
| /board/search/{scode}/{search}/{page} | GET | 게시물 검색 |
| /board/sort/{scode}/{target}/{page} | GET | 정렬된 게시물 리스트(+page) |
| /board/sort/{scode}/{target}/{page}/{search} | GET | 정렬된 게시물 검색 리스트(+page) |

###  댓글(/comment)

| ROUTE	 | METHOD | DESCRIPTION |
| :-------- | :-------- | :-------- |
| /comment/{scode}/{entryNum} | GET | 댓글 리스트 불러오기 |
| /comment/{scode}/{entryNum}/{commentSeq}/{writer} | GET | 댓글 불러오기 |
| /comment | POST | 댓글 등록 |
| /comment | PUT | 댓글 수정 |
| /comment | DELETE | 댓글 삭제 |

