---
title: 블로그를 시작하며
date: 2026-12-15 10:00:00 +0900
categories: [Blog, 공지]
tags: [blog, jekyll]
pin: true
---

공부한 내용을 정리하고 기록하기 위해 블로그를 시작합니다. 🎉

## 이 블로그에 올릴 것들

- **Java / Spring** 공부 정리
- **Database** (MySQL, 쿼리 튜닝, 인덱스 등)
- **Infra** (AWS, Docker, CI/CD)
- 프로젝트를 하며 겪은 문제와 해결 과정
- 알고리즘 문제 풀이

## 글 쓰는 방법 (나중에 보려고 남기는 메모)

`_posts/` 폴더에 `YYYY-MM-DD-제목.md` 형식으로 파일을 만들고 push 하면 자동으로 배포됩니다.

```markdown
---
title: 글 제목
date: 2026-12-15 10:00:00 +0900
categories: [Spring, JPA]     # [대분류, 소분류]
tags: [spring, jpa]           # 태그는 소문자 권장
---

본문 내용...
```

> 이미지는 `assets/img/` 아래에 넣고 `![설명](/assets/img/파일명.png)` 으로 불러오면 됩니다.
{: .prompt-tip }
