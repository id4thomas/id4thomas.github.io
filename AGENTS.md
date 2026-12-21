# 홈페이지 수정 가이드

GitHub Pages가 `master` 브랜치를 Jekyll로 자동 빌드해 https://id4thomas.github.io 에 배포한다. 별도 빌드 스크립트나 커밋할 빌드 결과물은 없다.

## 구조

| 경로 | 역할 |
| --- | --- |
| `home/index.md` | Home 탭 (`/`): 프로필, 타임라인, Skillset, Tech Stack |
| `experience/index.md` | Experience 탭 (`/experience/`): 회사별 프로젝트 |
| `publications/index.md` | Publications 탭 (`/publications/`): 논문 목록 |
| `_layouts/` | 탭별 HTML 템플릿. 공통 헤더는 `default.html` |
| `assets/style.css` | 전체 스타일 |
| `_config.yml` | 사이트 제목, 상단 탭 목록 (`nav`) |
| `figs/` | 이미지 |

**내용만 바꿀 때는 세 개의 `index.md`만 수정한다.** 내용은 모두 파일 위쪽 `---` 사이의 YAML에 있고, 화면에는 적힌 순서대로 나온다. 최신 항목을 위에 둔다.

## 항목 추가

경력/학력: `home/index.md`의 `timeline`. `subtitle`, `url`, `notes`는 생략 가능.

```yaml
  - title: 회사 또는 학교
    subtitle: 소속, 직책
    period: 2027.01 ~ 재직중
    url: https://example.com
    notes:
      - "추가 설명. [링크](https://example.com) 가능"
```

새 회사의 프로젝트: `experience/index.md`의 `companies` 맨 위. `role`, 그룹의 `url`은 생략 가능.

```yaml
  - name: 현대오토에버
    role: 직책
    period: 2027.01 ~ 재직중
    groups:
      - name: 서비스 이름
        url: https://example.com
        projects:
          - name: 프로젝트 이름
            period: 2027.01 ~ 2027.03
            description: 한 줄 설명
```

기존 회사의 프로젝트는 해당 그룹의 `projects`에 추가한다.

논문: `publications/index.md`의 해당 `papers`. `note`, `links`는 생략 가능. 제목은 `links`의 첫 번째 링크로 연결되므로 논문 링크를 먼저 쓴다.

```yaml
      - title: 논문 제목
        venue: 학회 2027
        authors: "**Youngrok Song**, Co Author"
        links:
          - { label: Paper, url: "https://example.com" }
          - { label: Code, url: "https://github.com/..." }
```

## 규칙

- Experience의 프로젝트는 이름, 기간, 한 줄 설명만 적는다. 세부 내용은 이력서에 둔다.
- 회사 정보(기간, 직책)는 Home과 Experience 양쪽에 있으므로 함께 수정한다.
- 기간은 `YYYY.MM ~ YYYY.MM`, 진행 중이면 `YYYY.MM ~ 재직중`으로 쓴다.
- 값이 `[`, `*`, `{`로 시작하거나 `: `, ` #`을 포함하면 큰따옴표로 감싼다. 큰따옴표 안에서 `*` 문자 자체는 `\\*`로 쓴다.
- YAML 문법 오류가 있으면 빌드가 실패하고 기존 사이트가 그대로 유지된다. push 후 반영이 안 되면 GitHub의 Actions 탭을 확인한다.
- 탭을 추가하려면 `새탭/index.md`(`layout`, `title`, `permalink` 지정)와 `_layouts/`의 템플릿을 만들고 `_config.yml`의 `nav`에 등록한다.

## 로컬 미리보기

Docker만 있으면 된다. 실행 후 http://localhost:4000 접속.

```bash
docker run --rm -it -p 4000:4000 -v "$PWD":/src:ro -w /src ruby:3.3 sh -c \
  "gem install -N github-pages && jekyll serve -H 0.0.0.0 -d /tmp/site"
```
