
> 회원가입 플랫폼 os
* type.PLATFORM = ["ios", "android"];

> 회원가입 소셜미디어
* type.SOCIAL = ["email", "kakao", "facebook"];

> 성별
* type.GENDER = ["M", "F"];

> 성별2
* type.GENDER2 = ["M", "F", "ALL"];

> 고민 타입
* type.CONCERN = ["realtime", "reserve"];

> 고민 상태
* type.CSTATUS = ["init", "matched", "unmatched", "complete", "empty", "unpaid", "cancelled"];

> 매칭 상태
* type.MATCH = ["init", "waiting", "chat", "complete", "reserve", "selected", "skipped", "timeout", "unmatched", "cancelled", "unreplied"];

> 유저 상태
* type.STATUS = ["active", "inactive", "chatting"];

> 상담권 종류
* type.TICKET = ["30", "60", "120"];

> 쿠폰 종류
* type.COUPON = ["percent", "won"];

> 사용자 연령
* type.AGE = ["20대 초반", "20대 중반", "20대 후반", "30대 초반", "30대 중반", "30대 후반", "40대 초중반", "XX"];

> 구매 내역
// 상담권 구매(-), 상담권 사용(0), 포인트 환급(+), 포인트 적립(+)
* type.TXN_ACTION = ["구매", "사용", "환급", "적립"];


> 이용내역 종류
* type.TXN_TYPE = ["ticket", "point"];
