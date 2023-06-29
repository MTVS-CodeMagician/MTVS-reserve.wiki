## Member Package
|num   | Name  | return   | parameter  | role  |
|---|---|---|---|---|
| 1  | save  | MemberDTO  | MemberDTO  | 회원정보저장 method|
| 2  | duplicationCheckById  | MemberDTO    |  String loginId | parameter에 회원 data 조회 method|
| 3  | findAll |  List < MemberDTO >     | X  | 모든 유저의 정보 조회 method|
| 4  | findByLoginId| MemberDTO | String LoginId | parameter에 입력한 아이디에 해당하는 회원조회 method|
| 5 | login| MemberDTO| String loginId, String password | parameter에 입력한 id, password에 맞는 회원 로그인 method|

## Board Package
|num   | Name  | return   | parameter  | role  |
|---|---|---|---|---|
| 1  |  savePost  |   boardRepository   |  BoardDTO  |  게시판 글 저장 method  |
| 2  |   getBoardList  | List < BoardDTO >  |  x  |  게시판 글 목록 출력 method|
| 3  |  getPost  |  BoardDTO  |   Long id   |  게시판 글 조회 method  |
| 4  |  edit  |  boardEdit  |  Long id, Model  |  게시판 글 수정 method  |
| 5  | deletePost | boardRepository | Long id | 게시판 글 삭제 method|


## Reservation Package

|num   | Name  | return   | parameter  | role  |
|---|---|---|---|---|
| 1  | save  | void  | TableInfoDTO   | 예약저장 method|
| 2  | findCompleteReserve  | List < TableInfoDTO >    |  String date, String roomNum | parameter에 해당되는 예약 data 조회 method|
| 3  | viewAllReservation |  List < TableInfoDTO >     | String userId  | 해당 유저의 예약 정보 조회 method|
| 4  | timeList| List<TimeListDTO> | X | 선택된 timeNum에 대한 시간 문자열 출력을 위한 method|
| 5 | deleteById| void | Long id | 선택된 id로 예약 정보 삭제 method|
| 6 | deleteBeforeDate | void | X | 오늘 날짜 기준 이전 data 삭제 method | 