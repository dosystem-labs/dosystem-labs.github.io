---
title: 'React Query 캐시와 queryKey 설계, 상태관리'
description: 'React Query 캐시가 데이터를 저장하고 다시 불러오는 방식, 게시판에서 queryKey를 나눈 기준, 데이터를 바꾼 뒤 캐시를 맞추는 방법을 정리하고, 이 구조가 상태관리와 어떻게 이어지는지 설명합니다.'
pubDate: '2026-12-11'
category: 'study'
tags: ['React', 'React Query', 'TanStack Query', '캐시', '상태관리', '6주 차']
author: 'hyunmin-choo'
draft: false
---

6주 차에는 5주 차에 만든 정적 화면을 1개월 차 게시판 API와 연결했습니다. 서버에서 받아 오는 데이터는 모두 React Query(TanStack Query v5)로 불러왔고, 이 과정에서 React Query 캐시가 어떤 개념인지 먼저 정리하고, 게시판에서 키를 나눈 기준과 구조, 그리고 이 구조가 상태관리와 어떻게 이어지는지 설명합니다.

## 게시판 화면의 상태

화면을 만들다 보면 여러 종류의 값을 들고 있게 됩니다. 게시판에 있는 값을 모아 보면 네 종류로 나뉩니다.

| 종류 | 게시판 예 | 특징 |
|---|---|---|
| 서버 상태 | 게시글 목록·상세, 댓글, 내 정보 | 원본은 서버에 있고, 화면은 그 복사본을 보여 줌 |
| 주소 상태 | 현재 페이지, 검색 조건 | 새로고침하거나 링크를 공유해도 유지돼야 함 |
| 화면 상태 | 입력칸 값, 댓글 수정 중 여부 | 그 컴포넌트만 알면 됨 |
| 전역 상태 | 로그인한 사용자 | 여러 화면이 같이 씀 |

이 중 서버 상태가 가장 많습니다. 서버 상태는 다른 상태와 성격이 다릅니다. 내가 가진 값이 언제든 오래된 값이 될 수 있고(다른 사람이 글을 쓰면 목록이 바뀜), 같은 데이터를 여러 화면이 동시에 쓰며, 불러오는 동안의 로딩과 실패도 처리해야 합니다. 이걸 `useState`와 `useEffect`로 직접 관리하면 화면마다 로딩·에러·다시 불러오기 코드를 반복하게 됩니다. React Query는 이 서버 상태를 대신 관리해 주는 라이브러리이고, 그 중심에 캐시가 있습니다.

## React Query 캐시

### 캐시는 queryKey를 이름으로 한 저장소

앱 맨 위에서 만드는 `QueryClient` 안에 캐시가 하나 있습니다. 캐시는 **queryKey를 이름으로 서버 응답을 저장해 두는 곳**입니다.

```tsx
// app/providers.tsx
const [queryClient] = useState(
  () => new QueryClient({ defaultOptions: { queries: { retry: shouldRetry } } }),
)
return <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
```

컴포넌트에서 `useQuery`를 부르는 것은 "이 이름의 데이터를 쓰겠다"고 캐시에 등록(구독)하는 것입니다.

```ts
useQuery({ queryKey: ['posts', 'latest'], queryFn: fetchLatestPosts })
```

1. 캐시에서 `['posts', 'latest']`를 찾습니다.
2. 없으면 `queryFn`을 실행해 서버에 요청하고, 응답을 그 이름으로 저장합니다.
3. 있으면 저장된 값을 바로 돌려줍니다. 화면에 "불러오는 중"이 뜨지 않습니다.

같은 키를 쓰는 컴포넌트 여러 개가 동시에 화면에 나타나면 요청은 한 번만 나가고, 모두 같은 데이터를 봅니다. 데이터가 바뀌면 그 키를 구독하는 컴포넌트가 함께 다시 그려집니다.

### 저장된 데이터의 상태

캐시에 저장된 데이터는 두 가지 기준으로 상태가 나뉩니다.

| 기준 | 상태 | 뜻 |
|---|---|---|
| 신선한가 | fresh / stale | `staleTime` 동안은 fresh, 지나면 stale(오래됨). **기본값은 0**이라 받자마자 stale |
| 쓰이고 있나 | active / inactive | 지금 화면의 컴포넌트가 구독 중이면 active, 아무도 안 쓰면 inactive |

