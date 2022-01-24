
팀원을 소개합니다.
=============

   |        이름          |      포지션        |    GITHUB   |
   |:---: | :---: |  :---: |
   | 양재영(팀장)   |   Back-End   |[<img width="163" alt="양재영" src="https://user-images.githubusercontent.com/60086935/147715821-375ee691-cefe-469d-b07c-41aff7f615a3.png">](https://github.com/jyang510)|
   | 김동운(팀원) | Back-End     | [<img width="163" alt="김동운" src="https://user-images.githubusercontent.com/60086935/147715822-b56232c3-b4e6-4827-8bba-85c701895222.png">](https://github.com/PippasSong)|
   | 이승연(팀원)| Front-End   |[<img width="163" alt="이승연" src="https://user-images.githubusercontent.com/60086935/147715820-27c33a93-552a-49ba-a366-100001a9394d.png">](https://github.com/ciocio97)|
   | 노학민(팀원)|   Front-End     | [<img width="163" alt="노학민" src="https://user-images.githubusercontent.com/60086935/147715816-aa4f63bd-9704-4d0d-88d9-376820c55574.png">](https://github.com/haagmin5382)|


## 팀장 양재영
- position: Back-End
- github ID: [jyang510](https://github.com/jyang510)
- stack: 
<img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=NestJS&logoColor=white">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white">
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white">
<img src="https://img.shields.io/badge/TypeORM-F24E1E?style=for-the-badge&logo=&logoColor=white">
<img src="https://img.shields.io/badge/JSON%20Web%20Tokens-000000?style=for-the-badge&logo=JSON%20Web%20Tokens&logoColor=white">
<img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=Swagger&logoColor=white">
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=white">
<details>
<summary>contributions</summary>
<div markdown="1">

**1. 사용자 CRUD API 구현**

- 로컬 로그인, 구글, 네이버, 카카오 oauth 소셜 로그인, 로그아웃 API 구현
- 회원 정보 수정, 회원 정보 확인, 회원 정보 삭제 API 구현
    - JWT, bcript를 통한 사용자 정보 보안 강화 구현
    - multer를 이용한 사용자 프로필 사진 업로드 구현

**2.  AWS HTTPS 서버 배포**

- ec2, s3를 통해 이용하여 서버, 클라이언트 배포
- 도메인을 구입하여 Route53로 도메인 네임 서버 등록
- Cloudfront 배포를 통해 원본 s3의 처리 속도를 향상
- ELB를 통해 ACM의 SSL 인증서를 탑재해 보안 강화 및 Cloudefront를 연결

**3. 서울특별시 각 지역구 별 루트 분포 시각화 구현** 

- 행정구역 SHP파일, QGIS로 서울특별시 지역구 좌표를 얻어 서울특별시 지도 그림 구현
- 지역구 별 루트 개수에 따른 분포도 색 기능 구현
- 다른 페이지에서 루트, 핀의 수정이 이뤄질 경우, 핀의 지역 정보를 토대로 DB의 지역 루트 개수 재조정하는 기능 구현

**4. 내 루트 모아보기 페이지 구현**

- 사용자가 만든 루트를 지도상에 색상 별로 나눠 보여주는 기능 구현
- 사용자가 만든 루트가 없을 경우 루트 생성 페이지로 redirect시키는 기능 구현
- 핀 클릭시 화면 하단에 사용자가 저장한 사진을 나열되고 사진 클릭시 확대되는 기능 구현

**5. 프로젝트 기여**

- RESTful API 디자인, swagger를 활용한 문서화
- 주 2회 KPT 회고 문서 작성
- 깃 위키 문서 작성
</div>
</details>



## 팀원 김동운
- position: Back-End -> Front-End
- github ID: [PippasSong](https://github.com/PippasSong)
- stack: 
<img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=NestJS&logoColor=white">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white">
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white">
<img src="https://img.shields.io/badge/TypeORM-F24E1E?style=for-the-badge&logo=&logoColor=white">
<img src="https://img.shields.io/badge/JSON%20Web%20Tokens-000000?style=for-the-badge&logo=JSON%20Web%20Tokens&logoColor=white">
<img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=Swagger&logoColor=white">
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=white">
<details>
<summary>contributions</summary>
<div markdown="1">

#### 1. 루트 CRUD API 구현
- class-validator, class-transformer를 이용한 유효성 검사
- multer를 이용한 사진 업로드
- 트랜잭션 사용
- 페이지네이션 구현
- 키워드, 위도, 경도를 이용한 검색 기능 구현
- JWT을 이용한 자원 인가
#### 2. 루트 검색 페이지 구현
- 키워드별 검색, 필터 기능 구현
- 검색 결과 랜더링
- 페이지네이션 구현
#### 3. 프로젝트 기여
- RESTful API 디자인, swagger를 활용한 문서화
- DB스키마 디자인
- ESlint 설정

</div>
</details>




## 팀원 이승연
- position: Front-End
- github ID: [ciocio97](https://github.com/ciocio97)
- stack: 
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=white">
<img src="https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=Redux&logoColor=white">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=JavaScript&logoColor=white">
<img src="https://img.shields.io/badge/Axios-blueviolet?style=for-the-badge&logo=axios&logoColor=white">
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=HTML5&logoColor=white">
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=CSS3&logoColor=white">
<details>
<summary>contributions</summary>
<div markdown="1">

  - 
  - 
  - 
  - 

</div>
</details>

## 팀원 노학민
- position: Front-End
- github ID: [haagmin5382](https://github.com/haagmin5382)
- stack: 
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=white">
<img src="https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=Redux&logoColor=white">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=JavaScript&logoColor=white">
<img src="https://img.shields.io/badge/Axios-blueviolet?style=for-the-badge&logo=axios&logoColor=white">
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=HTML5&logoColor=white">
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=CSS3&logoColor=white">
<details>
<summary>contributions</summary>
<div markdown="1">

  - 
  - 
  - 
  - 

</div>
</details>

