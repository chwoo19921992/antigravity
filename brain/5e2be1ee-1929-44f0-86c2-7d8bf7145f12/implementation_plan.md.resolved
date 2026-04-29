# 고객 문의(Contact) 페이지 및 관련 UI 컴포넌트 구축 계획

## 목표
피그마 시안(`2031:788` - Contact 섹션)을 바탕으로, 사용자가 정보를 입력하고 제출할 수 있는 반응형 문의 페이지를 `src/app/contact/page.tsx`에 구현합니다. 입력 폼의 상태 관리를 통해 버튼 활성화 로직을 포함합니다.

## User Review Required

> [!IMPORTANT]
> 피그마 시안 상에는 이름, **이메일**, 문의 내용 입력란이 있습니다. 요청사항에는 이름과 문의 내용만 명시되어 있는데, **이메일 입력란도 포함하여 시안과 동일하게 3개의 필드를 구성해도 될까요?** (기본적으로는 이메일도 포함하는 방향으로 계획을 짰습니다.)

## Proposed Changes

### 1. 신규 UI 컴포넌트 추가
기존 `src/components/ui/`에 있는 컴포넌트 구조를 참고하여 폼 요소들을 완성합니다.
#### [NEW] `src/components/ui/textarea.tsx`
- 여러 줄의 텍스트를 입력받는 `Textarea` 컴포넌트. `Input`과 동일한 디자인 토큰(테두리, 배경, 포커스 등)을 적용합니다.
#### [NEW] `src/components/ui/label.tsx`
- 접근성을 높이기 위한 `<label>` 래퍼 컴포넌트.

### 2. 고객 문의 페이지 (Client Component)
사용자 입력 상태에 따라 버튼(UI)이 변해야 하므로, `"use client"`를 선언하고 React `useState`를 활용합니다.
#### [NEW] `src/app/contact/page.tsx`
- **상태 관리**: `name`, `email`, `message` 상태 정의.
- **폼 유효성 검사**: 세 필드가 모두 빈 값이 아닐 때만 제출 버튼이 활성화되도록 `const isValid = name && email && message;` 처리.
- **레이아웃**: 피그마 시안을 반영하여 중앙 정렬된 헤더 텍스트("Contact", "교육 문의 & 협업" 등)와 폼 컨테이너를 배치합니다.
- **컴포넌트 재사용**: `Input`, `Textarea`, `Button(variant="brand")` 컴포넌트를 활용합니다.

## Verification Plan
1. 브라우저에서 `http://localhost:3000/contact` 접근
2. 아무것도 입력하지 않았을 때 '제출 버튼'이 비활성화(Disabled) 상태인지 확인
3. 이름, 내용(이메일 포함)을 입력했을 때 버튼이 활성화되는지 확인
4. 전체적인 디자인이 지정된 토큰과 피그마 시안(여백, 타이포그래피)을 따르는지 육안 검수
