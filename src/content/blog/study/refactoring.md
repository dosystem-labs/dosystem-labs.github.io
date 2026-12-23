---
title: '게시판 리팩토링'
description: '회원과 인증 분리, 세션 만료 처리, 조회수 중복 방지 쿠키, 공통 컴포넌트, Swagger 인터페이스 분리 2개월 차 게시판을 정리한 것을 기록합니다.'
pubDate: '2026-12-22'
category: 'study'
tags: ['리팩토링', 'React', 'Spring Boot', 'Swagger', 'Bean Validation', '8주 차']
author: 'hyunmin-choo'
draft: false
---

8주 차에는 피드백 반영과 리팩토링을 진행하며 2개월 동안 만든 게시판을 정리했습니다. 이 글에서는 무엇을 어떤 기준으로 나눴는지, 그 과정에서 어떤 문제를 해결했는지 정리합니다.

## 회원과 인증 분리

"회원"과 "인증"은 둘 다 사용자와 관련 있어서 한곳에 두었지만, 기능이 다르므로 분리했습니다.

| 구분 | 하는 일 | 예 |
|---|---|---|
| 회원 | 계정 데이터를 다룸 | 회원가입, 아이디·닉네임 중복 확인, 닉네임 변경, 탈퇴 |
| 인증 | 지금 누가 로그인했는지 다룸 | 로그인, 로그아웃, 로그인 상태 확인, 세션 만료, 로그인 필요 화면 보호 |

### 백엔드

로그인, 로그인 상태 확인, 로그아웃을 `AuthController`와 `AuthService`로 옮기고, 주소도 `/auth` 아래로 모았습니다.

```text
controller/AuthController.java    /auth/login, /auth/session, /auth/logout
service/AuthService.java          아이디·비밀번호 확인, 로그인한 회원 조회
controller/MemberController.java  회원가입, 중복 확인, 내 정보 수정, 탈퇴
```

탈퇴는 끝나면 세션도 지워야 하지만, 이 코드는 탈퇴의 일부라서 `MemberController`에 두었습니다.

### 프론트

인증 코드는 회원 기능 안의 하위 폴더 `features/member/auth`로 모았습니다.

```text
features/member/
  auth/
    auth.ts           AuthContext, useAuth, useLoginMemberId
    AuthProvider.tsx  로그인 상태를 받아 Context로 전달
    api.ts            login, logout, 로그인 상태 확인
    hooks.ts          useMyInfo, useLogin, useLogout, useClearLogin
    type.ts           LoginRequest, LoginUser
  api.ts, hooks.ts    회원가입, 중복 확인, 닉네임 변경, 탈퇴
```

화면에서는 전과 같이 `useAuth()`로 로그인한 사용자를 꺼내 쓰고, 가져오는 위치만 바뀌었습니다. 로그인과 관련된 문제가 생기면 이 폴더부터 보면 됩니다.

## 로그인 상태와 세션 만료 처리

### 비회원은 에러가 아니라 204(No Content)

프론트는 앱을 열 때 `/auth/session`으로 로그인했는지 묻습니다. 
전에는 비회원 상태에서 호출되는 회원 확인이 브라우저 콘솔 에러로 표시되어 보이지 않는 것이 좋겠다는 피드백이 있었습니다.
비회원이 게시판을 보는 것은 정상적인 상황이라, 401 에러 대신 204(No Content)로 응답하게 했습니다.

```java
@GetMapping("/session")
public ResponseEntity<MemberResponse> session(
    @SessionAttribute(name = Session.LOGIN_MEMBER_ID, required = false)
    Long memberId
) {
    if (memberId == null) {
        return ResponseEntity.noContent().build();
    }
    return ResponseEntity.ok(authService.loginMember(memberId));
}
```

프론트는 204를 받으면 회원 정보를 `null`로 처리합니다. 401은 로그인이 필요한 API를 로그인 없이 불렀을 때만 쓰게 되어, "비회원"과 "로그인이 필요한 요청"이 구분됩니다.
```tsx
//로그인 상태확인 - 내 정보 조회 (로그인 안 했으면 null)
export async function fetchMyInfo() {
  const response = await apiClient.get<MemberInfo>('/auth/session')
  return response.status === 204 ? null : response.data
}

```

### 세션 만료는 한 곳에서 처리

화면을 열어 둔 사이 세션이 만료되면, 서버는 로그아웃 상태인데 화면에는 로그인한 상태로 남습니다. 이 처리를 API마다 넣지 않고, 모든 조회와 변경의 실패가 모이는 `QueryCache`와 `MutationCache`의 `onError`에 두었습니다.

