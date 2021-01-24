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

> 질문자 ver 3 : 대화 확정 후 입장하지 않은 경우
* title = 'OO 답변자님이 대화 시작을 기다리고 있어요 :)'
* body = '지금 바로 입장해주세요!'
* type = 'fcm_willsoner_waiting'

> 질문자 ver 4 : 대화 확정 후 동의하지 않은 경우
* title = 'OO 답변자님이 대화 시작을 기다리고 있어요 :)'
* body = '지금 바로 입장해주세요!'
* type = 'fcm_intro_willsoner'

> 답변자 ver 1 : 고민이 도착한 경우
* title = '당신이 도와줄 고민이 도착했어요'
* body = '지금 바로 대화를 시작해보세요 :)'
* type = 'fcm_received_concern'

> 답변자 ver 2 : 질문자와 매칭 확정
* title: '대화가 확정되었습니다'
* body: '지금 바로 대화를 시작해보세요 :)'
* type: 'fcm_realtime_match_confirmed'

> 답변자 ver 3 : 대화 확정 후 입장하지 않은 경우
* title = 'OO 질문자님이 대화 시작을 기다리고 있어요 :)'
* body = '지금 바로 입장해주세요!'
* type = 'fcm_asker_waiting'

> 답변자 ver 4 : 대화 확정 후 동의하지 않은 경우
* title = 'OO 질문자님이 대화 시작을 기다리고 있어요 :)'
* body = '지금 바로 입장해주세요!'
* type = 'fcm_intro_asker'

> 대화 종료
* title = '대화가 자동 종료되었습니다'
* body = '안내를 확인해주세요.'
* type = 'fcm_chat_end'

> 새로운 메시지 전송
* title = 닉네임
* body = 메시지 내용
* type = 'fcm_new_message'

---
응답예시
```json
{
  "token": "fiG51XAeSzKXMr3z4dAXp9:APA91bHxEV187Ih9ygb3YNwUnzVNjnHubTg3RtyCxhWv_kGOksZzfoOB5ShLQ84kIjhces-Bfld_uP8aFzjIELOK55816BkaWJoh3QzMtADm4EaRXaC8_QlevYVyXSDlN-UjLgO5atbd",
  "android": {
    "ttl": 3600000,
    "priority": "high",
    "notification": {
    },
    "data": {
      "title": "대화가 확정되었습니다",
      "body": "지금 바로 대화를 시작해보세요 :)",
      "link": "{"action":"post"}",
      "type": "fcm_realtime_match_confirmed",
      "content": "{"nickname":"test2","age":"20대 중반","gender":"여","category":"취업","direction":"비슷한 경험을 듣고 싶어요","pic":"https://willson-v1.s3.ap-northeast-2.amazonaws.com/willsoner_image/willson_01.jpg"}"
    }
  }
}
```

---
content에 데이터 없을 경우 undefined
