# 김수찬 🤟

### Facts
- 에러 수정중 카메라는 꺼지는데, id가 전송이 안되는 문제가 생김
- 카메라를 껏다켰다를 반복하다 끈 상태에서 제공자가 종료버튼을 누르면 consumer 단에서 종료가 정상적으로 되지 않음
### Feeling
- 에러가 계속 난다... 눈물이 흐름
### Finding
- webrtc에서 media를 종료 하는 방식이 remove 와 stop이 있다. 이 두가지 방식에 대한 차이를 조금 알아둬야 할 필요가 있을 것 같다
removeTrack - 특정 source의 정보 제공을 중지를 하면서 producer device의 정보 전송이 멈추게됨 -- TIL에 올렸던 producer 정보가 전송이 안되어 consume이 stop이 정상적으로 안되는 문제가 발생함

stop - mediasource 제공 자체를 중지-> 이렇게 되면 ready state 가 ended로 변경하면서 local에서 상태가 변경이 안됨.
  - 저번주에 종료를 했다가 다시 켜지지 않던 에러가 발생하는 계기
### Future (Optional)


<br>
<br>

# 김현우 😀

### Facts
- 개인 설정 페이지 내용(내계정+프로필) 구성 완료, 세부 모달은 구성 진행 중임. 
- 서버 리스트 dnd 라이브러리 적용 진행 중 
- 개인 설정 페이지 사이드바 구성 완료 
![Uploading 
<img width="1904" alt="스크린샷 2023-02-04 오전 6 10 25" src="https://user-images.githubusercontent.com/39644976/216712263-c4026122-8a46-4ffd-8042-8d4842f3976c.png">
<img width="1904" alt="스크린샷 2023-02-04 오전 6 10 20" src="https://user-images.githubusercontent.com/39644976/216712271-fd3681c1-6c01-48c7-95e6-8dc9236bcece.png">
<img width="1904" alt="스크린샷 2023-02-04 오전 6 10 14" src="https://user-images.githubusercontent.com/39644976/216712283-e6c7c2b3-5099-414c-bb70-2861d9b8818b.png">
스크린샷 2023-02-04 오전 6.10.31.png…]()


### Feeling
- 일정 중에 틈틈히 해서 많이 진행 못할거라고 생각했는데 생각보다 많이 할 수 있었던 것 같음. 
- 구성 하면 할 수록 하나씩 고쳐줘야 할 것들이 생기는 것 같음(리펙토링 해야 되나...?) 
- 아토믹 디자인 패턴 적용을 하는 걸 고려하면 버튼 같은 요소는 모든걸 테마로 넘겨서 버튼 하나로 다 돌려쓸 수 있어야 되는게 맞는건가? 
### Finding
- 설정 페이지 만들면서 생각난거 → 버튼을 재사용 하는 일이 많아서 쓰는데 버튼 자체에 폰트, 색깔, 구성을 다 할 수 있도록 바꿔둬야 되나 고민;;  → 일단은 설정용 버튼을 하나 만들어서 던져둠.
- vocie-nobody background color 적용 안되서 01 빼둠
- modal 창 추가 구성 각각 다 해줘야 할듯
- 일단은 만든다고 이름 막 붙였는데 하나하나 세세하게 이름 바꾸고 정리해둬야 할 필요 있음
- Button Wrapper 따로 설정 해줘야 될거 같음 → size 조절 가능 하게 해서 만들면 되지 않을까?
### Future (Optional)
- 설정페이지 그리드 적용해서 template 만들어서넣기
- 서버 생성 페이지 모달로 바꾸는 작업 마저 하기 

<br>
<br>

# 박규현 🤑

### Facts
- somthing..
### Feeling
- somthing..
### Finding
- somthing..
### Future (Optional)

<br>
<br>

# 백종인 🐭

### Facts
- somthing..
### Feeling
- somthing..
### Finding
- somthing..
### Future (Optional)


<br>
<br>

# 허다은 🐣

### Facts
- somthing..
### Feeling
- somthing..
### Finding
- somthing..
### Future (Optional)

