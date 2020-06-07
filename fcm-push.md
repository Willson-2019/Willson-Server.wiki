FCM PUSH 종류
--- 

> 질문자 ver 1 : 윌스너를 찾은 경우 
* title = '당신을 도와줄 윌스너를 찾았어요'
* body = '지금 바로 대화를 시작해보세요 :)'
* type = 'fcm_found_willsoner'

> 질문자 ver 2 : 윌스너를 찾지 못한 경우
* title = '당신을 도와줄 윌스너를 찾지 못했어요'
* body = '다시 한번 찾아볼까요?'
* type = 'fcm_not_found_willsoner'

> 답변자 ver 1 : 고민이 도착한 경우
* title = '당신이 도와줄 고민이 도착했어요'
* body = '지금 바로 대화를 시작해보세요 :)'
* type = 'fcm_received_concern'

> 답변자 ver 2 : 질문자와 매칭 확정
* title: '대화가 확정되었습니다'
* body: '지금 바로 대화를 시작해보세요 :)'
* type: 'fcm_realtime_match_confimed'

---
응답예시
```json
{
    "token": "fPcCYiFmRT2ky1VZ_G_0Ye:APA91bHfRBYLIDd8xLQ5AzKwG_33kxGK4LnGni3QF2C2Z6jtkkOdI3hLfMY0UJOI5gUCvwEFvTal9tNhW3XcyynzDQbCIFXKifIXNEBp93fyaQh7cQPFP3i_ijzu592qOvqjBP4Sdj4N",
        "android": {
        "ttl": 3600000,
            "priority": "high",
                "notification": {
            "title": "당신이 도와줄 고민이 도착했어요",
                "body": "지금 바로 대화를 시작해보세요 :)",
                    "icon": "ic_status_bar",
                        "click_action": "com.example.willson_beta.NOTIFICATION_ACTION"
        },
        "data": { "link": "{"action":"post"}", "type": "fcm_received_concern" }
    }
}
```