![이미지](../images/react-cache/react-query-cache-dark.svg)

- inactive가 된 데이터는 바로 지워지지 않고 `gcTime`(기본 5분) 동안 남아 있다가 삭제됩니다. 그래서 다른 화면에 갔다가 금방 돌아오면 저장된 데이터를 바로 보여 줄 수 있습니다.
- stale한 데이터는 다음 경우에 뒤에서 조용히 다시 요청합니다. 다시 받는 동안에도 화면은 저장된 값을 그대로 보여 줍니다.
  - 그 데이터를 쓰는 컴포넌트가 새로 화면에 나타날 때 (`refetchOnMount`)
  - 브라우저 창에 다시 포커스가 돌아올 때 (`refetchOnWindowFocus`)
  - 네트워크가 다시 연결될 때 (`refetchOnReconnect`)
- 요청이 실패하면 기본으로 3번 더 시도합니다. 게시판에서는 4xx(없는 글, 권한 없음)는 다시 요청해도 결과가 같아서, 서버 오류(5xx)와 연결 실패만 1번 다시 시도하도록 바꿨습니다(`shouldRetry`).

정리하면 React Query는 "일단 저장된 값을 보여 주고, 오래됐으면 뒤에서 새로 받아 바꿔 준다"는 방식으로 동작합니다.

### queryKey 규칙

queryKey는 배열입니다. 캐시에서 데이터를 찾을 때 이 배열을 비교하므로, 키를 정하는 규칙이 곧 데이터를 나누는 규칙이 됩니다.

1. **내용이 같으면 같은 데이터입니다.** 배열 안의 객체는 속성 순서와 상관없이 비교하므로 `{ page: 1, keyword: 'a' }`와 `{ keyword: 'a', page: 1 }`은 같은 키입니다.
2. **`queryFn`이 쓰는 값은 모두 키에 넣습니다.** 1페이지와 2페이지를 같은 키로 부르면 같은 칸에 저장돼 데이터가 섞입니다. 키에 넣은 값이 바뀌면 다른 데이터로 보고 새로 불러옵니다. `useEffect`의 의존성 배열과 같은 역할입니다.
3. **앞부분이 같으면 한 번에 고를 수 있습니다.** `['posts']`로 고르면 `['posts', ...]`로 시작하는 키가 모두 해당됩니다. 폴더 경로처럼 앞에서부터 좁혀 가는 구조라, 키를 계층으로 나눠 두면 원하는 범위만 골라 다시 불러올 수 있습니다.

## 게시판의 queryKey 구조

게시판에서 쓰는 키를 모으면 이렇습니다.

```
['posts']
 ├─ ['posts', 'page', { page, searchType, keyword }]   목록, 검색
 ├─ ['posts', 'latest']                                메인 최신 5개
 ├─ ['posts', 'popular']                               메인 인기 5개
 └─ ['posts', 'detail', postId]                        상세
['comments', postId]                                   글마다 댓글 목록
['me']                                                 내 정보
```

키는 화면마다 직접 쓰지 않고 기능별 `hooks.ts`에 모았습니다.

```ts
// features/post/hooks.ts
export const postKeys = {
  page: (params: PostPageParams) => ['posts', 'page', params] as const,
  latest: ['posts', 'latest'] as const,
  popular: ['posts', 'popular'] as const,
  detail: (postId: number) => ['posts', 'detail', postId] as const,
}

// features/comment/hooks.ts
export const commentKeys = {
  list: (postId: number) => ['comments', postId] as const,
}
```

### 나눈 기준

**1. 목록과 검색 조건은 키 하나에 객체로 넣었습니다.**
`fetchPostPage`가 쓰는 값(page, searchType, keyword)을 모두 키에 넣어서, 페이지와 검색 조건마다 따로 저장됩니다. 2페이지를 봤다가 1페이지로 돌아오면 저장된 1페이지를 바로 보여 주고, 뒤에서 새로 받아 바꿉니다.

