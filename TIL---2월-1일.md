# 김수찬 🤟

### Facts
- 현제 기능은 audio제공, video제공 refresh제공,및 이러한 기능들을 다른 consumer에게 전송을 해 줄 수 있다.
- 피드백 받기 1주 전
- **프로젝트 마무리 3주전**

### Feeling
- 잘 진행 했다면,<br> 지금 완성도는 대충![](https://us-central1-progress-markdown.cloudfunctions.net/progress/73)정도..? <br>프론트 팀과 다시 한번 논의 해 볼 필요는 있어 보인다
### Finding
- transport 및 producer, consumer는 연속적으로 생성할 수 없다. 이에 따른 Case 분류를 하거나, 정확한 순서로 일이 진행될 수 있도록 제어를 해줘야함
- 그렇게 되면 화면 공유를 할 때 생성하는 창의 문제는 add track이 아닌 tag생성으로 해결을 할 수 있을 것으로 보인다
### Future (Optional)
- 화면공유 추가
- 카메라 off버튼 추가
- 상태창 관련 옵션 추가(mute, 연결상태)
- 프론트 팀과 서버에 관련하여 논의

<br>
<br>

# 김현우 😀

### Facts
- 13:30~18:00 다은님이랑 스터디(?) 진행
  - 테마 재정립(생각보다 세세하게 정해줘야 하는게 더 많았던 것 같음)
  - 해둔 내용들 frontend branch에 추가 완료(merge 하다가 날려먹을뻔함...)
- 새로 정립된 테마 기준으로 color, background-color, fontSize 새로 적용
- ServerLogo 새로 구성(알림 이미 추가해서 새로 구현해줬다.) 
### Feeling
- github merge 할 때 마다 너무 쫄게 되는 거 같다. 자꾸 기도를 하게 되네...
### Finding
- 학교 동아리에서 진행하는 새 프로젝트 회의에서 들었던 styled-component 안의 css 정렬 해주는 익스텐션을 찾아서 써보려고 했다.
생각했던 거랑은 달리 css 파일에만 적용이 되는 거 같아서 아쉬웠다. 다은님이랑 꽤 시간을 들여서 설정파일도 추가해보고 했지만... 적용이 안되는 문제;;
- 위의 항목을 하면서 다시 한번 더 보게 된건 css를 작성 해줄 때 mozilla에 나와 있는 css 서순대로 적어주는 것이 좋다는 점이다. 그리고 그러한 
서순은 회사별로 다르다고 하니 그런 점도 좀 신경 써줘야 될거 같다. 
https://developer.mozilla.org/ko/docs/Web/CSS
### Future (Optional)
- 맡은 파트 재정리한 테마파일 기준으로 계속 진행하기!
- 생각한거 보다 남은 분량이 많은 거 같다. 꼼꼼하게 꾸준히 작업 계속 진횅하기 


<br>
<br>

# 박규현 🤑

### Facts
- 커뮤니티 db 접근하여 값을 출력하는 부분 질문해서 답변 받음, promise에 관한 공부
### Feeling
- 동기 비동기는 어렵다..
### Finding
- 
### Future (Optional)
- 내일은 기본적인 것은 완성 시키는 것이 목표
<br>
<br>

# 백종인 🐭

### Facts
- 드디어 Github에 작업했던 친구들 branch 만들어서 push 함 
- JPA 연관관계 마저 공부
- JPQL 공부
- 친구 목록 조회 기능 추가
![image](https://user-images.githubusercontent.com/75191916/216141409-a8ffc745-8986-4401-b5e3-1870f32f67e9.png)

### Feeling
- 요새 하나씩 알아가는 재미가 있다. 
  - 단 알아가고, 이제 프로젝트에 적용하는데까지 시간이 꽤나 걸린다, 절대적인 시간을 더 투자할 필요가 있다고 느껴진다.
- 채팅서버를 좀 손댈렸는데, 친구 관련 시스템과 프로필 변경 쪽을 빨리 구현하고 넘어가야할 거 같다.
### Finding
- 특정 branch만 clone 하는 방법
  - `git clone -b <branch명> <remote_repo 주소>`
- 연관관계는 가능하면 단방향으로만 설정, 그리고 개발중에 필요하면 양방향으로 설정하자.
- JPQL 공부 : https://devcamp.notion.site/JPQL-bde65ca54e094e7c9b1e100f9c2b7c6e
  - EntityManger의 createrQuery 메소드로 JPQL 쿼리문을 날릴수 있다.
  - @Query 어노테이션을 사용해서 interface repository에서도 원하는 쿼리문을 사용할 수 있다.
### Future (Optional)
- 친구 승인 및 거절, 프로필 변경 기능 구현

<br>
<br>

# 허다은 🐣

### Facts

- 13:30 ~ 18:00 현우님과 카페에서 회의
    - [노션](https://www.notion.so/016af5c09a344daeab66f1c161231899)에 정리해둔 색깔들을 현우님에게 공유하고, 색깔 이름을 함께 지정하였다. 그리고 theme 세팅도 다시 하였다. 이전 색깔 이름으로 작성한 코드들을 편집해야 한다.
    - UI 구현한 부분들을 중간 점검하였다.
- 메인 페이지 구현
    - 대화 찾기 또는 시작하기 버튼 구현
    - 다이렉트 메시지 버튼 구현

### Feeling

- 할 건 많고 시간은 없다. 다 할 수 있으니까 나 자신을 믿고 하나씩 차근차근 잘 해보자.
- 다음주에 리뷰 날짜가 잡혔다. 이번주에 반드시 프로젝트 UI 구현을 마쳐야 한다.. 밤을 새더라도..

### Finding

- 현우님과 css sorting 툴을 찾던 와중에 **PostCSS**를 사용하려고 vs code에서 extension을 설치하고 설명에 나와있는 설정도 다 해주었는데, 단축키를 눌렀을 때 sorting이 안됐다. 원인을 찾으려고 삽질을 정말 많이 했는데 결국 원인은 PostCSS는 css 파일에만 적용이 되는 것이었고, styled-components를 사용하는 우리의 프로젝트에는 적용할 수 없다.

### Future

- 상단 친구 목록 탭 구현하기
- 친구 선택하기 모달 생성하기

