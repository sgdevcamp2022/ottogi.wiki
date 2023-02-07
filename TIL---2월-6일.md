# 김수찬 🤟

### Facts
- app.use 에서 app.get 및 app.post 로 변환 시작
### Feeling
- 밤샘 2일차... 죽을맛ㅎ
### Finding
- app.use를 사용할 경우 app.get 과 app.post 가 동시적으로 진행되어 안정성이 많이 떨어진다.
- 추가적으로 static을 이용해서 작업을 하기 때문에 정적파일을 활용하여 찍어내는 것이 동적 웹페이지와의 차이이다.
- on off 및 정보 전송만을 하기 때문에 찍어내도 상관없지 않겠냐만은... 일단 분할하는 작업 진행을 하고 있다.  
### Future (Optional)
- 목요일 까지 meida 정보가 전송이 제대로 되지 않는 문제 해결해두기
- api 변경 마무리

<br>
<br>

# 김현우 😀

### Facts
- 일요일에 정했던 양들 진행 중
### Feeling
- 전반적으로 이해도가 부족한가 싶은 때가 있다. 흠…
### Finding
- modal이 많다 보니 어떤식으로 구성해서 버튼에 연결해줘야 할지 고민이다. 기본 모달을 구성해서 요소를 항상 다르게 전달해줘야할지… 일단 계속 작업해보고 어떤 방식이 편할지 결정해야 될거 같다.
### Future (Optional)
- 목표치 남은 내용 마저 진행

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
- aws로 서버를 배포해보았다.
![Untitled](https://user-images.githubusercontent.com/75191916/216901392-9fcd0809-2ceb-448d-8ca7-fde9ddbf88ce.png)
- gateway service까지 등록 완료!
- 문제는 인스턴스는 잘되는데... 서버 배포도 잘되고.. mysql workbench로 connection이 안된다...
### Feeling
- 배포안하고는 프론트와의 테스트가 말이안된다고 생각해서 찾아봄
- 튜토리얼 따라가면서 aws에 어떻게든 배포했는데.. 아직 이해도가 조금 부족하다.
### Finding
- 관련정보들을 저장해두었다.
  - https://devcamp.notion.site/AWS-d5430dd03a124e5aa155a90e839e5996
### Future (Optional)


<br>
<br>

# 허다은 🐣

### Facts

- 라우팅 재설정
    - 이전
        
        ```jsx
        /
        /:userId
        /login
        /register
        /*
        ```
        
    - 이후
        
        ```jsx
        /@me
        /@me/:userId
        /:serverId
        /:serverId/:chatroomId
        /login
        /register
        /*
        ```
        
- useMainStore에서 mainTab, setMainTab 제거하고, useNavigate로 모두 변경하기
- 현재 활동 중 사이드 구현하기(아직은 해당 화면만 띄움)
    - 반응형 구현 (1200px 이상일 경우만 띄움)
    
    ![](notion://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F625c060b-d1e4-4fc9-8f86-5175cfc534de%2FUntitled.png?id=64363a95-8b87-4c5e-85d5-4bf211bcb421&table=block&spaceId=6513c993-9797-4b21-9114-c018eb52cc66&width=1830&userId=26ecac2d-928c-422a-9953-4d7092bfe1b2&cache=v2)
    
- 다이렉트 메시지 생성 모달
    - 검색 후 친구가 있는 경우
        
        ![스크린샷 2023-02-06 오후 5.53.08.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/57cbba42-5bc6-4029-9554-a78c35fd3953/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-02-06_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.53.08.png)
        
    - 검색 후 친구가 없는 경우
        
        ![스크린샷 2023-02-06 오후 5.53.19.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c3427a97-fbe0-4b9f-beee-5208e991d882/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-02-06_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.53.19.png)
        
- 기타(moreIcon) 눌렀을 때 모달 생성
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2d84e29c-e541-4b57-88bc-7f70d010fa6d/Untitled.png)
    
- 메인 페이지 곳곳에 hover시 bubble speech 배치하기
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/52dccda0-d016-4949-88d6-3b21a71071aa/Untitled.png)
    
    - 메시지 보내기, 기타 부분에서는 왜 안뜨는지 모르겠음. 화욜날 코어 스터디 때 물어보기
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/03e03074-11e2-40f2-b1f3-f2ebfdf32abb/Untitled.png)
        

### Feeling

- 또 다시 멘탈이 무너지는 중.. 멘탈 관리 잘하자. 긍정적인 생각 갖고 하나씩 잘 해쳐나가보자. 다 할 수 있다.

### Finding

- URL은 케밥케이스를 사용한다.
    
    **Bad:**
    
    ```
    [GET] /systemOrders
    [GET] /system_orders
    ```
    
    **Good:**
    
    ```
    [GET] /system-orders
    ```
    
    - [참고 자료](https://covenant.tistory.com/241)](https://covenant.tistory.com/241)

### Future

- 목요일까지 메인 페이지, 서버 페이지 작업 끝내기