**2. 목록류와 상세를 나눴습니다.**
둘은 바뀌는 계기가 다릅니다. 목록, 최신, 인기는 글이 하나라도 생기거나 지워지면 바뀌지만, 상세는 그 글이 바뀔 때만 바뀝니다. 같은 `['posts']` 아래에 두되 `'page'`, `'latest'`, `'popular'`, `'detail'`로 나눠 두면, 글을 쓴 뒤에는 목록류만, 글을 고친 뒤에는 목록류와 그 글의 상세만 골라 다시 불러올 수 있습니다. 또 상세 조회 API는 조회수 증가 처리를 함께 하기 때문에, 상세는 꼭 필요할 때만 다시 요청하도록 따로 다루고 싶었습니다. 그래서 상세 쿼리에는 `refetchOnWindowFocus: false`를 설정해, 다른 탭에 다녀오는 것만으로 다시 요청이 가서 조회수가 올라가는 일이 없게 했습니다.

**3. 댓글은 글 id로 나눴습니다.**
3번 글에 댓글을 달아도 다른 글의 댓글 캐시는 그대로 둡니다. 댓글 수정·삭제 API 주소에는 댓글 id만 있지만(`/comments/{commentId}`), 다시 불러올 키가 `['comments', postId]`라서 댓글 훅은 글 id를 받습니다.

**4. 내 정보는 키 하나입니다.**
`['me']`는 한 사람의 정보라 더 나눌 것이 없습니다. 마이페이지에서 닉네임을 바꾸면 이 키만 다시 불러옵니다.

## 데이터를 바꾼 뒤 캐시 맞추기

글을 쓰거나 지우면 서버 데이터가 바뀌므로, 캐시에 저장된 복사본도 맞춰야 합니다. React Query에는 세 가지 방법이 있습니다.

| 방법 | 하는 일 | 요청 |
|---|---|---|
| `invalidateQueries` | 고른 데이터를 stale로 표시. active면 바로 다시 받고, inactive면 다음에 화면에 나타날 때 받음 | 나감 |
| `setQueryData` | 저장된 값을 직접 고침 | 안 나감 |
| `removeQueries` | 저장된 값을 지움 | 안 나감 |

기본은 `invalidateQueries`입니다. 서버가 실제로 어떻게 바뀌었는지 프론트가 추측하지 않고 다시 받아 오면 되기 때문입니다. 게시판에서는 작업마다 이렇게 처리했습니다.

| 작업 | 처리 |
|---|---|
| 글 작성 | 목록류 3개(`page`, `latest`, `popular`) 무효화 |
| 글 수정 | 목록류 + 그 글의 `detail` 무효화 |
| 글 삭제 | 그 글의 `detail`은 `removeQueries`로 지우고 목록류 무효화 |
| 노출/비노출 변경 | `detail`은 `setQueryData`로 `visible` 값만 뒤집고 목록류 무효화 |
| 댓글 작성·수정·삭제 | `['comments', postId]` 무효화 |
| 닉네임 변경 | `['me']` 무효화 |

목록류 3개를 무효화하는 코드는 여러 작업이 같이 쓰므로 훅 하나로 묶었습니다. `['posts', 'page']`로 고르면 앞부분이 같은 모든 페이지·검색 결과가 한 번에 해당됩니다.

```ts
// features/post/hooks.ts
export function useInvalidatePostLists() {
  const queryClient = useQueryClient()

  return () =>
    Promise.all([
      queryClient.invalidateQueries({ queryKey: ['posts', 'page'] }),
      queryClient.invalidateQueries({ queryKey: postKeys.latest }),
      queryClient.invalidateQueries({ queryKey: postKeys.popular }),
    ])
}
```

`removeQueries`와 `setQueryData`는 이유가 있을 때만 썼습니다.

- **삭제:** 지운 글의 상세를 무효화하면, 화면에 남아 있는 동안 다시 요청해서 404가 납니다. 이미 없는 데이터라 다시 받지 않고 지웁니다. 이때 상세 화면이 아직 떠 있는 상태에서 지우면 `useQuery`가 빈 캐시에 쿼리를 새로 만들어 다시 요청할 수 있으므로, 목록으로 먼저 이동한 뒤 지웁니다.
- **노출 변경:** 바뀌는 값이 `visible` 하나뿐이고 결과가 확실해서, 상세를 다시 요청하지 않고 저장된 값만 고칩니다. 상세 조회 API는 조회수도 올리기 때문에, 다시 요청하지 않는 편이 맞습니다. 이때 기존 객체를 고치지 않고 새 객체를 돌려줘야 바뀐 것으로 인식됩니다. 또 상세가 캐시에 없으면 `post`가 `undefined`이므로, 그때는 그대로 돌려줘서 캐시를 건드리지 않습니다.

