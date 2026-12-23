---
title: '게시판 완성 및 리팩토링'
description: '게시판 프로젝트의 에러 및 로딩 처리를 개선하고, Context를 활용한 인증 정보 관리 과정을 정리해봤습니다.'
pubDate: '2026-12-23'
category: 'study'
tags: ['React', '에러 처리', '로딩 처리', 'Context API', 'Refactoring']
author: 'hogyun-lee'
draft: false
---

## 1. 에러 처리 개선

### (1) 공통 에러 처리

기존에는 각 페이지에서 백엔드가 반환한 에러 메시지와 상태 코드를 처리하는 로직을 별도로 작성해야 했다.

이를 개선하기 위해 **공통 에러 처리 함수**를 만들어 여러 페이지에서 재사용할 수 있도록 했다.

#### - error.ts

```typescript
import axios from 'axios'

export type ErrorResponse = {
  message: string
}

// 1. 백엔드에서 반환한 HTTP 상태 코드 추출
export function getErrorStatus(error: unknown): number | undefined {
  if (axios.isAxiosError(error)) {
    return error.response?.status
  }
}

// 2. 백엔드에서 반환한 에러 메시지 추출
export function getErrorMessage(error: unknown): string {
  if (axios.isAxiosError<ErrorResponse>(error)) {
    return error.response?.data?.message ?? 'api 요청 중 오류 발생'
  }

  return '알 수 없는 오류 발생'
}
```

| 함수 | 역할 |
| --- | --- |
| `getErrorStatus()` | 백엔드 상태 코드 추출 |
| `getErrorMessage()` | 백엔드 에러 메시지 추출 |

#### - PostDetailPage.tsx

```tsx
// 존재하지 않는 게시글 ID로 접근 시 404 페이지 렌더링
if (getErrorStatus(postError) === 404) {
  return <NotFoundPage />
}
```

#### => 백엔드 상태 코드 추출하여 검사

#### - LoginPage.tsx

```tsx
return (
  <div className={styles.container}>
    <Login
      loginId={loginId}
      setLoginId={setLoginId}
      password={password}
      setPassword={setPassword}
      isPending={isPending}
      errorMessage={isError ? getErrorMessage(error) : null}
      handleLogin={handleLogin}
      reset={reset}
    />
  </div>
)
```

![](../images/leehk-week08/image7.png)

#### => 공통 함수를 통해 추출한 백엔드 에러 메시지를 로그인 화면에 표시하는 모습

### (2) 비로그인 사용자의 401 응답 개선

현재 프로젝트에서는 처음 페이지에 접속할 때 로그인 여부를 확인하기 위해 **내 정보 조회 API**를 호출하지만, 비로그인 상태이기 때문에 401 응답이 발생하는 문제가 있었다.

비로그인 상태는 로그인 여부를 확인하는 과정에서 발생할 수 있는 정상적인 상태이지만, 이를 오류 응답으로 처리하면 향후 유지보수 시 실제 에러인지 정상 응답인지 구분하기 어려워질 수 있다고 판단했다.

따라서 내 정보 조회 API에 한해 비로그인 상태를 **204 No Content**로 응답하도록 개선했다.


#### - 백엔드 MemberController.java

```java
// 내 정보 조회 GET /api/members/me
@GetMapping("/me")
public ResponseEntity<MyInfoResponse> getMyInfo(@AuthenticationPrincipal Long id) {

    // 비로그인 상태인 경우 204
    if (id == null) {
        return ResponseEntity.noContent().build();
    }

    // 로그인 상태인 경우 200
    MyInfoResponse response = memberService.getMyInfo(id);

    return ResponseEntity.ok(response);
}
```

#### - 백엔드 SecurityConfig.java

```java
// 비로그인 사용자도 내 정보 조회 API에 접근할 수 있도록 설정
.requestMatchers(HttpMethod.GET,
    "/api/members/me"
).permitAll()
```

내 정보 조회 API는 비로그인 상태에서도 접근할 수 있도록 설정하고, 인증된 회원 ID가 존재하지 않으면 204 응답을 반환하도록 했다.

#### - 프론트엔드 memberApi.ts

```typescript
// 내 정보 조회 GET /api/members/me
export async function getMyInfo() {
  const response = await apiClient.get<MyInfoResponse>(`${BASE_PATH}/me`)

  if (response.status === 204) {
    return null
  }

  return response.data
}
```

프론트엔드에서는 상태 코드가 204인 경우 `null`을 반환하여 회원 정보가 없는 상태로 처리했다.

| 로그인 상태 | 개선 전 | 개선 후 |
| --- | --- | --- |
| 비로그인 | 401 Unauthorized | 204 No Content |
| 로그인 | 200 OK | 200 OK |

#### - 개선 전 비로그인 사용자 접속 시

![](../images/leehk-week08/image1.png)

#### - 개선 후 비로그인 사용자 접속 시

![](../images/leehk-week08/image2.png)


#### - 로그인 사용자 접속 시

![](../images/leehk-week08/image3.png)


### (3) 404 Not Found 페이지 구현

기존에는 잘못된 경로로 접근할 경우 빈 화면이 표시되어 사용자가 원인을 파악하기 어렵다는 문제가 있었다.

이를 해결하기 위해 **NotFoundPage 컴포넌트**를 별도로 분리하고 재사용하도록 구현했다.

