# Work log

<details>
<summary>조상래</summary>
<div markdown="1">

- Position: <img src="https://img.shields.io/badge/-Full--Stack-9cf"/>
- Skills: 
   1. Front-End: <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white"/><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/><img src="https://img.shields.io/badge/CSS-239120?&style=for-the-badge&logo=css3&logoColor=white"/><img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white"/>   
   2. Back-End: <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white"/><img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white"/><img src="https://img.shields.io/badge/Express.js-404D59?style=for-the-badge"/><img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white"/><img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white"/>
- Contributions
   - Front-End
   1. 관리자 페이지 구현
      * useRef를 이용해 특정 DOM을 관리
      * 관리자 편의성을 위한 토픽 수정/ 뱃지 삭제를 버튼 형식으로 구현
      * 반응형 디자인 구현
   2. 각종 에러 핸들링
      * 비동기 방식에 따른 버그 해결
      * 브라우저에서 토큰이 저장 안되는 현상 해결
   3. 뱃지 도트 찍기
      * 도트를 이용해 움직이는 뱃지 생성
   - Back-End
   1. Typescript와 Sequelize를 이용한 db 구축 및 CRUD 구현
      * Typsecript의 interface를 이용한 sequelize Model의 형식 정의
      * sync 메소드를 통한 Migration
      * Model을 이용한 CRUD
   2. Nodemailer, ejs를 이용한 이메일 인증 구현
      * ejs를 이용한 인증 이메일 폼 작성
      * 인증 코드를 생성하여 URL 파라미터로 설정하여 회원가입/ 로그인 이메일을 전송
      * 클라이언트 측에서 전달하는 인증 코드를 확인 한 후 회원가입/ 로그인 완료 
   3. JWT를 이용한 토큰 인증 방식 구현
      * 이메일 인증이 완료되는 즉시 토큰을 생성하여 발급
   4. Crypto를 이용한 정보 해싱
      * 소셜 로그인으로 오는 정보들을 해싱하여 데이터베이스에 저장
      * 각 유저마다 다른 랜덤 salt를 같이 저장하여 요청시 decode 하여 비교
   5. 구글 OAuth를 이용한 소셜 로그인 구현
      * 클라이언트로 부터 전달된 구글 액세스 토큰을 Axios를 이용해 정보 요청
      * 응답 받은 정보를 이용해 유저 인증 후 JWT 토큰 발급
   6. DBeaver를 이용한 seed 관리
      * 데이터 내보내기 기능을 이용한 데이터 이주
   7. AWS EC2/ ELB/ Route 53 을 이용한 https 서버 배포

</div>
</details>
<br>

<details>
<summary>오민교</summary>
<div markdown="1">

- Position: <img src="https://img.shields.io/badge/-Front--End-red"/>
- Skills: <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white"/><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/><img src="https://img.shields.io/badge/CSS-239120?&style=for-the-badge&logo=css3&logoColor=white"/><img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white"/>
- Contributions
   1. Typescript 환경에서 React 를 이용한 프론트엔드 마이페이지 구현
      * React Hooks
      * Functional Component
      * react-redux

   2. Typescript 환경에서 Redux 를 통한 앱 상태 관리 구축
      * redux-thunk 사용하여 액션함수와 액션타입, reducer 작성 
      * axios 사용하여 api 요청 함수들 작성
      * api test page 작성 (서버와 통신연결 확인 및 테스트)
      * redux-persist 라이브러리를 통한 앱 내 상태 유지 

   3. Mypage 반응형 디자인 구현

   4. 프론트엔드 와이어프레임 작성 

</div>
</details>
<br>

<details>
<summary>문정환</summary>
<div markdown="1">

- Position: <img src="https://img.shields.io/badge/-Front--End-red"/>
- Skills: <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white"/><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/><img src="https://img.shields.io/badge/CSS-239120?&style=for-the-badge&logo=css3&logoColor=white"/><img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white"/><img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white"/>

- Contributions
   1. Miro를 사용해 서비스 및 디자인 기획, 와이어프레임 제작

   2. ESlint, Prettier
      * 프론트엔드 공통 개발환경 구성

   3. Typescript, React, Hooks, Redux, redux-thunk, SCSS  
      * Functional Component 이용
      * react-sliding-side-panel을 사용한 Sidebar 구현
      * Login 기능 구현

      * Homepage 제작
        - Homebutton 구현
        - Login 상태에 맞는 Content 제공
        - Footer 구현      
        - 인기 작가 랭킹 구현
        
   5. Google OAuth를 사용한 간편로그인 기능 추가

   6. AWS를 사용한 지속적인 배포 테스트 및 관리
      * S3, CloudFront, ACM. Route53, IAM 이용

</div>
</details>
<br>

<details>
<summary>김서경</summary>
<div markdown="1">

- Position: <img src="https://img.shields.io/badge/-Front--End-red"/>
- Skills: <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white"/><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/><img src="https://img.shields.io/badge/CSS-239120?&style=for-the-badge&logo=css3&logoColor=white"/><img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white"/>
- Contributions
   1. Typescript 기반 프론트엔드 메인페이지 구현

   2. 피드 형태의 게시판 구현
      * Infinite Scroll을 이용한 페이징 구현

   3. 모달을 활용한 게시글 상세보기 구현

   4. 게시글 CRUD 기능 구현
      * 오늘의 주제어 글자 수에 맞는 동적인 input 생성과 값 관리

   5. 댓글 CRUD 기능 구현

   6. 반응형 디자인 구현
      * 메인페이지
      * 게시글 상세페이지(모달)

   7. 프론트엔드 워크플로우 작성 

</div>
</details>