```tsx
function handleLoginRequired(queryClient: QueryClient, error: unknown) {
  if (isAxiosError(error) && error.response?.data?.code === 'LOGIN_REQUIRED') {
    queryClient.invalidateQueries({ queryKey: memberKeys.me })
    queryClient.invalidateQueries({ queryKey: postKeys.pages })
    queryClient.invalidateQueries({ queryKey: postKeys.details, refetchType: 'none' })
  }
}

const client: QueryClient = new QueryClient({
  queryCache: new QueryCache({ onError: (error) => handleLoginRequired(client, error) }),
  mutationCache: new MutationCache({ onError: (error) => handleLoginRequired(client, error) }),
})
```

어떤 요청이든 `LOGIN_REQUIRED`로 실패하면 내 정보와 게시글 목록을 다시 받습니다. 게시글 상세는 `refetchType: 'none'`으로 오래된 데이터라고 표시만 해 두고, 바로 다시 요청하지는 않습니다.

### 로그인하면 보던 화면으로

내 정보를 다시 받으면 204가 와서 `user`가 `null`이 됩니다. 이때 로그인이 필요한 화면에 있었다면 `RequireAuth`가 로그인 화면으로 보내면서 현재 주소를 함께 넘깁니다.

```tsx
<Navigate to="/login" replace state={{ from: location.pathname + location.search }} />
```

로그인 화면은 `user`가 생기면 넘겨받은 주소로 돌려보냅니다.

```tsx
const from: string = location.state?.from ?? '/'

if (user) {
  return <Navigate to={from} replace />
}
```

로그인 성공 콜백이 아니라 `user`가 있는지를 기준으로 이동하므로, 이미 로그인한 사람이 주소창에 `/login`을 입력한 경우도 같은 코드로 처리됩니다.

## 조회수 중복 방지 쿠키 만료시간 정책 변경

**이전에는 쿠키를 점으로 이을때마다 만료시간이 24시간으로 갱신되었습니다.** 브라우저가 도메인마다 저장하는 쿠키 개수에는 한도가 있어서, 글마다 쿠키를 만들면 한도에 달합니다. 그래서 `12.35.108`처럼 글 번호를 점으로 이어 쿠키 하나에 담았습니다. 글 번호가 세 자리면 점까지 4바이트라, 쿠키 하나의 크기인 약 4KB에 1,000개 정도 들어갑니다.

**24시간이 아니라 한국 시간 자정에 만료됩니다.** 글을 볼 때마다 쿠키를 새로 발급하므로, 만료를 24시간으로 두면 볼 때마다 기한이 늘어나 글 번호가 계속 쌓일 수 있습니다. 자정으로 고정하면 몇 번을 다시 발급해도 만료 시각이 같습니다.

```java
return ResponseCookie.from(VIEWED_POSTS, newValue)
    .path(contextPath + "/posts") //게시글 요청에만 전송
    .maxAge(untilMidnight())      //오늘 자정에 만료
    .httpOnly(true)               //JavaScript에서 읽거나 바꿀 수 없게
    .sameSite("Lax")
    .build();
```
```java
//지금부터 오늘 자정까지 남은 시간
private Duration untilMidnight() {
    LocalDateTime now = LocalDateTime.now(KOREA);
    LocalDateTime midnight = LocalDate.now(KOREA).plusDays(1).atStartOfDay();
    return Duration.between(now, midnight);
}
```

## 공통 컴포넌트를 나눈 기준

### 로딩, 에러 메시지

페이지마다 따로 그리던 로딩과 에러 표시를 `LoadingMessage`, `ErrorMessage`로 묶었습니다.

```tsx
export function ErrorMessage({ error }: { error: unknown }) {
  return (
    <p role="alert" className={styles.error}>
      {getErrorMessage(error)}
    </p>
  )
}
```

에러 색이나 문구를 고칠 때 한 파일만 고치면 됩니다. `role="alert"`를 붙이면 화면 읽기 프로그램이 에러를 바로 읽어 줍니다. 입력칸 아래에 붙는 에러는 입력 컴포넌트(`TextField`)가 따로 그리므로 그대로 두었습니다.

### 게시판 제목과 글쓰기 버튼

메인과 목록 화면에는 "게시판" 제목과 글쓰기 버튼이 똑같이 있었습니다. 모양뿐 아니라 **규칙(로그인했을 때만 글쓰기)** 까지 같아서 컴포넌트로 뺐습니다.

```tsx
export default function BoardTitle() {
  const { user } = useAuth()

  return (
    <div className={styles.titleRow}>
      <h1 className={styles.title}>게시판</h1>
      {user && (
        <LinkButton to="/posts/new" variant="primary">
          글쓰기
        </LinkButton>
      )}
    </div>
  )
}
```

### 작성·수정 폼

`PostFormPage`에 함께 있던 입력 폼은 `features/post/components/PostForm.tsx`로 옮겼습니다. 페이지에는 "작성이면 빈 폼, 수정이면 기존 글을 채운 폼"을 고르는 부분만 남겼습니다. 이때 pages와 features의 역할을 이렇게 나눴습니다.

