---
title: '커스텀 훅(Custom Hook) 정리'
description: 'React 커스텀 훅의 개념과 React Query를 활용한 구현 및 문제 해결 사례를 정리해봤습니다.'
pubDate: '2026-12-11'
category: 'study'
tags: ['React', 'Custom Hook', 'React Query']
author: 'hogyun-lee'
draft: false
---

## 1. Hook이란?

함수형 컴포넌트에서 **상태 관리(state), 생명주기(Life Cycle) 등 React의 다양한 기능**을 사용할 수 있게 해주는 함수이다.

---

## 2. 대표적인 Hook

| Hook | 제공 | 역할 |
|---|---|---|
| `useState()` | React | 상태 관리 |
| `useEffect()` | React | 렌더링 이후 특정 작업 수행 |
| `useParams()` | React Router | URL 경로 파라미터 추출 |
| `useNavigate()` | React Router | 페이지 이동 |
| `useQuery()` | React Query | 서버 데이터 조회 및 관리 |
| `useMutation()` | React Query | 서버 데이터 생성/수정/삭제 및 관리 |
| `useQueryClient()` | React Query | QueryClient 객체를 가져와 캐시 관리 |

---

## 3. Hook의 사용 규칙

- 함수명은 use로 시작
- if문, 반복문, 중첩 함수 내부에서 호출 X
- 조건부 return(early return)보다 위에서 호출
- React 함수형 컴포넌트/커스텀 훅 내부에서만 호출

### 잘못된 위치에서 호출

```tsx
export default function PostDetailPage() {
  const { data: post } = useGetPostDetail(Number(postId), memberId)

  // early return
  if (post === null || post === undefined) {
    return null
  }

  // 조건부 return 보다 아래에서 호출
  const navigate = useNavigate()
}
```

React는 훅의 호출 순서를 기준으로 각 훅의 내부 데이터를 구분하고 관리하기 때문에 렌더링할 때마다 훅이 똑같은 순서와 개수로 호출되어야 한다.

하지만 위와 같이 조건부 return문 이후에 Hook을 호출하면 호출되는 훅의 개수가 달라질 수 있기에 실제 런타임에서 **Rendered more hooks than during the previous render**와 같은 오류가 발생할 수 있다.

이러한 문제를 사전에 막기 위해 ESLint에서도 훅의 사용 규칙을 검사하며, 규칙 위반 시 다음과 같은 오류가 발생한다.

![](../images/leehk-week06/image1.png)

### 올바른 위치에서 호출

```tsx
export default function PostDetailPage() {
  const { data: post } = useGetPostDetail(Number(postId), memberId)
  
  // 조건부 return 보다 위에서 호출
  const navigate = useNavigate()
  
  // early return
  if (post === null || post === undefined) {
    return null
  }
}
```

---

## 4. 커스텀 훅의 개념과 사용하는 이유

커스텀 훅이란 기존 훅을 이용하여 개발자가 직접 구현한 훅으로, **여러 컴포넌트에서 반복해서 사용되는 로직들을 분리하고 재사용**하기 위해 사용한다.

### `usePost.ts` 내부에 정의한 게시글 상세 조회 커스텀 훅

```tsx
export function useGetPostDetail(postId: number, memberId?: number) {
  return useQuery({
    queryKey: ['posts', 'detail', postId, memberId],
    queryFn: () => getPostDetail(postId, memberId),
    enabled: !Number.isNaN(postId),
  })
}
```

이와 같이 `usePost.ts` 내부에 커스텀 훅을 구현하여 여러 컴포넌트에서 재사용할 수 있다. 

### `PostDetailPage` 컴포넌트에서 `useGetPostDetail` 커스텀 훅 사용

```tsx
export default function PostDetailPage() {
  // 1. useParams()를 이용해 현재 URL의 경로 파라미터에서 postId 추출
  const { postId } = useParams()

  // 2. 임시 회원 ID
  const memberId = Number(import.meta.env.VITE_TEMP_MEMBER_ID)

  // 3. 게시글 상세 데이터 조회
  const { data: post } = useGetPostDetail(Number(postId), memberId)

  // 4. 댓글 데이터 조회
  const { data: comments = [] } = useGetComments(Number(postId), memberId)

  // 5. 게시글 노출 여부 변경을 위한 mutate 함수 추출
  const { mutate: mutateVisibility } = useUpdatePostVisibility()

  // 6. 게시글 삭제를 위한 mutate 함수 추출
  const { mutate: mutateDelete } = useDeletePost()

  // 7. navigate 훅
  const navigate = useNavigate()

  // 8. 게시글 상세 데이터가 없으면 화면 렌더링 X
  if (post === null || post === undefined) {
    return null
  }

  // 9. 게시글 노출 여부 변경 버튼 클릭 시 api 호출
  function handleVisible() {
    if (post === null || post === undefined) {
      return null
    }

    // 백엔드 Post 엔티티에서 visible 값을 그대로 받으므로 !post.visible로 반전해서 보내야됨
    mutateVisibility({
      request: { visible: !post.visible },
      postId: Number(postId),
      memberId: memberId,
    })
  }

  // 10. 게시글 삭제 버튼 클릭 시 api 호출
  function handleDeletePost() {
    mutateDelete({ postId: Number(postId), memberId }, { onSuccess: () => navigate('/posts') })
  }

  return (
    <div className={styles.container}>
      <PostDetail
        post={post}
        handleVisible={handleVisible}
        memberId={memberId}
        handleDeletePost={handleDeletePost}
      />
      <CommentList comments={comments} />
      <CommentCreate />
    </div>
  )
}
```

