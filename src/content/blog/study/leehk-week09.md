---
title: '동일한 요청에 서로 다른 에러 메시지가 반환되는 원인'
description: '회원가입을 예시로 동일한 요청에 서로 다른 에러 메시지가 반환되는 원인과 프론트엔드 유효성 검증을 통한 개선 과정을 정리해봤습니다.'
pubDate: '2026-12-30'
category: 'study'
tags: ['Bean Validation', 'React', '유효성 검증', '에러 처리']
author: 'hogyun-lee'
draft: false
---

## 1. 문제 상황: 동일한 요청에 서로 다른 에러 메시지 출력

기존에는 백엔드에서 검증을 수행한 후 백엔드의 에러 메시지를 프론트로 그대로 전달하여 출력하는 구조였다.

예를 들어 회원가입 시 모든 입력창을 비워 둔 상태에서 회원가입 버튼을 클릭하면 매번 서로 다른 에러 메시지가 출력되는 문제가 발생했다.

#### - Request Body

```json
{
  "loginId": "",
  "password": "",
  "passwordCheck": "",
  "nickname": "",
  "email": ""
}
```

#### - Response Body

![](../images/leehk-week09/image1.png)

![](../images/leehk-week09/image2.png)

![](../images/leehk-week09/image3.png)

---

## 2. 원인

### (1) 회원가입 Request DTO에 여러 검증 조건들이 존재

#### - SignUpRequest.java

```java
@Getter
@NoArgsConstructor
public class SignUpRequest {
    @NotBlank(message = "아이디를 입력해주세요.")
    @Pattern(regexp = "^(?=.*[a-z])(?=.*[0-9])[a-z0-9]{4,20}$", message = "아이디는 영문 소문자와 숫자를 모두 포함하여 4~20자여야 합니다.")
    private String loginId;

    @NotBlank(message = "비밀번호를 입력해주세요.")
    @Pattern(regexp = "^(?=.*[A-Za-z])(?=.*[0-9])(?=.*[!@#$%^&*?])[A-Za-z0-9!@#$%^&*?]{8,20}$", message = "비밀번호는 영문, 숫자, 특수문자를 포함한 8~20자여야 합니다.")
    private String password;

    @NotBlank(message = "비밀번호 확인을 입력해주세요.")
    private String passwordCheck;

    @NotBlank(message = "닉네임을 입력해주세요.")
    @Size(min = 2, max = 10, message = "닉네임은 2~10자여야 합니다.")
    private String nickname;

    @NotBlank(message = "이메일을 입력해주세요.")
    @Size(max = 100, message = "이메일은 100자 이하여야 합니다.")
    @Pattern(regexp = "^[A-Za-z0-9._%+-]+@(naver\\.com|gmail\\.com|kakao\\.com)$", message = "naver.com, gmail.com, kakao.com만 가능합니다.")
    private String email;
}
```

| 필드 | 빈 문자열 입력 시 실패하는 검증 | 오류 개수 |
| --- | --- | ---: |
| loginId | `@NotBlank`, `@Pattern` | 2 |
| password | `@NotBlank`, `@Pattern` | 2 |
| passwordCheck | `@NotBlank` | 1 |
| nickname | `@NotBlank`, `@Size` | 2 |
| email | `@NotBlank`, `@Pattern` | 2 |
| **합계** | | **9** |

#### => 모든 입력창이 비어있는 상태에서 회원가입을 요청하면 총 9개의 검증 에러가 발생한다.

### (2) Bean Validation의 검증 실행 순서 미보장

#### - Jakarta Bean Validation 공식 문서

![](../images/leehk-week09/image4.png)

#### => “기본적으로 제약 조건(constraints)은 속한 그룹과 관계없이 특정한 순서 없이 평가됩니다.”

#### - SignUpRequest.java

```java
@NotBlank(message = "아이디를 입력해주세요.")
@Pattern(regexp = "^(?=.*[a-z])(?=.*[0-9])[a-z0-9]{4,20}$", message = "아이디는 영문 소문자와 숫자를 모두 포함하여 4~20자여야 합니다.")
private String loginId;

@NotBlank(message = "닉네임을 입력해주세요.")
@Size(min = 2, max = 10, message = "닉네임은 2~10자여야 합니다.")
private String nickname;
```

