# It's Uket FE Wiki!
> 본 개발 프로세스 전까지 규칙은 유연하게 변경될 수 있습니다. 과하거나 불편하다면 편하게 의견 주세요!

## Tech Stack
역할 | 종류 | 근거(이유)
-- | -- | --
Core | TypeScript | 타입추론과 에러 탐색&픽스에서는 typescript가 용이하다.
Framework | React | 모두 사용해본 경험이 있고 FE 프레임워크 생태계 1위 & NextJS의 러닝 커브 이슈
Build | Vite + SWC | 빠른 빌드 속도 & babel 보다 빠른 SWC(컴파일러)
State | Zustand, Redux, Recoil, Zotai, ... | Null
Router | react-router + generouted |  익숙하게 사용할 수 있는 react-router & tanstack-router의 레퍼런스 부족 & generouted의 file-base 라우팅
styling | tailwindcss | 인라인으로 스타일 지정이 편함, but 가독성이 떨어짐
fetching | axios, tanstack query | axios의 instance와 interceptor & 클라이언트 사이드에서 api 관리가 원활해짐 → 캐싱, 무한 스크롤 등
formatting | eslint, prettier, husky | 엄격한 규칙을 통해 기능 분배 시 나타날 수 있는 통일성 하락 방지
package manager | yarn | Null
UI | shadcn | 제공되는 컴포넌트를 사용함으로써 디자인 통일 & 개발 기간 단축 가능
deploy | vercel | 뭐든 상관 없음

## Stack 선정 근거
- TypeScript: 타입추론과 에러 탐색 및 픽스에서는 TypeScript가 용이하다. 또한, 
- React(Vite + SWC): 



## commit & PR prefix
prefix | description
-- | --
init | 프로젝트 생성 및 초기 설정
feat | 새로운 기능 추가
style | 디자인(css, 레이아웃)추가, 변경
fix | 버그, 오류 수정 및 변경된 기능 수정
hotfix | 급하게 치명적인 버그를 고쳐야하는 경우
refactor | 기능의 변화가 아닌 코드 리팩터링 ex) 변수 이름 변경, 최적화, 가독성 개선, 중복 최소화, 컴포넌트 분리 등
cleanup | 콘솔 로그 및 주석 삭제, 파일 삭제, 불필요한 함수 삭제, 코드 위치 변경
merge | pull 과정 중 현재 commit과 자동병합이 일어날때 필수적으로 적어줘야하는 commit에 적어줌
chore | 패키지 매니저 업데이트, 빌드 관련 ex) .gitignore, package.json 관련
test | 테스트 코드 추가, 수정
docs | README 수정

## What type of Merge? (추가 논의 필요)
**squash & merge** 방식을 사용합니다.
### Why?
일반 merge를 사용하면, 작업한 브랜치의 커밋 기록이 그대로 base 브랜치에 적용됩니다.
squash & merge를 사용하면, 작업한 브랜치의 커밋 기록을 하나로 묶어서 base 브랜치에 적용되어, 커밋 기록을 깔끔하게 유지할 수 있습니다.

## 브랜치 전략
main ← dev ← [prefix]#이슈번호(merge 순서)

## issue & PR Convention
- 이슈 제목: `[prefix] 작업내용 요약`

```jsx
// 이슈 컨벤션 깃허브에 저장할 컨벤션
# 📌 작업 내용
- task 1
```
- PR 제목: 이슈 제목과 같음(`[prefix] 작업내용 요약`)

```jsx
// PR 컨벤션
# 📌 작업 내용
// 구현 내용 및 작업 했던 내역, 사진필요한 경우 선택적으로 첨부
- [x] 작업 내용

# 🚦 특이 사항
//주의깊게 봐야하는 PR 포인트 & 말하고 싶은 점
```

## prettier setting

<aside>
💡 vscode의 save시 prettier가 적용되게 설정하면 편합니다!
</aside>

```jsx
module.exports = {
  printWidth: 80, // 한 줄 최대 문자 수
  tabWidth: 2, // 들여쓰기 시, 탭 너비 (js 표준인 2 indent를 권장함)
  useTabs: false, // 스페이스 대신 탭 사용
  semi: true, // 문장 끝 세미콜론 사용
  singleQuote: false, // 작은 따옴표 사용
  trailingComma: "all", // 꼬리 콤마 사용
  bracketSpacing: true, // 중괄호 내에 공백 사용
  arrowParens: "avoid", // 화살표 함수 단일 인자 시, 괄호 생략
  proseWrap: "preserve", // 마크다운(ex.readme.md) 포매팅 제외
  endOfLine: "auto", // 개행문자 유지 (혼합일 경우, 첫 줄 개행문자로 통일)
  jsxSingleQuote: false, // JSX에 single Quotation 사용 여부
  plugins: ["prettier-plugin-tailwindcss"] // tailwindcss 정렬
};
```

## eslint setting
**파일 내 import 순서**
- **eslint**로 import 순서 설정
```jsx
types
hooks
components
utils
constants
```
## husky setting
일부 에러를 잡아내지 못하는 현상 발생

