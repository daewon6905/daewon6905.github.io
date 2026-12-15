# Daewon.log

정대원의 공부 기록 블로그 — <https://daewon6905.github.io>

[Jekyll](https://jekyllrb.com) + [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 테마로 만들었고, `main` 브랜치에 push 하면 GitHub Actions가 자동으로 빌드·배포합니다.

## 글 쓰기

`_posts/YYYY-MM-DD-제목.md` 파일을 만들고 push.

```markdown
---
title: 글 제목
date: 2026-12-15 10:00:00 +0900
categories: [대분류, 소분류]
tags: [tag1, tag2]
---
```

## 로컬 미리보기 (Docker)

```bash
docker run --rm -it -p 4000:4000 -v "$PWD:/srv/jekyll" -w /srv/jekyll ruby:3.4 \
  bash -c "bundle install && bundle exec jekyll s -H 0.0.0.0 -l"
```

→ <http://localhost:4000>
