## Member Package

## Board Package

## Reservation Package
| Tables   |      매개변      |  role |
|----------|:-------------:|------:|
| save |  void | 선택된 예약 저장 로직|
| col 2 is |    centered   |   $12 |
| col 3 is | right-aligned |    $1 |

|num   | Name  | return   | parameter  | role  |
|---|---|---|---|---|
| 1  | save  | void  | TableInfoDTO   | 예약저장 로직  |
| 2  | findCompleteReserve  | List<TableInfoDTO>  |  String date, String rooMnum | parameter에 해당되는 예약 data 조회 로직|
| 3  | viewAllReservation | List<TableInfoDTO   | String userId  | 해당 유저의 예약 정보 조회 로직  |