checkhall notification 연동 가이드. 

firebase console 설정

https://console.firebase.google.com/

프로젝트 추가. 프로젝트 이름 : checkhall 국가 : 대한민국

Android 앱에 firebase 추가. 
패키지이름 : com.checkhall 
앱 닉네임 : checkhall

구성요소 파일 다운로드 및 android 프로젝트에 추가.

*Push 발송

메뉴얼 :https://firebase.google.com/docs/cloud-messaging/send-message?hl=ko#http_post_request

url : https://fcm.googleapis.com/fcm/send
header :
  Content-Type = application/json
  Authorization = key=AAAA73wQTRM:APA91bH0yllWvhnb0yJi0_qrKyPIIsix8xkMZqphY-4HHxHIBbpMeobWaGgMKyzKa_ruumYx8zzzHUsCBx-tnjnlysLn3XUkTQILa7AyFYLx_PmAXtZjDtxRh85ZJpYOtBNiGXZiKvTJ


body raw : 

* foreground 참조
{ "to": "cCEVH--LDiE:APA91bFWeC5a-LuPhpAtneVXWZJKT0vqUdq1uPrhkPFF_8g-3dfCzpNBYYCoQkZUUWnCzFWZ_jN7_V1M1WixmiJzPHCISREPsHR_Iv85Gs2GY05AYtb9iEDXkC0Rksl03hQY7c0rsIrj",
"data":{ "title": "title test44", "body": "content test44" }}


* background 참조
  background에서 notification 터치시 앱실행하려면 "click_action": "fcm.ACTION.HELLO" 이걸 지정해야한다.
{ "to": "cCEVH--LDiE:APA91bFWeC5a-LuPhpAtneVXWZJKT0vqUdq1uPrhkPFF_8g-3dfCzpNBYYCoQkZUUWnCzFWZ_jN7_V1M1WixmiJzPHCISREPsHR_Iv85Gs2GY05AYtb9iEDXkC0Rksl03hQY7c0rsIrj",
"notification":{ "title": "title test33", "body": "content test33" , "click_action": "fcm.ACTION.HELLO" } }

* 앱의 상태를 알수 없기때문에 두개 데이터를 모두 던진다. 
{ "to": "czuK3W9A9Qs:APA91bEfOcBS6vX85C0XSUTZe02ZnDlv07CX3wRCwwFe0xfSZDN6I96Wvb_HBHH2uWd506rWjB3Lo50ekn3iPjUDvbSPsWSWejX1qLMIB7ymIha8lvc3-w-NsaDBzgXNvs3ja7liY1lX", "data":{ "title": "title test44", "body": "content test44" , "click_action": "ttp://www.checkhall.com/plan/wanted/wanted.jsp?wanted_idx=12" }, "notification":{ "title": "title test33", "body": "content test33" , "click_action": "fcm.ACTION.HELLO" } }

* action_link를 와 함께 push 를 보낼경우 아래와 같이 action_url을  보낸다. 
{ "to": "czuK3W9A9Qs:APA91bEfOcBS6vX85C0XSUTZe02ZnDlv07CX3wRCwwFe0xfSZDN6I96Wvb_HBHH2uWd506rWjB3Lo50ekn3iPjUDvbSPsWSWejX1qLMIB7ymIha8lvc3-w-NsaDBzgXNvs3ja7liY1lX", "data":{ "title": "title test55", "body": "content test55" , "click_action": "fcm.ACTION.HELLO", "action_url": "http://www.checkhall.com/plan/wanted/wanted.jsp?wanted_idx=12" }, "notification":{ "title": "title test55", "body": "content test55" , "click_action": "fcm.ACTION.HELLO", "action_url": "http://www.checkhall.com/plan/wanted/wanted.jsp?wanted_idx=12" } }