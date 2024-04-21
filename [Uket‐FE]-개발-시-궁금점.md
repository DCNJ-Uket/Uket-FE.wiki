## Genrouted는 어떻게 사용할까?
이번 프로젝트에서는 react-route를 베이스로 하고, file-based routing을 지원하는 [generouted 라이브러리](https://github.com/oedotme/generouted)를 추가적으로 사용합니다.
generouted는 react-router에서 일일히 Route를 선언적으로 정의해야함과 다르게 폴더를 생성하면 자동으로 route가 연결됩니다.
이 외에 nested, dynamic routes, route group 등을 지원합니다.

File	Path	Convention
(auth)/_layout.tsx		Pathless Layout group
(auth)/login.tsx	/login	Regular route
(auth)/register.tsx	/register	Regular route
blog/_components/button.tsx		Ignored route by an ignored directory
blog/_components/comments.tsx		Ignored route by an ignored directory
blog/[...all].tsx	/blog/*	Dynamic catch-all route
blog/[slug].tsx	/blog/:slug	Dynamic route
blog/_layout.tsx		Layout for /blog routes
blog/index.tsx	/blog	Index route
blog/tags.tsx	/blog/tags	Regular route
docs/-[lang]/index.tsx	/docs/:lang?/index	Optional dynamic route segment
docs/-[lang]/resources.tsx	/docs/:lang?/resources	Optional dynamic route segment
docs/-en/contributors.tsx	/docs/en?/contributors	Optional static route segment
+info.tsx	/info	Modal route
404.tsx	*	Custom 404 (optional)
_app.tsx		Custom app layout (optional)
_ignored.tsx		Ignored route
about.tsx	/about	Regular route
blog.w.o.layout.tsx	/blog/w/o/layout	Route without /blog layout
index.tsx	/	Index route
> genrouted에서 제공하는 문법에 관련해서는 [이곳](https://github.com/oedotme/generouted)을 참고해주세요.
> [NextJS Routing](https://nextjs.org/docs/app/building-your-application/routing)과 매우 유사합니다.