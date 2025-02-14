## Tech Stack
| 역할 | 종류 |
| -- | -- | 
core | TypeScript | 
web framework | React, NextJS | 
build | Vite | 
router | react-router |
styling | tailwindcss | 
http | axios |
server state | tanstack query |
formatting | eslint, prettier, husky |
package manager | pnpm |
ui | shadcn |
deploy | vercel |

## Tech Stack 선정 근거
> 경험을 해봤거나 경험을 하지 않았더라도 러닝커브가 높지 않음을 전제

- **TypeScript**
  - TS는 타입을 명시적으로 선언할 수 있기에 코드의 의도가 명확하게 보임
  - 타입 관련 오류를 컴파일 시점에서 확인하여 런타임 오류를 줄일 수 있음 
  - 타입 선언을 통해 안정적인 서비스 개발이 가능
- **React**
  - 기존에는 이미지, 폰트 최적화, 파일 시스템 기반 라우팅, SSG, SSR 및 자동 Code Splitting, SEO 최적화 등의 좋은 DX를 제공하는 NextJS를 사용하여 사용자 서비스, 어드민 서비스를 모두 개발하려고 했으나, NextJS에는 상대적으로 높은 러닝커브가 존재
  - 어드민 서비스는 사용자 서비스보다 개발 우선순위가 낮았기에 먼저 빠른 개발을 통해 검증해야 하는 사용자 서비스에 초점을 맞추어 React를 사용하고 추후 NextJS로 마이그레이션 하도록 결정
- **React-Router & Genrouted**
  - 라우트는 일반적으로 많이 사용하는 react-router를 도입
  - react-router의 코드 기반 라우팅에서 자주 발생하는 휴먼 에러(라우팅 에러) 및 효율적인 라우트 관리를 위해  파일 베이스 기반인 generouted 라이브러리 도입
  - 파일 기반 라우터를 지원하는 Tanstack Router는 당시 참고할 만한 자료가 부족하고, 공식 문서가 불친절하다고 느낌
- **tailwindcss**
  - 가독성이 떨어지나, 컴포넌트 분리를 통해 충분히 개선할 수 있고 inline styling, 쉬운 반응형 디자인 개발이라는 장점
  - 빠른 개발이 가능하고 가장 익숙하기에 도입
- **axios**
  - interceptor를 사용하여 API 요청의 중복되는 설정을 줄이기 위해 도입
- **tanstack-query**
  - 로딩 및 에러처리가 용이
  - 서버 상태를 클라이언트 상태와 독립적으로 관리할 수 있음
  - 캐싱, 무한 스크롤, 쿼리 키를 이용한 관리 기능을 제공하여 서버 상태 관리의 간소화가 가능
- **shadcn**
  - radix ui를 base로 하기에, 확장에 용이
  - 제공되는 컴포넌트 시스템을 사용함으로써, 개발 기간 단축이 가능
- **vercel**
  - 직관적인 UI, 배포 편의성이 높음