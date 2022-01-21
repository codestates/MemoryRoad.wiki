API
===

<br/>

API는 클라이언트와 서버가 통신할 때 필요한 요청과 응답의 형식을 정리한 문서입니다.
> Swagger를 사용해 요청과 응답을 가시적으로 나타냄으로서 프론트엔드 개발자분들과 원활히 소통할 수 있었습니다.


<br/>

Link
----

<br/>

[Memory-Road-API](https://server.memory-road.net/api-docs)

<br/>

Details
-------

<br/>
<h3>users</h3>

![](https://images.velog.io/images/haribo/post/d5b467d5-0b4f-4e2b-85c8-1fc1a59c2aee/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202022-01-21%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%201.23.38.png)

<details>
<summary>POST /users</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/c1af965d-ff4e-4a44-aa83-5f6eb90d01b9/server.memory-road.net_api-docs_%20(1).png)


</div>
</details>

<details>
<summary>PATCH /users</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/59e6f785-f748-4cd1-90d7-89ff058ebc1d/userspatch.png)


</div>
</details>

<details>
<summary>DELETE /users</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/5794229a-492f-46d1-8866-43bc5756f85e/usersdelete.png)


</div>
</details>

<details>
<summary>POST /users/auth/oauth/kakao</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/aa32d117-f060-45b1-9234-129cab9f28de/userskakao.png)


</div>
</details>

<details>
<summary>POST /users/auth/oauth/google</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/cf6290e0-96b4-423b-b766-70bdb037f019/usersgoogle.png)


</div>
</details>

<details>
<summary>POST /users/auth/oauth/naver</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/e765b286-aa14-4654-b50d-6ac98b8d522e/usersnaver.png)


</div>
</details>

<details>
<summary>POST /users/auth/local</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/16c57bfa-232c-4b70-b3ce-d9497486cef0/userslogin.png)


</div>
</details>

<details>
<summary>POST /users/auth/local/email</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/11a19627-1ce0-4440-b1bd-79339d74a57c/usersemail.png)


</div>
</details>

<details>
<summary>POST /users/auth/local/password</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/5462f5e6-9586-4b62-b8d0-632707ed457c/userspassword.png)


</div>
</details>

<details>
<summary>GET /users/auth</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/cb31d439-a645-44a5-9a22-59520216b0fb/userslogout.png)


</div>
</details>

<br/>


<h3>routes</h3>

![](https://images.velog.io/images/haribo/post/c3c519b0-6ea0-4986-b5c1-65b1c9ac6748/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7,%202021-12-31%2017-14-15.png)

<details>
<summary>GET /routes</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/d7c021c9-85ae-4f74-9655-0c305c15ea48/routesget.png)


</div>
</details>

<details>
<summary>POST /routes</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/a561267c-e67b-41e6-97fc-95270f0d12f6/routespost.png)


</div>
</details>

<details>
<summary>PATCH /routes/{routeId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/1d89daa4-7ab0-47f9-8db5-3bab1cca7d2e/routespatch.png)


</div>
</details>

<details>
<summary>DELETE /routes/{routeId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/705e1659-c545-45a6-87cf-a7a02b39f89e/routesdelete.png)


</div>
</details>

<details>
<summary>GET /routes/{routeId}/pins</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/13e4d93c-7a8d-443d-b209-8a1b759e3ae4/getpins.png)


</div>
</details>

<details>
<summary>PATCH /routes/{routeId}/pins/{pinId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/bdc91831-a76e-4d72-9471-53e1566d64af/patchpins.png)


</div>
</details>

<details>
<summary>DELETE /routes/{routeId}/pins/{pinId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/e8d0af55-ebc1-4247-aa64-749453cb962e/deletepins.png)


</div>
</details>

<br/>

<h3>wards</h3>

![](https://images.velog.io/images/haribo/post/2dbbd31d-1c49-4203-b373-3bdea5a7fc31/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7,%202021-12-30%2023-40-53.png)

<details>
<summary>GET /wards</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/5afc9cd3-0c65-449d-acd5-4ff715cee5d0/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7,%202021-12-31%2000-04-28.png)


</div>
</details>

<br/>