## directory structure(디렉토리 구조)
```bash
├── src
│   └── assets (이미지 등 에셋 폴더)
│   └── components (라우트 전반적으로 공통으로 사용되는 컴포넌트 폴더)
│       ├── ui (shadcn에서 사용하는 폴더)
│   ├── lib (shadcn에서 사용하는 폴더)
│   └── utils (유틸 함수 폴더)
│   └── store (전역 상태 관리 폴더)
│   └── api (api 호출 함수 관련 폴더)
│   └── hooks (커스텀 훅 폴더)
│   └── pages (라우트 폴더)
│       ├── index.tsx
│       ├── _components
│       ├── _hooks
│       ├── _constants
│       ├── _types
│       └── _utils
│       ├── blog (예시 라우트)
│           ├── index.tsx 
│           ├── _components
│           ├── _hooks
│           ├── _constants
│           ├── _types
│           └── _utils
└── public
```

## How to use Route?
react-router를 베이스로 하는 [generouted 라이브러리](https://github.com/oedotme/generouted)를 사용합니다.
generouted는 기본적으로 file-base 라우팅을 지원합니다. react-router에서 일일히 Route를 정의해주는 것과 다르게 폴더를 생성하면 자동으로 route가 연결됩니다.
이 외에 nested, dynamic routes, route group 등을 지원합니다.
> [NextJS Routing](https://nextjs.org/docs/app/building-your-application/routing)과 매우 유사합니다.

## development convention(개발 컨벤션)
> e.g. 함수 export 방식 / 변수 명 camelCase, PascalCase / alias 설정 / type 분리 / 대문자 상수
> 
1. 줄임말은 쓰지않는다. (ex. `event` => `e` 금지!)
2. 함수 export 방식: `선언 후 export`
3. 컴포넌트는 `const`로 선언 후 `export` 합니다.
- 예:
```jsx
const Component() { ... } // const로 컴포넌트 선언
export default Component; // 선언 후 export
```
4. tsx를 반환한다면 확장자 이름을 .tsx를 사용합니다.
5. ASI를 이용하지 않고 세미콜론을 필수적으로 써줍니다. (prettier로 관리).
6. 리터럴 값은 상수로 만들어서 사용합니다. 상수는 스네이크 케이스를 사용합니다.
  - `e.g. BASE_URL, DUMMY_DATA, ERROR_INSTANCE, ...`
7. 변수명은 **camelCase**로 작성합니다.
  - `e.g. isHydrated, buttonConfig, ...`
8. 페이지, 컴포넌트 등의 파일은 **PascalCase**를 사용합니다.
  - `e.g. LoginPage.tsx, Home.tsx, Navbar.tsx, ...`
9. alias를 이용해서 파일 절대 경로로 `import, export` 사용합니다. (단, depth가 깊지 않은 경우 ..을 사용해도 됩니다.)
  - `e.g. @/components/Button, @/components/Navbar`
10. export 할때 barrel export 방식을 사용하지 않습니다.
  - 예시
```tsx
// 해당 코드가 barrel export 방식입니다. 사용을 지양합니다.
export * from './foo';
export * from './bar';
export * from './baz';
```
11. 타입을 분리할 경우(여러 곳에서 타입이 생성될 경우(2군데 이상)) `types` 디렉토리에 관리합니다. -> 공통으로 사용되는 타입을 관리하기 위함입니다.
12. 최대한 코드에 대한 설명 주석은 적지 않습니다. 이름만 읽어도 무슨 일을 하는 함수인지 알 수 있어야합니다.
13. 이벤트 핸들러를 정의할때 `handle + 메서드명`로 정의합니다.
  - `e.g. handleClickResetButton, handleSubmitForm, ...`
14. `on` 접두사가 붙은 경우, 이 Prop에 실제 이벤트가 연결되어 있다는 걸 뜻하고, `handle` 접두사가 붙은 경우, 이벤트가 발생했을 때 호출되는 실제 Function을 의미합니다.
- 예시
```jsx
function DateTypeToggleButton ({ onClick }) {
	return <button onClick={onClick} />
}
function ModalButton ({ onClick }) {
	return <button onClick={onClick} />
}
function Calendar () {
	const handleClickDateType = () => {} // handle + 메서드명
        const handleModalOpen = () => {}

	/*
		주의!!
		컴포넌트의 props로 핸들러를 넘길때도 handle 접두사를 사용해야 합니다.
	*/
	return (
		<>
			<DateTypeToggleButton onClick={handleClickDateType} /> // props는 on 접두사를 사용합니다.
			<ModalButton onClick={handleModalOpen} />
		</>
	)
}
```
15. 컴포넌트 `props` 지정 방식
- 예시
```jsx
interface CommentListItemProps{...}

const CommentListItem = (props: CommentListItemProps) => {
	const { id, author, loginId, createdAt, comment, isMyComment } = props;
}

```
16. image, svg등의 asset은 카멜케이스를 사용하여 네이밍합니다.(ex. `eraseCheck.svg`)