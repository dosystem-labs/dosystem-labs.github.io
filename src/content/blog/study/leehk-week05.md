---
title: 'React Router 정리'
description: '리액트 라우터에 대해 정리해봤습니다.'
pubDate: '2026-12-04'
category: 'study'
tags: ['React', 'React Router', '라우팅']
author: 'hogyun-lee'
draft: false
---

## 개요

안녕하세요 이호균입니다. 프로젝트에서 페이지 이동 기능을 구현하며 라우터에 대해 정리해봤습니다.

---

## 1. 라우팅(Routing)이란?

![](../images/leehk-week05/image1.png)

사용자가 접근한 **URL에 따라 보여줄 페이지를 결정하는 과정**이다.

### `http://localhost:5173/posts/5`


| URL 경로 | 페이지 |
|---|---|
| `/` | 메인화면 |
| `/posts` | 게시글 목록 페이지 |
| `/posts/5` | 5번 게시글 조회 |

---

## 2. React Router의 필요성

HTML에서는 `<a>` 태그를 사용해 페이지를 이동할 수 있다.

```html
<a href="/posts">게시판</a>
```

하지만 이 방식은 링크 이동 시 **새 HTML 문서 전체를 다시 로드**하는 방식이라 SPA의 장점을 살리기 어렵다. 따라서 Router를 사용하여 **필요한 부분만 다시 렌더링**하는 방식이 더 효율적이다.


\* **SPA:** 페이지 이동 시 HTML 문서 전체를 다시 불러오지 않고 하나의 HTML 문서 안에서 컴포넌트만 바꾸는 방식

![](../images/leehk-week05/image3.png)

\* **MPA:** 페이지 이동 시 새로운 HTML 문서를 받아와 화면 전체를 다시 로드하는 방식

![](../images/leehk-week05/image2.png)

---

## 3. React Router 장점

### (1) 페이지 새로고침 없이 화면 전환

이로인해 불필요한 로딩을 줄여 **속도가 빨라지고** 메모리에 저장되어 있는 로그인 여부, 토큰, 사용자 정보 등의 **상태를 유지**할 수 있다.

### (2) URL을 직관적으로 관리할 수 있다.

```tsx
export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/posts" element={<PostListPage />} />
        <Route path="/posts/:postId" element={<PostDetailPage />} />
        <Route path="/posts/create" element={<PostCreatePage />} />
        <Route path="/posts/:postId/update" element={<PostUpdatePage />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/signup" element={<SignupPage />} />
        <Route path="/mypage" element={<MyInfoPage />} />
        <Route path="*" element={<h1>페이지를 찾을수 없습니다</h1>} />
      </Routes>
    </BrowserRouter>
  )
}
```

### (3) 동적 경로를 편하게 구현할 수 있다.

라우터를 사용하면 `/posts/:postId`와 같이 경로를 지정하고 `useParams()`을 통해 매개변수를 쉽게 가져올 수 있지만, 사용하지 않으면 **매개변수 추출 로직을 직접 구현**해야한다.

---

## 4. 주요 Router

React Router에는 `BrowserRouter`, `HashRouter`, `createBrowserRouter + RouterProvider` 등이 있다.

### (1) `BrowserRouter`

```tsx
<BrowserRouter>
  <Routes>
    <Route path="/" element={<HomePage />} />
    <Route path="/posts" element={<PostListPage />} />
  </Routes>
</BrowserRouter>
```

- History API를 사용해 URL을 관리한다.
- 깔끔한 URL을 사용할 수 있다 => `https://example.com/posts`
- SEO에 유리하다.

\* **History API:** 브라우저의 방문 기록을 조작할 수 있게 해주는 방법을 제공

\* **SEO:** 웹사이트가 검색 결과에 잘 노출되도록 최적화하는 작업

### (2) `HashRouter`

```tsx
<HashRouter>
  <Routes>
    <Route path="/" element={<HomePage />} />
    <Route path="/posts" element={<PostListPage />} />
  </Routes>
</HashRouter>
```

- URL에 `#`이 포함된다 => `https://example.com/#/posts`
- URL에서 `#` 이후의 값은 서버에 전달되지 않는다.
- SEO에 불리하다.

### (3) `createBrowserRouter + RouterProvider`

```tsx
import { createBrowserRouter } from 'react-router'
import { RouterProvider } from 'react-router/dom'

const router = createBrowserRouter([
  { path: '/', element: <HomePage /> },
  { path: '/posts', element: <PostListPage /> },
])

export default function App() {
  return <RouterProvider router={router} />
}
```

- React Router `v6.4`부터 도입됨
- `Data Mode`에서 사용할 경우 공식 문서에서 권장하는 방식
- BrowserRouter와 마찬가지로 히스토리 API 사용

\* **Data Mode:** 단순 페이지 이동뿐 아니라 해당 페이지에서 필요한 데이터 작업(조회, 등록, 수정, 삭제 등)도 함께 관리할 수 있도록하는 모드
따라서 BrowserRouter나 HashRouter만 단독으로 사용한다면 데이터 관련 작업을 다른 컴포넌트에서 처리해야하는 불편함이 존재함

---

## 5. 기본 사용법

### (1) `<BrowserRouter>`

애플리케이션에서 라우팅을 관리하는 **최상위** 컴포넌트

### (2) `<Routes>`

여러개의 `<Route>`를 감싸고 현재 URL과 일치하는 `Route`를 찾아 렌더링하는 컴포넌트

### (3) `<Route>`

`path`를 통해 지정한 URL 경로에 따라 렌더링할 컴포넌트를 정함

```tsx
export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/posts" element={<PostListPage />} />
        <Route path="/posts/:postId" element={<PostDetailPage />} />
        <Route path="/posts/create" element={<PostCreatePage />} />
        <Route path="/posts/:postId/update" element={<PostUpdatePage />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/signup" element={<SignupPage />} />
        <Route path="/mypage" element={<MyInfoPage />} />
        <Route path="*" element={<h1>페이지를 찾을수 없습니다</h1>} />
      </Routes>
    </BrowserRouter>
  )
}
```

- `<BrowserRouter>`는 내부에서 `<Routes>`를 사용해 여러개의 `<Route>`를 관리한다
- `/` 경로로 접근하면 `<HomePage>` 컴포넌트가 렌더링 되고 `/posts` 경로로 접근하면 `<PostListPage>` 컴포넌트가 렌더링된다.

### (4) `<Link>`

페이지 간 이동을 위한 컴포넌트

```tsx
<Link to={`/posts/${post.id}`}>
  {post.title} [{post.commentCount}]
</Link>
```

- `to` 속성에 이동할 경로를 지정할 수 있다.
- 사용자가 직접 클릭해서 페이지를 이동할때 적합하다.

### (5) `useNavigate`

`Link`와 마찬가지로 페이지 이동을 하게 하는 함수

```tsx
import { useNavigate } from 'react-router'

export default function LoginPage() {
  const navigate = useNavigate()

  return (
    <button onClick={() => navigate('/')}>
      로그인
    </button>
  )
}
```
- 로그인 성공 후 홈 페이지로 이동
- `Link`가 일반적인 페이지 이동에 주로 사용된다면 `useNavigate`는 **로그인, 게시글 등록, 삭제** 등 특정 작업이 수행된 후 다른 페이지로 이동할 때 주로 쓰인다.
