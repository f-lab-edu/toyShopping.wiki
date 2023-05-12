## BindingResult JSON
- thymeleaf를 사용하면 알아서 바인딩 메시지를 찾아서 적용시킨다. 심지어 message.properties 읽고 국제화를 할 수 있다.
- 하지만 JSON 형식으로 응답하게 되면 thymeleaf를 거치지 않게되어 에러 메시지를 찾지 않고 기본 메시지가 나가게 된다.

```java
@Tag(name = "member")
@ApiOperation(value = "회원가입", notes = "회원가입")
@RequestMapping(value = "/signup", method = RequestMethod.POST)
public ResponseEntity signUp(@Validated @RequestBody MemberDTO memberDTO, BindingResult bindingResult) {

    // 검증 실패 시
    if (bindingResult.hasErrors()) {
        logger.info("errors={}", bindingResult);
        return new ResponseEntity(bindingResult.getAllErrors(), HttpStatus.BAD_REQUEST);
    }
    memberService.memberRegister(memberDTO);
    return new ResponseEntity(memberDTO, HttpStatus.OK);
}
```

## ResponseEntity란?

- ResponseEntity란 HttpEntity를 상속받는, 결과 데이터와 HTTP 상태 코드를 직접 제어할 수 있는 클래스이다.
- ResponseEntity에는 사용자의 HttpRequest에 대한 응답 데이터가 포함된다.
- HttpEntity에는 HTTP 요청(Request) 또는 응답(Response)에 해당하는 HttpHeader와 HttpBody를 포함하는 클래스이다.
- HttpEntity 클래스를 상속받아 구현한 클래스가 **RequestEntity, ResponseEntity** 클래스이다.
- ResponseEntity는 **HttpStatus, HttpHeaders, HttpBody**를 포함한다.