현재 게시글 상세 페이지 컴포넌트를 살펴보면 `useGetPostDetail` 외에도 `useGetComments`, `useUpdatePostVisibility`, `useDeletePost` 등의 커스텀 훅을 사용하고 있는 것을 확인할 수 있다.

---

## 5. React Query를 활용한 커스텀 훅 구현

현재 프로젝트에서는 `useQuery()`, `useMutation()`, `useQueryClient()` 등의 훅을 사용하여 커스텀 훅을 구현했다.

### (1) `useQuery`를 사용한 데이터 조회용 커스텀 훅 (`useGetPosts`)

```tsx
export function useGetPosts(page: number = 0, memberId?: number) {
  return useQuery({
    queryKey: ['posts', 'list', page, memberId],
    queryFn: () => getPosts(page, memberId),
  })
}
```

`useGetPosts` 훅을 보면 `queryKey`를 사용해 조회한 데이터를 구별하고 캐시를 관리하기 위한 키를 지정하였고, `queryFn`을 사용해 게시글 조회 api를 호출하는 함수인 `getPosts`를 지정한 것을 확인할 수 있다. 

또한 React Query는 조회한 데이터와 로딩, 성공, 실패 등의 상태를 **별도의 옵션을 지정하지 않아도 자동으로 관리**해 준다.

### (2) `useMutation()`을 사용한 데이터 변경용 커스텀 훅 (`useCreatePost`)

```tsx
export function useCreatePost() {
  return useMutation({
    mutationFn: (params: { request: PostCreateRequest; memberId: number }) =>
      createPost(params.request, params.memberId),
  })
}
```

`useCreatePost` 훅은 `mutationFn`을 사용하여 게시글 작성 api 호출 함수인 `createPost`를 지정한 것을 확인할 수 있다. 

다만, `useMutation()`은 `useQuery()`와는 달리 자동으로 api 호출 함수를 호출하지 않기 때문에 `useCreatePost`를 사용하는 컴포넌트에서 **`mutate()`를 통해 직접 실행**해야 한다.

```tsx
export default function PostCreatePage() {
  // 1. 게시글 입력 값 상태관리
  const [title, setTitle] = useState('')
  const [content, setContent] = useState('')

  // 2. 임시 회원 ID
  const memberId = Number(import.meta.env.VITE_TEMP_MEMBER_ID)

  // 3. 게시글 작성을 위한 mutate 함수 추출
  const { mutate } = useCreatePost()

  // 4. navigate 훅
  const navigate = useNavigate()
  
  // 5. 게시글 작성 버튼 클릭 시 게시글 등록 api 호출 후 페이지 이동하는 함수
  function handleCreatePost() {
    mutate(
      { request: { title: title, content: content }, memberId: memberId },
      { onSuccess: () => navigate('/posts') },
    )
  }

  return (
    <div className={styles.container}>
      <PostForm
        pageTitle="게시글 작성"
        title={title}
        setTitle={setTitle}
        content={content}
        setContent={setContent}
        handleSubmitPost={handleCreatePost}
        pageButton="등록"
      />
    </div>
  )
}
```

코드를 보면 `PostCreatePage` 컴포넌트에서 `handleCreatePost`를 통해 `mutate`를 직접 호출하는 것을 확인할 수 있다.

### (3) `useQueryClient()`을 사용한 캐시 관리용 커스텀 훅 (`useUpdatePost`)

```tsx
export function useUpdatePost() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (params: { request: PostUpdateRequest; postId: number; memberId: number }) =>
      updatePost(params.request, params.postId, params.memberId),

    // 게시글 수정 성공 시 캐시 데이터 갱신
    onSuccess: async (data, variables) => {
      // 1. 게시글 상세 데이터 캐시 직접 업데이트 (기존에는 staleTime에만 의존해서 5분이 지나기 전까지는 과거의 캐시 데이터를 그대로 갖다써서 자동 갱신이 안됐음)
      queryClient.setQueryData<PostDetailResponse>(
        ['posts', 'detail', variables.postId, variables.memberId],
        (oldPost) => {
        // 기존 캐시 데이터 없으면 그대로 반환
        if (oldPost === null || oldPost === undefined) {
            return oldPost
        }

        // 기존 게시글 객체 복사 및 수정된 데이터 반영
        return {
            ...oldPost,
            title: data.title,
            content: data.content,
            updatedAt: data.updatedAt,
          }
        },
      )

      // 2. 게시글 목록 및 최신/인기 게시글 캐시를 무효화하여 최신 데이터 재조회
      await queryClient.invalidateQueries({
        queryKey: ['posts', 'list'],
      })

      // 3. 게시글 검색 캐시를 무효화하여 최신 데이터 재조회
      await queryClient.invalidateQueries({
        queryKey: ['posts', 'search'],
      })
    },
  })
}
```

