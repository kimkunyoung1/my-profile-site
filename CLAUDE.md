# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

단일 파일(`index.html`) 개인 프로필 웹사이트. 빌드 도구, 패키지 매니저, 서버 없이 브라우저에서 바로 실행된다.

## Running the Site

```bash
open index.html          # macOS에서 기본 브라우저로 열기
```

외부 의존성: Tailwind CSS CDN (`https://cdn.tailwindcss.com`) — 인터넷 연결 필요.

## Architecture

모든 코드는 `index.html` 한 파일에 집약되어 있으며 세 레이어로 구성된다:

1. **Tailwind CDN + `tailwind.config`** — 유틸리티 클래스 제공. 커스텀 컬러(`primary: #6366f1`)는 인라인 config에 정의.
2. **인라인 `<style>`** — Tailwind로 표현 불가한 애니메이션(`@keyframes`), 상태 클래스(`.scrolled`, `.open`, `.visible`), 컴포넌트 전환 효과를 담당.
3. **인라인 `<script>`** (파일 최하단) — 세 가지 동작 구현:
   - 타이핑 애니메이션: `typeLoop()` 재귀 타이머, `roles[]` 배열로 역할 순환
   - 스크롤 효과: `IntersectionObserver`로 `.fade-up` 요소에 `.visible` 토글, `window.scroll` 이벤트로 nav `.scrolled` 토글
   - 모바일 메뉴: `#hamburger` 클릭 → `#mobile-menu` 클래스 `.open` 토글 + 햄버거 → X 변환

## Customization Guide

콘텐츠 수정 위치는 `<!-- EDIT: -->` 주석으로 표시되어 있다:

| 항목 | 위치 |
|------|------|
| 이름 | `<title>`, Hero `<h1>`, Nav 로고, Footer |
| 역할 타이핑 목록 | JS `roles[]` 배열 |
| 자기소개 | Hero `<p>` |
| 기술 스택 | Skills 섹션 뱃지 블록 |
| 프로젝트 | Projects 섹션 카드 3개 |
| 이메일/GitHub | Contact 섹션 `href` 및 표시 텍스트 |
| 아바타 | Hero 이모지 `<span>` → `<img>` 교체 |

## Design Tokens

| 역할 | 값 |
|------|----|
| 배경 | `#0f172a` (slate-900) |
| 카드 배경 | `#1e293b` (slate-800) |
| 포인트 그라디언트 | `#6366f1` → `#a855f7` |
| 본문 텍스트 | `#f1f5f9` |
| 보조 텍스트 | `#94a3b8` (slate-400) |