```ts
queryClient.setQueryData<PostDetail>(postKeys.detail(postId), (post) =>
  post ? { ...post, visible: !post.visible } : post,
)
```

댓글은 작성·수정·삭제 모두 그 글의 댓글 목록 하나만 다시 받으면 돼서 무효화 함수 하나로 처리했습니다. 댓글을 달면 목록의 댓글 수 `[n]`도 바뀌어야 하지만, 목록 데이터는 `staleTime`이 0이라 목록 화면으로 돌아가는 순간 다시 받아 오므로 따로 무효화하지 않았습니다.
## 상태관리와의 연결

처음에 나눈 네 종류의 상태를 게시판에서 어떻게 관리했는지 이어서 보면 이렇습니다.

| 종류 | 관리 방법 |
|---|---|
| 서버 상태 | React Query 캐시 (`useQuery`, `useMutation`) |
| 주소 상태 | React Router의 `useSearchParams` |
| 화면 상태 | 각 컴포넌트의 `useState` |
| 전역 상태 | 로그인 정보 하나 → Context (7주 차) |

### 주소 → queryKey → 캐시

목록 화면에서는 주소 상태와 서버 상태가 queryKey로 이어집니다. 현재 페이지와 검색 조건을 `useState`가 아니라 주소(`?page=2&searchType=TITLE&keyword=spring`)에 두고, 주소에서 읽은 값을 그대로 queryKey에 넣었습니다.

```tsx
// pages/PostListPage.tsx
const [searchParams, setSearchParams] = useSearchParams()
const page = Math.max(1, Number(searchParams.get('page')) || 1)
const searchType = toSearchType(searchParams.get('searchType'))
const keyword = searchParams.get('keyword') ?? ''

const { data, isPending, isError, error } = usePostPage({
  page,
  ...(keyword && { searchType, keyword }), //검색어 있을 때만 검색조건 보냄
})
```

```
페이지 버튼 클릭 → 주소 변경(?page=2) → page 값 변경 → queryKey 변경
→ 캐시에 있으면 바로 표시, 없으면 요청 → 화면 갱신
```

페이지를 바꾸는 코드는 주소를 바꾸는 것뿐이고, 데이터를 다시 불러오는 일은 키가 바뀐 것을 보고 React Query가 합니다. 그래서 목록 화면에는 목록 데이터를 담는 `useState`도, 불러오기를 위한 `useEffect`도 없습니다. 실제로 게시판 프론트 코드 전체에 `useEffect`는 하나도 없습니다. 주소에 두었기 때문에 새로고침하거나 뒤로 가기를 해도, 링크를 공유해도 같은 목록이 보입니다.

### 남는 전역 상태

입력칸 값이나 댓글 수정 중 여부처럼 그 화면에서만 쓰는 값은 `useState`로 충분합니다. 그러면 여러 화면이 같이 써야 하는 전역 상태로는 로그인한 사용자 하나만 남습니다. 서버 데이터를 React Query 캐시가 들고 있으니, 전역으로 따로 들고 있을 값이 거의 없습니다. 로그인 정보도 7주 차에 세션을 붙이면 내 정보 API(`['me']`)로 받아 오는 값이라, 결국 서버 상태와 캐시를 바탕으로 만들게 됩니다.

## 정리

- React Query 캐시는 queryKey를 이름으로 서버 응답을 저장하고, 저장된 값을 먼저 보여 준 뒤 오래됐으면 뒤에서 새로 받아 바꿉니다.
- queryKey에는 `queryFn`이 쓰는 값을 모두 넣고, 앞부분이 같으면 한 번에 고를 수 있다는 점을 이용해 계층으로 나눴습니다.
- 게시판에서는 바뀌는 계기를 기준으로 목록류와 상세, 글별 댓글, 내 정보를 나눴고, 데이터를 바꾼 뒤에는 그 범위만 다시 불러옵니다.
- 서버 상태는 React Query, 주소 상태는 `useSearchParams`, 화면 상태는 `useState`에 두면 전역 상태는 로그인 정보 하나만 남습니다. 주소에서 읽은 값을 queryKey에 넣으면 주소 상태와 서버 상태가 이어집니다.
