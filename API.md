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
<summary>DELETE /users</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/84d2e481-436c-417d-9dfe-a2f76b2dccf3/del%20users.png)


</div>
</details>

<details>
<summary>GET /users/auth</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/86ce7e50-348a-4711-b0d6-b6254488a92b/get%20users%20auth.png)


</div>
</details>

<details>
<summary>POST /users/auth/oauth/kakao</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/3b44773e-ed2a-47b8-9053-aaeddd5d63e1/post%20users%20kakao.png)


</div>
</details>

<details>
<summary>POST /users/auth/oauth/google</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/5d9869bc-85cf-4fa7-8dd0-90a6411e5d9c/post%20users%20google.png)


</div>
</details>

<details>
<summary>POST /users/auth/oauth/naver</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/e073ee1a-ee61-4a39-96cc-15ed33ec9b01/post%20users%20naver.png)


</div>
</details>

<details>
<summary>POST /users/auth/local</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/53c5b85e-88d4-4f53-9db8-de10a8fb0c68/post%20users%20local.png)


</div>
</details>

<details>
<summary>PATCH /users/profile</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/893c142c-0606-4165-8c88-f41ee5c8ab8f/patch%20users%20profile.png)


</div>
</details>

<details>
<summary>PATCH /users/user-name</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/abe33493-aa22-46f6-89f9-a94b32522c40/patch%20users%20user-name.png)


</div>
</details>

<details>
<summary>PATCH /users/password</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/c015b380-16f3-4c72-b169-829a038c2e44/patch%20users%20password.png)


</div>
</details>

<details>
<summary>POST /users/auth/local/email</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/527aa8cc-fbae-4644-82f8-4ed8188a45b7/post%20users%20email.png)


</div>
</details>

<details>
<summary>POST /users/auth/local/password</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/8a5a0ee8-c5e8-49d2-98ec-9e38be5bcb2f/post%20users%20password.png)


</div>
</details>



<br/>


<h3>routes</h3>

![](https://images.velog.io/images/haribo/post/e28a21d5-1ce9-469c-b851-d0a14576f24b/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202022-01-21%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%202.57.27.png)

<details>
<summary>GET /routes</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/a7018a39-89c2-4eb1-8955-ac97e292d6d0/get%20routes.png)


</div>
</details>

<details>
<summary>POST /routes</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/b78bf9b5-40f1-4fe1-99b0-3a8f8d85a195/post%20routes.png)


</div>
</details>

<details>
<summary>GET /routes/{routeId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/56f54879-5c33-497b-896c-6f75b714aacd/get%20routes%20id.png)


</div>
</details>

<details>
<summary>PATCH /routes/{routeId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/c5342ec4-0d7d-4592-890c-7e6e8802b3b4/patch%20routes%20id.png)


</div>
</details>

<details>
<summary>DELETE /routes/{routeId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/9e5f2c75-36fd-4208-863b-a1d354880e21/delete%20routes%20id.png)


</div>
</details>

<details>
<summary>POST /routes/{routeId}/pins</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/ff076cc1-15b6-4fb8-8e11-d905b3bed6c6/post%20routes%20id%20pins.png)


</div>
</details>

<details>
<summary>PATCH /routes/{routeId}/pins/{pinId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/d7e810ba-5805-4f67-a86c-1f8b6ac8d762/patch%20routes%20id%20pins.png)


</div>
</details>

<details>
<summary>DELETE /routes/{routeId}/pins/{pinId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/dff26474-f6aa-48dc-97b5-4a976c33439d/delete%20routes%20id%20pins.png)


</div>
</details>

<details>
<summary>DELETE /routes/{routeId}/pins/{pinId}/pictures/{pictureId}</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/336fece8-0c8c-4298-8073-b7cb4ce8fddc/delete%20picture.png)


</div>
</details>

<br/>

<h3>wards</h3>

![](https://images.velog.io/images/haribo/post/3294a823-8c54-4cc9-8e30-a2c0eace14a6/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202022-01-21%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%204.58.58.png)

<details>
<summary>GET /wards</summary>
<div markdown="1">

![](https://images.velog.io/images/haribo/post/fc3a8965-c8ed-48d2-9446-77cf1cfbe1bc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202022-01-21%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%204.59.19.png)


</div>
</details>

<br/>
