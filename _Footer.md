# Node-RED 실습


## node-Red 설치
`bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered) `

* 설치 완료 후 Node-RED 실행:   

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/26e5eaf6-3318-4773-badd-0621d03b2d8e" />

* 아래 적혀 있는 서버에 들어가면 

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/d93fe04a-01ac-47cb-98e4-2d8d0d71c157" />

* 본인은 아이디와 비밀번호 설정을 해두어서 이 화면이 뜬다 

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/6073df94-c786-4a97-aaa0-4f3cbe789f51" />

## Hello world를 출력해보자

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/ef373f8c-d5a1-42a2-8c02-729942f950bb" />


inject와 debug를 호출하고 설정해준다. 

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/c6b54400-b9c6-4a4f-91f7-8a86a10dbf10" />

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/b9513af6-1394-4847-81a2-f4bb04f96b25" />

## GPIO LED 실습

* 설정 -> 팔레트 -> iiot2k/node-red-gpiox 검색 후 다운로드 



<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/80f14c5c-a284-40af-ab16-86e6d061855e" />






* flow를 설정해준다.



<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/c30ef1d7-d495-4b97-82bb-c0f0dfc736b1" />


<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/c5c6342b-0454-46d7-a7c2-fe2d28b8d5c2" />






<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/86b5cde3-cbe0-4689-b675-e949d4144cf8" />






<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/5ac4203d-53c8-4f2c-b556-0a5337597bcf" />

`사진상으로는 11번으로 나와있지만 32번에 연결해야 한다! GPIO32`


## 결과 

https://github.com/user-attachments/assets/e14db34c-8948-413f-b039-50787ca5db55





