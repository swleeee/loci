# Loci

Loci는 개발 아티클과 기술 문서를 AI로 요약하고, 구조화된 학습 노트로 저장하는 개인 지식 아카이브입니다.

읽고 지나간 글을 다시 찾기 쉬운 지식 자산으로 남기는 것이 목표입니다. URL을 입력하면 본문을 추출하고, AI가 핵심 개념과 실무 적용 포인트를 정리한 뒤, 관리자가 검토해 개인 노트 또는 공개 글로 저장합니다.

## 주요 기능

- URL 기반 웹 문서 본문 추출
- AI 기반 구조화 요약
- 요약 결과 수정과 저장
- 글의 `private` / `published` 공개 상태 관리
- 공개 글 목록과 상세 페이지
- 태그별 글 목록
- 검색
- Markdown export
- JSON backup export
- AI 사용량 로그
- 하루 AI 호출 제한
- 동일 URL 중복 요약 방지

## 사용자와 권한

Loci는 관리자 1명을 기준으로 설계된 개인용 서비스입니다.

관리자는 URL 입력, AI 요약 생성, 글 작성/수정/삭제, 공개 상태 변경, 태그 관리, 백업 export를 할 수 있습니다.

일반 사용자는 `published` 상태의 글만 볼 수 있습니다. 공개 화면에는 AI 요약 기능이 노출되지 않습니다.

## 요약 결과 구조

AI 요약은 단순한 한 문단 요약이 아니라 학습 노트로 저장할 수 있는 형태로 생성됩니다.

```md
# 제목

## 한 줄 요약

## 핵심 개념

## 중요한 이유

## 실무 적용 포인트

## 주의할 점

## 복습 질문

## 내 메모

## 원문 링크
```

## 기술 스택

- Next.js
- TypeScript
- React
- Tailwind CSS
- Supabase Auth
- Supabase PostgreSQL
- Supabase Row Level Security
- Vercel AI SDK
- OpenAI API
- Vercel

## 프로젝트 구조

```txt
/
/notes
/notes/[slug]
/tags/[tag]
/admin
/admin/new
/admin/notes
/admin/notes/[id]
/admin/backups
/api/admin/summarize
/api/admin/extract
/api/admin/export/markdown
/api/admin/export/json
```

## 환경변수

```txt
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
OPENAI_API_KEY=
ADMIN_EMAILS=
```