- **pages:** 라우트에 연결되는 껍데기. 어떤 데이터를 불러와 어떤 컴포넌트에 넘길지만 정함
- **features:** 그 기능의 부품. 폼, 목록, 버튼처럼 실제로 화면을 그리는 컴포넌트

## Swagger 설명을 인터페이스로 옮기다 만난 검증 에러

컨트롤러에는 요청을 처리하는 코드만 남기려고, `@Operation`, `@ApiResponse` 같은 문서용 애너테이션을 인터페이스로 옮기고 컨트롤러가 구현하게 했습니다. 

### 옮기자마자 생긴 문제

처음에는 문서용 애너테이션만 옮기고, `@Valid`, `@Min`, `@NotBlank` 같은 검증 애너테이션은 컨트롤러 파라미터에 그대로 두었습니다. 그러자 검증이 걸린 API를 부를 때 500 에러가 났습니다.

```text
jakarta.validation.ConstraintDeclarationException: HV000151:
A method overriding another method must not redefine the parameter constraint configuration
```

Bean Validation 명세에는 **부모 타입(인터페이스)의 메서드를 구현하는 메서드는 파라미터 검증 조건을 새로 정의할 수 없다**는 규칙이 있습니다. 구현 클래스가 조건을 더 붙이면, 인터페이스만 보고 호출하는 쪽이 예상하지 못한 조건이 생기기 때문입니다. 컨트롤러가 인터페이스를 구현하는 순간, 컨트롤러 파라미터의 검증 애너테이션이 "새로 정의한 조건"이 된 것입니다.

이 에러는 컴파일할 때가 아니라 검증이 실제로 도는 API를 호출할 때 납니다.

### 해결: 검증 조건은 인터페이스에

검증 조건을 인터페이스로 옮기고, 컨트롤러에는 `@RequestBody`, `@RequestParam`처럼 요청을 어떻게 받을지만 남겼습니다.

```java
//인터페이스: 문서 + 검증 조건
@Operation(summary = "아이디 중복확인")
void checkLoginId(
    @NotBlank(message = "아이디를 입력해주세요")
    @Pattern(regexp = CommonPattern.LOGIN_REGEXP, message = CommonPattern.LOGIN_MESSAGE)
    String loginId
);
```

```java
//컨트롤러: 요청을 받는 방법만
@GetMapping("/check-login-id")
@ResponseStatus(HttpStatus.NO_CONTENT)
public void checkLoginId(
    @RequestParam String loginId
) {
    memberService.checkLoginId(loginId);
}
```

## 작은 정리들

### 본문 없는 응답은 204로 통일

`ResponseEntity<Void>`와 `@ResponseStatus`를 섞어 쓰던 것을 `@ResponseStatus(HttpStatus.NO_CONTENT)`로 맞췄습니다. 로그아웃도 본문이 없으니 200 대신 204로 바꿨습니다.

### "탈퇴한 회원" 표시를 엔티티로

게시글 목록, 게시글 상세, 댓글 목록 응답에 탈퇴 여부를 확인하는 같은 삼항 연산자가 있었습니다. 탈퇴한 회원을 어떻게 표시할지는 회원의 규칙이라 `Member`에 메서드를 두었습니다.

```java
public String getDisplayName() {
    return isWithdrawn() ? "탈퇴한 회원" : this.nickname;
}
```

이제 표시 문구를 바꿀 때 한 곳만 고치면 되고, 응답 DTO는 `MemberStatus`를 알 필요가 없습니다.

### 중복 확인 상태를 mutation으로

회원가입 화면은 아이디, 닉네임 중복 확인 결과를 `useState`로 따로 들고 있었습니다. 그런데 `useMutation`은 성공 여부를 `isSuccess`로 이미 들고 있고, 입력이 바뀔 때 부르는 `reset()`이 이 값도 되돌립니다. 같은 정보를 두 군데에 두면 어긋날 수 있어서 state를 지웠습니다.

```tsx
checkLoginId.mutate(loginId)

const canSubmit = checkLoginId.isSuccess && checkNickname.isSuccess && ...
```

## 정리

- 회원(계정 데이터)과 인증(지금 누가 로그인했나)을 나누고, 세션 만료는 한 곳에서 처리했습니다.
- 조회수 쿠키는 하나에 이어 붙이고 자정에 만료시켜, 개수와 크기가 계속 늘지 않게 했습니다.
- Swagger 설명을 인터페이스로 옮기면 검증 조건도 함께 옮겨야 합니다.
- 같은 정보를 두 군데에 두지 않습니다. 탈퇴 표시는 엔티티 한 곳, 중복 확인 결과는 mutation 상태 하나로 모았습니다.