`useQueryClient()`는 `QueryClient`를 가져오는 훅으로, 직접 캐시 데이터를 변경하거나 무효화 하는 등의 조작을 할 수 있다.

`useUpdatePost`에서는 `useQueryClient` 훅을 통해 게시글 수정 시 기존 캐시 데이터를 갱신하는 로직을 구현했다.

| 메서드 | 역할 |
|---|---|
| `setQueryData()` | 지정한 Query Key의 캐시 데이터를 직접 변경 |
| `invalidateQueries()` | 해당 Query Key와 일치하는 캐시를 무효화하여 전체 데이터를 재조회할 수 있도록 처리 |

게시글 상세 데이터는 변경된 값(title, content, updatedAt)만 반영하면 되고, 게시글 상세 화면으로 리다이렉트시 조회수가 증가하면 안되므로 setQueryData()를 사용하여 직접 갱신하였다. 

반면 게시글 목록 및 검색 결과는 title 뿐만 아니라 검색 조건, 정렬 순서, 페이지네이션 등도 함께 고려해야 하므로 캐시 데이터를 직접 갱신하는 대신 invalidateQueries()를 사용하여 전체 최신 데이터를 다시 조회하도록 구현하였다.

---

## 6. 커스텀 훅을 활용한 문제 해결 사례

개발을 진행하던 도중 여러 문제가 발생하였지만 반복되는 코드를 커스텀 훅으로 분리하여 더 빠르게 해결할 수 있었다.

React Query는 기본 설정에서 브라우저 탭으로 다시 돌아왔을 때 **캐시 데이터가 오래된 상태(stale)라면** api가 재호출 되면서 자동으로 재조회를 수행한다. 

이로인해 다른 브라우저 탭으로 이동했다가 게시글 상세 페이지로 돌아오면 **게시글 조회수가 끊임없이 증가**하는 문제가 발생했다.

### 기존 코드

```tsx
export function useGetPostDetail(
  postId: number,
  memberId?: number
) {
  return useQuery({
    queryKey: ['posts', 'detail', postId, memberId],
    queryFn: () => getPostDetail(postId, memberId),
    enabled: !Number.isNaN(postId),
  })
}
```

### 개선된 코드

```tsx
export function useGetPostDetail(
  postId: number,
  memberId?: number
) {
  return useQuery({
    queryKey: ['posts', 'detail', postId, memberId],
    queryFn: () => getPostDetail(postId, memberId),
    enabled: !Number.isNaN(postId),
    staleTime: 1000 * 60 * 5,
    refetchOnWindowFocus: false,
  })
}
```

이를 해결하기 위해 `useGetPostDetail`의 `useQuery` 훅 내부에 `staleTime` 옵션과 `refetchOnWindowFocus`를 통해 돌아왔을 때 자동으로 재조회 되지 못하도록 개선했다.

- staleTime: 캐시를 5분 동안 최신 상태로 둬서 5분 내에 게시글 상세 페이지에 다시 접속하더라도 자동으로 재조회하지 않도록 설정
- refetchOnWindowFocus: false로 설정하여 다른 브라우저 탭으로 갔다가 돌아왔을때 자동으로 재조회하지 않도록 설정

만약 staleTime만 사용한다면 5분 이내에는 브라우저 탭으로 돌아오거나, 게시글 상세 페이지에 재접속 시 조회수가 증가하는것은 막을 수 있지만 5분 이후 접속시엔 조회수가 증가하게된다.

따라서 refetchOnWindowFocus 옵션을 추가하여 5분 이후에 브라우저 탭으로 돌아왔을때 조회수가 증가하는 것을 방지했다.

하지만 5분이 지난 뒤 다시 들어오거나 새로고침하면 여전히 조회수가 증가하고 다른 사용자가 수정한 내용도 바로 보이지 않는다는 한계가 있다.

따라서 근본적인 해결을 위해서는 백엔드에서 게시글 상세 조회와 조회수 증가 기능을 분리하고, 동일한 사용자에 대해서는 중복 방지를 구현하는 방법을 고려할 수 있다.

이처럼 커스텀 훅을 사용하면 개발 과정에서 문제가 발생하더라도 문제가 되는 커스텀 훅 하나를 수정함으로써 **이를 사용하는 모든 컴포넌트에 변경 사항을 반영**할 수 있기에 유지보수가 쉬워진다.