따라서 회원가입 시 `@NotBlank`가 `@Pattern`보다 먼저 검증된다는 보장이 없고, **아이디 검증**이 **닉네임 검증**보다 먼저 실행된다는 보장도 없다.

### (3) 단일 에러 메시지 반환 구조

#### - ErrorResponse.java

```java
@Getter
@AllArgsConstructor
public class ErrorResponse {
    private String message;
}
```

#### - GlobalExceptionHandler.java

```java
String message = e.getBindingResult()
        .getFieldErrors()
        .get(0)
        .getDefaultMessage();
```

게다가 기존 에러 응답 DTO는 **하나의 메시지만 반환**하도록 설계했다. 이에 따라 **GlobalExceptionHandler**에서 오류 목록을 가져온 후 **get(0)** 을 사용하여 여러 에러가 동시에 발생하더라도 첫번째 에러만 추출하여 반환했다.

결론적으로 에러들의 우선순위가 보장되지 않은 상황에서 첫 번째 메시지만 반환했기 때문에 요청마다 서로 다른 에러 메시지가 보여지는 문제가 발생했다.

---

## 3. 개선 사항

### (1) 프론트엔드 유효성 검증 추가

#### - validation.ts

```typescript
// 닉네임 검증
export function validateNickname(nickname: string) {
  if (!nickname.trim()) {
    return '닉네임을 입력해주세요.'
  }
  if (nickname.length < 2 || nickname.length > 10) {
    return '닉네임은 2~10자여야 합니다.'
  }
  return undefined
}
```

프론트 검증을 추가하여 프론트에서 정의한 에러 메시지를 화면에 표시하고, if와 return을 사용하여 에러 메시지의 우선순위를 직접 결정했다.

### (2) 회원가입 버튼 비활성화

#### - SignupPage.tsx

```typescript
const loginIdError = validateLoginId(loginId)
const passwordError = validatePassword(password)
const passwordCheckError = validatePasswordCheck(password, passwordCheck)
const nicknameError = validateNickname(nickname)
const emailError = validateEmail(email)

const canSubmit =
  !loginIdError &&
  !passwordError &&
  !passwordCheckError &&
  !nicknameError &&
  !emailError &&
  !isPending

// ...

function handleSignup() {
if (!canSubmit) {
    return
}

// ...

}
```

#### - Signup.tsx

```tsx
<Button onClick={handleSignup} disabled={!canSubmit}>
  {isSignupPending ? '처리중...' : '회원가입'}
</Button>
```

#### => 회원가입에서 모든 입력값이 검증을 통과한 경우에만 회원가입 버튼을 활성화하여 에러 메시지가 바뀌는 문제를 방지했다.

---

## 4. 한계점

프론트 검증을 추가하여 화면단에선 에러 메시지가 매번 다르게 표시되는 문제를 개선했다. 

다만 여전히 **백엔드**에선 여러 개의 메시지 중 첫 번째 메시지만 반환하고 있는 상황이라, **Postman**을 통해 테스트를 진행하면 기존 문제가 재현된다.

---

## 5. 향후 개선 사항

### (1) 에러 응답 DTO 구조 변경

#### - 검증 실패 시 예상 Response Body 일부

```json
{
  "loginId": [
    {
      "code": "NotBlank",
      "message": "아이디를 입력해주세요."
    },
    {
      "code": "Pattern",
      "message": "아이디는 영문 소문자와 숫자를 모두 포함하여 4~20자여야 합니다."
    }
  ],
  "nickname": [
    {
      "code": "NotBlank",
      "message": "닉네임을 입력해주세요."
    },
    {
      "code": "Size",
      "message": "닉네임은 2~10자여야 합니다."
    }
  ]
}
```

#### - ErrorResponse.java

```java
@Getter
@AllArgsConstructor
public class ErrorResponse {
    private String code;
    private String message;
}
```

기존 `ErrorResponse`에 `code`를 추가하고, `GlobalExceptionHandler`에서 `Map<String, List<ErrorResponse>>` 구조를 활용하여 모든 에러의 코드와 메시지를 함께 반환하도록 개선할 수 있다.

그 후 프론트에서 에러 코드를 기준으로 메시지 출력의 우선순위를 결정할 수 있도록 한다.
