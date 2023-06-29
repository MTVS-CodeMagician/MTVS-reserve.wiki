## Member Package

## Board Package

## Reservation Package

|num   | Name  | return   | parameter  | role  |
|---|---|---|---|---|
| 1  | save  | void  | TableInfoDTO   | 예약저장 로직  |
| 2  | findCompleteReserve  | List<TableInfoDTO>  |  String date, String roomNum | parameter에 해당되는 예약 data 조회 로직 |
| 3  | viewAllReservation | List<TableInfoDTO   | String userId  | 해당 유저의 예약 정보 조회 로직 |
| 4  | timeList| List<TimeListDTO> | X | 선택된 timeNum에 대한 시간 문자열 출력을 위한 method|