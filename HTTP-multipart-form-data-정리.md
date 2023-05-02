### HTTP(Hyper Text Transfer Protocol)

- 웹 브라우저와 웹 애플리케이션 서버가 통신시 사용하는 프로토콜이다.
- 클라이언트가 요청을 보내면, 서버가 응답하는 단순한 구조로 만들어졌다.
- 무상태 프로토콜로 각각의 요청과 응답은 모두 독립적인 요청과 응답이다.

### MINE 타입 살펴보기

- 서버 또는 클라이언트에게 전송된 리소스의 유형을 알려주기 위한 메커니즘이다.
- 브라우저는 리소스를 받았을 때 해야 할 기본 동작을 결정하기 위해 대게 MIME 타입을 사용한다.
- ‘/’로 구분된 두 개의 문자열인 타입과 서브타입으로 구성된다.
- Content-Type에 쓰이는 형태를 **Mine 타입**이라고 부른다.

![MIME](https://user-images.githubusercontent.com/93811174/235557277-179d74a8-de9e-49ff-98bd-b9059ebb077d.png)


### multipart/form-data

![multipartForm](https://user-images.githubusercontent.com/93811174/235555509-ce4dca41-9cf0-4b87-818e-8c4da4e58689.png)

- 파일 업로드를 구현할 때, 폼을 통해서 파일을 등록해서 전송한다. 이때 HTTP 메시지는 Content-Type 속성이 **multipart/form-data**로 지정되며, 정해진 형식에 따라 메시지를 인코딩하여 전송한다.

![HTTP Request](https://user-images.githubusercontent.com/93811174/235556772-3743e2f8-c96e-49f8-81d0-576f74eac848.PNG)
![HTTP header](https://user-images.githubusercontent.com/93811174/235557223-83492366-c03f-4060-bae4-ab46994c4a0f.PNG)

- Message Body에 들어가는 데이터 타입을 HTTP Header에 명시해줄 수 있다. 명시할 수 있도록 해주는 필드가 **Content-type** 이다.
- Content-type 필드 값이 MIME 타입으로 **multipart/form-data**로 명시된다.
  - 세미콜론으로 구분한 다음 boundary 값을 넣어준다.
  - (개행)boundary 문자열(개행)을 기준으로 메시지 페이로드(payload)를 각 파트로 구분하는 구분자가 된다. 개행은 CRLF로 \r\n을 사용한다.
  - 이해하기 쉽게 boundary는 ---XXX로 자른다고 생각
- boundary 값으로 구분된 각각의 데이터는 다시 header와 payload로 나눠질 수 있으며, header와 payload는 빈 줄로 구분한다.
- 각 파트에는 Content-Type, Content-Disposition 등이 명시된다.
- 마지막 파트의 끝에도 boundary 값이 들어가는데, boundary 값 뒤에 하이픈 2개를 추가한다.(--)
- <form> 요소가 파일이나 이미지를 서버로 전송할 때 주로 사용한다.
```
<form id="frm" enctype="multipart/form-data">
</form>
```
<참고자료>
- https://hahahoho5915.tistory.com/62
- https://soooprmx.com/multipart-form-data-%ed%83%80%ec%9e%85%ec%9d%98-http-%eb%a9%94%ec%8b%9c%ec%a7%80-%ea%b5%ac%ec%84%b1-%eb%b0%a9%eb%b2%95/
- https://www.inflearn.com/course/http-%EC%9B%B9-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC