---
version: alpha
name: co2plant 기술 블로그
description: 기술 글의 제목과 내용을 차분하게 읽고 찾는 한국어 블로그
colors:
  background: "#ffffff"
  surface: "#f4f5f6"
  text: "#131416"
  muted: "#464c53"
  primary: "#256ef4"
  link: "#0b50d0"
typography:
  sans:
    fontFamily: '"Pretendard GOV", "Pretendard Variable", Pretendard, system-ui, sans-serif'
  mono:
    fontFamily: '"co2plant Code", ui-monospace, "SFMono-Regular", Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace'
    fontSize: 1rem
    lineHeight: 1.65
rounded:
  label: 4px
  empty-state: 8px
spacing:
  row: 24px
  metadata: 12px
  tags: 8px
  code-padding: 16px
components:
  post-list:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "{spacing.row}"
  post-title:
    textColor: "{colors.text}"
    size: 19px
  post-title-hover:
    textColor: "{colors.link}"
  post-summary:
    textColor: "{colors.muted}"
    size: 15px
  post-metadata:
    textColor: "{colors.muted}"
    size: 13px
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    rounded: "{rounded.label}"
  code-block:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.mono}"
    rounded: "{rounded.empty-state}"
    padding: "{spacing.code-padding}"
---

# co2plant 기술 블로그 디자인

## Overview

개발자가 제목을 훑고 필요한 글을 읽는 한국어 기술 블로그다. 공개 글 목록은 책의 차례처럼 한 열로 정리한다. 코드 가독성은 편집기와 미리보기·발행 화면에 같은 기준을 적용한다. 관리자 화면의 입력·저장 동작은 유지한다.

색과 글자 값은 `src/app/globals.css`가 원본이다. 이 문서는 적용한 결정과 토큰의 사용처를 기록하며 CSS를 생성하지 않는다. KRDS 원문은 복사하지 않고 `AGENTS.md`에서 지정한 외부 문서를 참조한다.

## Colors

목록은 `bg-gh-bg`, 태그와 빈 상태는 `bg-gh-surface`, 구분선은 `border-gh-border`를 사용한다. 글 제목은 `text-gh-text`, 목록 페이지 제목·설명·날짜·분류는 `text-gh-muted`를 사용해 글 제목에 시선이 먼저 가도록 한다. 링크 hover는 `text-gh-accent-strong`, 포커스는 `--gh-accent`에 연결한다. 새 색 토큰은 추가하지 않았다. 기존 다크 모드 값은 유지한다.

## Typography

`--font-sans`의 기존 한글 글꼴 스택을 사용한다. 페이지 제목은 모바일 `text-heading-m`(24px), 데스크톱 `text-heading-l`(32px)이다. 글 제목은 `text-heading-s`(19px), 안내는 `text-body-m`(17px), 요약은 `text-body-s`(15px), 날짜·분류·태그는 `text-body-xs`(13px)를 사용한다. 제목은 700, 일반 텍스트는 400이며 영문 표기는 원문을 유지한다.

코드 블록과 편집기의 마크다운 코드 영역은 `--font-mono` 고정폭 글꼴, 16px, 줄 간격 1.65, 기본 자간을 사용한다. 인라인 코드는 주변 글자의 0.95배로 표시하되 최소 16px을 유지한다.

구문 강조는 TOAST UI 공식 Prism 플러그인과 게시 글 렌더러가 `src/lib/code-highlighting.ts`의 언어 설정을 공유한다. Java, JavaScript, TypeScript, JSX·TSX, HTML·XML, CSS, JSON, YAML, SQL, Bash, Groovy, Python을 지원한다. 코드 블록의 언어를 지정하면 위지윅·미리보기·발행 화면에 적용되며, 마크다운 원문 편집은 기존 표시를 유지한다. 언어 미지정·미지원 언어는 일반 코드로 표시하고 Mermaid는 기존 다이어그램 렌더링을 따른다. 키워드·숫자는 `--gh-accent-strong`, 문자열은 `--gh-success`, 주석은 `--gh-muted`, 함수·클래스명은 `--gh-text`와 굵기로 구분한다.

