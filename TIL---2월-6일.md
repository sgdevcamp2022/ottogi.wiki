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
- promise 에러 해결, 데이터 json형태로 전송
### Feeling
- 프론트에 대해서도 생각을 하고 response를 만들어야 할 듯
### Finding
- 
### Future (Optional)
- 상태관리 서버에 대한 내용도 슬슬 시작 해야함..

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
    
![1](https://user-images.githubusercontent.com/60952506/217125110-14ace402-bd02-4f01-9744-9a852c57f603.png)

  
- 다이렉트 메시지 생성 모달
    - 검색 후 친구가 있는 경우
        
      
<img width="748" alt="2" src="https://user-images.githubusercontent.com/60952506/217125126-223027a8-6c70-4d30-a570-ba8b30835d00.png">

        
    - 검색 후 친구가 없는 경우
    
<img width="747" alt="3" src="https://user-images.githubusercontent.com/60952506/217125147-a864f5bf-3f12-4b97-9645-fe822d646dcb.png">

        
- 기타(moreIcon) 눌렀을 때 모달 생성
    
![4](https://user-images.githubusercontent.com/60952506/217125172-660c5216-f259-40d3-802a-d73afd0a14fd.png)

    
- 메인 페이지 곳곳에 hover시 bubble speech 배치하기
    
![5](https://user-images.githubusercontent.com/60952506/217125182-046ab37d-d228-4a9a-98df-c867c7c1c20c.png)

    
- 메시지 보내기, 기타 부분에서는 왜 안뜨는지 모르겠음. 화욜날 코어 스터디 때 물어보기
        
![6](https://user-images.githubusercontent.com/60952506/217125197-9b05dcaf-4554-4749-9eb9-d14a8d31aed9.png)

    
        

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
