이제 부터 당신은 한동대 학관 주인!


당신은 이제 부터 학관의 주인이 되어 메뉴를 생성하고 수정하고 삭제할 수 있는 프로그램을 다룰수 있게 됩니다.

### 목차

* 서비스
이 서비스는 학관 메뉴를 추가하고 생성하며 삭제하고 검색하고 그 데이터를 저장할 수 있는 여러가지 기능을 가진 메뉴관리 시스템입니다.
* 기술 상세
이 프로그램은 C를 이용하여 만들어졌습니다. 사용된 주요 문법은 구조체 , 파일io , 함수 등이 있습니다. 
* UI / UX
UI는 사람들이 직관적으로 알아볼 수 있도록 제작하였습니다. 터미널로 실행되기 때문에 많은 디자인적인 요소를 구현하기에는 어렵기 때문에, 알아보기 쉬운 목적만으로 UI를 만들었습니다.
UX는 정수 숫자를 입력하게 함으로 소통할 수 있도록 하였습니다.


### 협업
 신건훈 : 데이터 저장 , 불러오기 , 포장유무함수 등 구현
 신경식 : main , crud 함수 제작


실행
최초의 선택지 표기

![oss_목록보여주는함수](https://user-images.githubusercontent.com/74284597/167420090-40e9c316-f6ee-412d-8a86-375d485f04cc.PNG)

메뉴 추가

![oss__추가함수](https://user-images.githubusercontent.com/74284597/167420087-d77867e6-2a34-41ce-bbc9-3940761d4e36.PNG)


현재까지 입력된 모든 메뉴를 확인하는 함수

![oss_read함수](https://user-images.githubusercontent.com/74284597/167420082-4f529cf4-38f9-4742-8607-4004409a1076.PNG)


단어로 메뉴 검색가능 한 함수

![oss_검색함수](https://user-images.githubusercontent.com/74284597/167420098-ba773673-88b7-4d96-a07f-43d506bc501e.PNG)


메뉴 삭제 함수. 원하는 번호를 입력해 메뉴를 삭제 할 수 있다

![oss_삭제함수](https://user-images.githubusercontent.com/74284597/167420069-1bc2a9bf-8704-4cd3-bcf9-a2ceaee1284e.PNG)
![oss_삭제함수결과](https://user-images.githubusercontent.com/74284597/167420101-9c44a36a-dbb3-4edb-9042-fe145f6f0f6e.PNG)


메뉴의 번호로 수정할 메뉴를 선택, 이름 가격 결제 포장을 새로이 입렵할 수 있다

![oss_수정함수](https://user-images.githubusercontent.com/74284597/167420080-fb6b06ab-fd5b-47e5-b059-f9a3b082a853.PNG)
![oss_수정함수결과](https://user-images.githubusercontent.com/74284597/167420077-55dbf2da-7529-4ce2-b622-a8fac3dc1bc8.PNG)


외부 파일에 메뉴를 저장하는 함수

![oss_파일저장함수](https://user-images.githubusercontent.com/74284597/167420094-d2ceca53-3beb-4d33-abc7-40cf4135d9aa.PNG)


저장된 파일을 불러와 함수에 더하는 불러오기 기능


<img width="279" alt="oss_로드함수" src="https://user-images.githubusercontent.com/74284597/167421756-cca212d5-76f1-4086-93f1-17c124af9a26.png">