코드 웹폰트 `co2plant Code`는 D2Coding ligature 1.4.0 Regular를 웹용으로 나눈 서브셋이며 `public/fonts/co2plant-code/`에서 직접 제공한다. 영문·Latin-1·문장부호·₩·€·화살표·상자 선 파일(약 30KB)은 코드가 있는 화면에서 받고, 자주 쓰는 한글 2,350자(KS X 1001)와 한글 자모·CJK 문장부호·전각 문자 파일(약 276KB)은 그 글자가 있을 때만 받는다(`unicode-range`). 나머지 한글 음절·한자·가나·기타 기호는 스택의 다음 고정폭 글꼴로 표시한다. Bold 파일은 두지 않고 굵은 글자는 브라우저가 Regular를 굵게 합성한다. 서브셋은 OFL의 수정본이라 예약 글꼴 이름 D2Coding을 쓰지 않는다. 만드는 방법과 라이선스는 같은 폴더에 기록한다. 합자는 꺼서 연산자와 기호를 그대로 표시한다. 본문용 Pretendard 설정은 유지한다.

## Layout

기존 `max-w-5xl`과 좌우 16px 여백을 유지한다. 데스크톱(1024px 이상)에서 도구 메뉴를 펼치면 48px을 제외한 공간에 본문을 가운데 배치한다. 기본은 접힌 상태로, 메뉴 공간을 본문에 돌려주고 상단 왼쪽에 32px 크기의 햄버거 버튼만 표시한다. 같은 버튼으로 펼치고 접으며 본문을 덮지 않는다. 메뉴 공간의 너비를 0↔48px로 200ms 동안 선형 전환해 본문이 일정한 속도로 이동하도록 하고, 모션 감소 설정에서는 애니메이션을 끈다. 브라우저 저장소에 펼침·접기 선택을 기억하며, 사용할 수 없으면 현재 방문에서만 유지한다. 기억한 선택은 `<head>`의 짧은 스크립트가 첫 화면을 그리기 전에 `<html data-tools-sidebar="open">`으로 옮기고, 너비와 표시는 CSS의 `tools-open` 변형이 정한다. 그래서 새로고침해도 본문이 옆으로 움직이지 않는다. 좁은 화면에서는 이 선택과 무관하게 도구 메뉴가 헤더 아래 가로줄로 배치되며 본문 공간을 덮지 않는다. 공개 글은 날짜·카테고리, 제목, 요약, 태그 순으로 한 행에 하나씩 표시한다. 행의 위아래 여백은 각각 24px이며 사이에 1px 구분선을 둔다. 요약이 없으면 해당 영역을 만들지 않는다. 공개 글 목록은 최대 768px(`max-w-3xl`) 너비로 가운데 배치한다. 요약은 모든 화면에서 최대 두 줄까지 표시하고 넘치는 부분은 말줄임한다. 긴 제목과 태그는 줄바꿈한다.

공개 글 목록은 `PostCollection`의 `layout="list"`를 사용한다. 포트폴리오 목차는 없애고 `/portfolio`에서 공개 포트폴리오 글로 이동한다. 포트폴리오 글은 하나만 발행할 수 있고(`src/lib/blog-admin.ts`), 갱신은 그 글을 수정해 다시 발행한다. 도구 목차도 없애고 `/tools`에서는 기본 도구인 비밀번호 생성기로 이동한다.

포트폴리오 상세 화면의 상단에는 글 제목만 표시한다. 제목·본문·PDF 뷰어는 최대 `max-w-6xl`의 같은 너비와 왼쪽 선을 공유하며, 제목은 모바일 24px·데스크톱 32px로 왼쪽 정렬한다. 데스크톱에서는 도구 메뉴를 펼쳐도 문서가 화면 밖으로 나가지 않도록 여유를 둔다. PDF 뷰어의 별도 안내 제목과 하단의 반복 글 제목은 생략하고 문서 열기·페이지 이동 기능을 제공한다.

## Elevation & Depth

목록에 그림자를 추가하지 않는다. 제목의 크기·굵기와 구분선으로 정보 위계를 표현한다.

## Shapes

정적인 태그는 4px 모서리의 중립색 라벨이다. 필터 버튼처럼 보이는 파란 pill은 사용하지 않는다. 빈 상태는 모서리 8px 패널이다. 도구 아이콘 링크는 6px 모서리를 사용한다.

## Components