- 존재하지 않는 URL 경로로 접근한 경우
- 잘못된 게시글 ID로 접근한 경우

![](../images/leehk-week08/image8.png)

---

## 2. 로딩 처리 개선

React Query의 `isPending`을 사용하여 API 요청이 처리되는 동안 버튼을 비활성화하고 '처리중...' 메시지를 표시하도록 구현했다.

그러나 기존에는 여러 요청의 `isPending`을 하나로 통합하여 사용했기 때문에 특정 버튼을 클릭하더라도 모든 버튼에 **처리중...** 메시지가 표시되는 문제가 있었다.

### (1) 개선 전

#### - SignupPage.tsx

```typescript
const isPending =
  isCheckLoginIdPending ||
  isCheckEmailPending ||
  isCheckNicknamePending ||
  isSignupPending
```

#### - Signup.tsx

```tsx
<Button onClick={handleCheckLoginId} disabled={isPending}>
  {isPending ? '처리중...' : '중복확인'}
</Button>
```

![](../images/leehk-week08/image5.png)

### (2) 개선 후

이를 해결하기 위해 **각 커스텀 훅의 isPending을 개별적으로 사용**하여 현재 요청을 처리 중인 버튼에만 해당 메시지가 표시되도록 개선했다.

#### - SignupPage.tsx

```typescript
const isPending =
  isCheckLoginIdPending ||
  isCheckEmailPending ||
  isCheckNicknamePending ||
  isSignupPending
```

#### - Signup.tsx

```tsx
<Button onClick={handleCheckLoginId} disabled={isPending}>
  {isCheckLoginIdPending ? '처리중...' : '중복확인'}
</Button>
```

기존의 통합 `isPending`은 요청 처리 중 입력창과 전체 버튼을 비활성화하는 데 사용하고, 개별 `isPending`은 현재 요청을 처리 중인 버튼의 메시지를 변경하는 데 사용했다.

| 구분 | 역할 |
| --- | --- |
| 통합 `isPending` | 요청 처리 중 모든 입력창 및 버튼 비활성화 |
| `isCheckLoginIdPending` | 아이디 중복 확인 버튼의 처리 상태 표시 |
| `isCheckNicknamePending` | 닉네임 중복 확인 버튼의 처리 상태 표시 |
| `isCheckEmailPending` | 이메일 중복 확인 버튼의 처리 상태 표시 |
| `isSignupPending` | 회원가입 버튼의 처리 상태 표시 |

![](../images/leehk-week08/image6.png)

---

## 3. Context API를 활용한 인증 정보 관리

### (1) Context 사용 이유

기존에는 부모 컴포넌트에서 자식 컴포넌트로 데이터를 전달하기 위해 Props를 사용했다.

하지만 인증 정보는 프로젝트 전역에서 사용되므로 여러 계층의 컴포넌트를 거쳐 Props를 전달해야 하는 문제가 있었다.

따라서 **Context API**를 사용하여 중간 컴포넌트를 거치지 않고 인증 정보가 필요한 하위 컴포넌트에서 직접 사용할 수 있도록 구현했다.

### (2) 구현 방법

#### - AuthContext.tsx

```tsx
// Context를 통해 전역으로 공유할 인증 관련 데이터의 타입 정의
type AuthContextType = {
  member: MyInfoResponse | null
  isLoggedIn: boolean 
  isPending: boolean   
}

// createContext: Context 생성
export const AuthContext = createContext<AuthContextType | undefined>(undefined)
```

`AuthContext`에서는 하위 컴포넌트에 전달할 인증 정보의 타입을 지정하고, `createContext()`를 사용하여 Context를 생성했다.

#### - AuthProvider.tsx

```tsx
export default function AuthProvider({ children }: AuthProviderProps) {
  const { data, isPending } = useGetMyInfo()

  const member = data ?? null

  const isLoggedIn = member !== null

  return (
    <AuthContext.Provider value={{ member: member, isLoggedIn: isLoggedIn, isPending: isPending }}>
      {children}
    </AuthContext.Provider>
  )
}
```

`AuthProvider`에서 내 정보 조회 API를 호출하고 조회 결과를 기반으로 인증 상태를 관리했다.

또한 `AuthContext.Provider`의 `value` 속성을 통해 하위 컴포넌트에 전달할 값을 지정했다.

| 변수 | 역할 |
| --- | --- |
| `member` | 현재 로그인한 회원 정보 (회원 정보가 없으면 `null`) |
| `isLoggedIn` | 로그인 여부 |
| `isPending` | 회원 조회 진행 여부 |

하위 컴포넌트에서는 `useContext()`를 사용하여 인증 정보를 가져올 수 있다.

```typescript
const auth = useContext(AuthContext)
```

### (3) 사용 예시

#### - LoginPage.tsx

```tsx
const auth = useContext(AuthContext)

// Context가 제공되지 않은 경우 화면 렌더링 X
if (!auth) {
  return null
}

// 이미 로그인한 사용자라면 메인 페이지로 이동
if (auth.isLoggedIn) {
  return <Navigate to="/" replace />
}
```

`useContext()`를 통해 인증 정보를 가져오고, 이미 로그인한 사용자가 로그인 페이지에 접근하면 메인 페이지로 리다이렉트 되도록 구현했다.
