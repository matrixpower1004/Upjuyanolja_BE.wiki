## 1. Discusstion

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/3ef8dbd9-414c-4cf5-813d-32ecb943cc67/09caaac6-b058-425c-93bc-cc1c4f00ba13/Untitled.png)

⇒ 사용하지 않기로 함. 노션 회의록과 깃허브 프로젝트로 진행상황 공유할 예정

## 2. Project

- 주 단위 1차 2차 3차 sprint로 진행하도록 한다.
- Issue나 PR 시 해당 sprint 프로젝트를 등록한다.

## 3. Issue

### ① feature

```markdown
issue: OO 개발

## 🛠️OO을 개발한다. 

### 💬Description
> 설명을 입력하세요.

### 📜Todo
- [ ] 개발내용1
- [ ] 개발내용2

### 🫱🏻‍🫲🏻ETC
기타사항
```

### ② bug

```markdown
issue: OO 버그 해결

## 🐞OO 버그가 발생했다. 

### 💬Description
> 설명을 작성하세요.

### 📜Todo
- [ ] 개발내용1
- [ ] 개발내용2

### 🫱🏻‍🫲🏻ETC
기타사항
```

## 4. Commit

### ① Form

```markdown
git commit -m "${이슈번호} ${커밋종류}: ${커밋제목}

- ${커밋내용1}
- ${커밋내용2}"
```

### ② ETC.

```powershell
git commit -m "#1 feat: OO 기능 구현

- OO 생성
- OO 구현"
```

## 5. Pull Request

### ① Form

```markdown
feat: OO 개발

### 💡Motivation
- 동기를 작성하세요.

### 📌Changes
- 변경된 점을 설명하세요.

### 🫱🏻‍🫲🏻To Reviewers
- 하고 싶은 말이 있다면 적어주세요.
```

## 6. Flow

1. Pull Request 등록
2. CI: Build & Test 검사 (통과 실패 시 Merge ❌)
3. 코드 리뷰
4. 개선
5. 2명 이상 Approve (승인 2명 미만일 시 Merge ❌)
6. Merge