`src/components/post-collection.tsx`가 공개 글 목록의 소유자다. 각 글은 하나의 링크이며 접근 가능한 이름은 글 제목이다. 태그 안에는 별도 링크나 버튼을 중첩하지 않는다. 글의 순서·주소·포트폴리오 제외 정책은 기존 데이터를 따른다.

`src/lib/tools.ts`가 도구의 주소·이름·아이콘 구분을 소유하고 `src/components/tools-navigation.tsx`에서 렌더링한다. 데스크톱은 SVG 아이콘과 hover·키보드 포커스 시 나타나는 이름, 좁은 화면은 아이콘과 짧은 이름을 함께 표시한다. 현재 도구는 `aria-current="page"`와 강조색으로 구분한다. 이름 풍선은 마우스로 옮겨 읽을 수 있고 Escape로 닫으며 링크 포커스는 유지한다. 관리자·면접 공유 화면은 기존 독립 작업 공간을 유지한다. 모바일 바로가기의 스크롤 여백은 헤더와 도구 메뉴 높이를 고려한다.

`src/app/globals.css`에서 키보드 포커스를 강조색 2px 실선과 2px 간격으로 표시한다. `src/app/layout.tsx`의 첫 링크는 본문 바로가기이며 헤더 위에 표시되고 `main-content`로 이동한다.

색 변화만 짧게 사용하고 모션 감소 설정을 따른다. 아이콘은 필요한 경우 SVG를 사용한다. 목록에는 장식용 아이콘이나 애니메이션을 추가하지 않는다.

코드 스타일은 `src/app/globals.css`에서 공유한다. 블록은 `--gh-surface` 배경과 `--gh-text` 글자색, 16px 여백, 8px 모서리를 사용한다. 기존 테마 토큰을 따라 라이트·다크 모두 대비를 유지한다. 긴 줄은 블록 안에서 가로로 스크롤하고 들여쓰기와 공백은 보존한다. 발행·미리보기 코드 블록은 키보드로 포커스할 수 있고, `role="region"`과 `코드 블록`이라는 이름이 있어 화면 낭독기가 이름을 읽는다. Mermaid 다이어그램에는 코드 패널 스타일을 적용하지 않는다.
관리자 태그 선택은 `admin-post-editor.tsx`의 네이티브 `details`와 이름이 있는 체크박스 그룹을 소유자로 한다. 펼침 목록 안에서 로컬 검색과 여러 태그의 선택·해제를 지원한다. 선택값은 검색과 관계없이 유지하며, Escape로 목록만 닫고 펼침 버튼으로 포커스를 돌린다. 모바일 설정 패널에서도 같은 동작을 사용한다. 선택 목록은 트리거와 같은 너비로 문서 흐름 안에 펼쳐져 별도 팝업의 위치·포커스 관리를 만들지 않는다. `getAdminBlogTags`에서 관리자 인증 뒤 저장된 태그를 읽고, 기존 slug를 선택·저장에 그대로 사용한다. 새 태그 입력은 유지한다.
요약과 검색·공유용 설명은 설정 패널의 `요약 · 검색 설명` 입력 칸 하나로 받아 `description`·`excerpt`에 같이 저장한다. 칸이 비어 있으면 `src/lib/post-summary.ts`가 본문 앞부분에서 최대 160자를 뽑은 자동 요약을 화면에 보여 줄 때만 쓰고, 저장하지 않는다. 자동 요약은 제목·이미지·코드 블록을 제외하고 인라인 서식의 텍스트는 보존한다. 빈 칸 아래에는 `text-body-xs`·`text-gh-muted`로 "비워 두면 이 내용이 쓰입니다"와 자동 요약을 보여 주고, 본문에 문단이 없으면 안내 문장을 보여 준다. 목록 요약은 요약 → 설명 → 자동 요약, 검색 설명은 설명 → 요약 → 자동 요약 순서로 고른다. 글 상세와 관리자 미리보기의 제목 아래에는 요약을 보여 주지 않는다. 자동 요약은 본문 첫 문장과 같아서 같은 문장이 두 번 보이기 때문이다.

## Do's and Don'ts

- 기존 `gh-*` 색과 글자 토큰을 사용한다.
- 긴 제목, 요약 없음, 여러 태그, 글 없음 상태를 확인한다.
- 글 목록 수정으로 포트폴리오 배치를 바꾸지 않는다.
- 검색·필터와 모바일 헤더 개편은 별도 작업으로 다룬다.
