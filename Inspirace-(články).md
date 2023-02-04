## Články pro inspiraci

### docker
* https://blog.logrocket.com/dockerizing-django-app/
* https://realpython.com/django-development-with-docker-compose-and-machine/
* https://testdriven.io/blog/dockerizing-django-with-postgres-gunicorn-and-nginx/



### react unit testing
* https://kentcdodds.com/blog/stop-mocking-fetch
* https://www.robinwieruch.de/react-testing-library

### CSP
* https://adamj.eu/tech/2019/04/10/how-to-score-a+-for-security-headers-on-your-django-website/
* https://medium.com/@brixlabs/implementing-content-security-policy-csp-in-django-site-a1df8f1c4f5d
* https://blog.dareboost.com/en/2018/03/deploying-csp-a-5-step-approach/
* https://dev.to/mattferderer/what-is-csp-why--how-to-add-it-to-your-website-28df
* https://www.root.cz/clanky/bezpecnejsi-web-s-hlavickou-content-security-policy/
* https://securityheaders.cz/csp

### TS
vychazi mj. z:
* https://github.com/gaearon/react-hot-loader#typescript + https://github.com/gaearon/react-hot-loader/tree/master/examples/typescript
* https://www.typescriptlang.org/docs/handbook/react-&-webpack.html
* https://www.typescriptlang.org/docs/handbook/migrating-from-javascript.html
* https://github.com/microsoft/TypeScript-Babel-Starter
* https://github.com/a-tarasyuk/react-webpack-typescript-babel
* https://eslint.org/blog/2019/01/future-typescript-eslint
* https://github.com/typescript-cheatsheets/react-typescript-cheatsheet
* https://medium.com/@martin_hotell/10-typescript-pro-tips-patterns-with-or-without-react-5799488d6680

HOC v TS:
* https://medium.com/@xfor/typescript-react-hocs-context-api-cb46da611f12
* https://stackoverflow.com/questions/51083920/how-to-handle-props-injected-by-hoc-in-react-with-typescript
* https://github.com/typescript-cheatsheets/react-typescript-cheatsheet/blob/master/HOC.md
* https://www.pluralsight.com/guides/higher-order-composition-typescript-react

dalsi inspirace:
* https://www.sanity.io/blog/from-flow-to-typescript
* https://jamie.build/adopting-flow-and-typescript.html
* https://blog.logrocket.com/choosing-between-babel-and-typescript-4ed1ad563e41/

### flow, static type checking
* https://blog.acolyer.org/2017/09/19/to-type-or-not-to-type-quantifying-detectable-bugs-in-javascript/

### statické soubory
* [nwb](https://github.com/insin/nwb) s pomocí [tutoriálu](https://tamhv.github.io/2018/05/14/Setup-django-with-react-using-nwb/)
    * HMR: viz. [nwb faq](https://github.com/insin/nwb/blob/master/docs/FAQ.md#how-can-i-use-react-hot-loader-instead-of-react-transform) - využití nového [react-hot-loader](https://github.com/gaearon/react-hot-loader) spolu s nádstavbou [React-🔥-Dom](https://github.com/hot-loader/react-dom) pro fungování hooků

~~* **nastavení Webpacku a Djanga:** http://v1k45.com/blog/modern-django-part-1-setting-up-django-and-react/
    * super vysvětlení - https://www.techiediaries.com/django-react-rest/
    * popis autora nástrojů - http://owaislone.org/blog/modern-frontends-with-django/, http://owaislone.org/blog/webpack-plus-reactjs-and-django/~~
    
### nasazení
* **checklist**
    * https://docs.djangoproject.com/en/2.0/howto/deployment/checklist/
    * +další: https://wsvincent.com/django-best-practices/
* **deployment settings**
    * http://whitenoise.evans.io/en/stable/
    * https://devcenter.heroku.com/articles/deploying-python
    * https://github.com/sundayguru/django-react-heroku
    * https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Deployment
    * travis + heroku: https://docs.travis-ci.com/user/deployment/heroku/
    * +inspirace: https://tutorial-extensions.djangogirls.org/en/heroku/ a https://simpleisbetterthancomplex.com/tutorial/2016/08/09/how-to-deploy-django-applications-on-heroku.html
    * +inspirace pro nodejs: https://medium.com/@nicholaskajoh/deploy-your-react-django-app-on-heroku-335af9dab8a3
    * inspirace pro proměnné prostředí: https://mitchel.me/2016/settings-management-in-django/
        
### API
* [custom serializer for nested resources](https://django.cowhite.com/blog/create-and-update-django-rest-framework-nested-serializers/)
* [best practises](https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api)
* [jednoduchá práce s DRF](https://www.andreagrandi.it/2016/10/01/creating-a-production-ready-api-with-python-and-django-rest-framework-part-2/)
* [test driven api v DRF](https://scotch.io/tutorials/build-a-rest-api-with-django-a-test-driven-approach-part-2)
* [inspirace propojeni django, rest, react s reduxem](https://hackernoon.com/creating-websites-using-react-and-django-rest-framework-b14c066087c7)
* struktura v reactu podle [tohoto](https://sheharyar.me/blog/axios-with-react-for-making-requests/)

### přihlášení
* problematika ukládání tokenu (localstorage vs cookie)
    * https://stormpath.com/blog/where-to-store-your-jwts-cookies-vs-html5-web-storage
    * https://www.youtube.com/watch?v=WzfJgCOMIsU&feature=youtu.be&t=22m10s
    * https://auth0.com/blog/ten-things-you-should-know-about-tokens-and-cookies/#xss-xsrf
    * https://auth0.com/blog/cookies-vs-tokens-definitive-guide/
    * https://www.rdegges.com/2018/please-stop-using-local-storage/
    * https://auth0.com/docs/security/store-tokens
    * i s komentáři s protinázory: https://medium.com/@rajaraodv/securing-react-redux-apps-with-jwt-tokens-fcfe81356ea0
    * https://spectrum.chat/thread/a051f64d-8103-48e4-92f8-99fc701a7ae9
* dokumentace: [základ od react-routeru](https://reacttraining.com/react-router/web/example/auth-workflow), [djangorestframework-jwt](http://getblimp.github.io/django-rest-framework-jwt/)
* inspirace: https://github.com/curtisgreene/message, vetsi inspirace: https://hptechblogs.com/using-json-web-token-react/
* hezký popis: https://medium.com/vandium-software/5-easy-steps-to-understanding-json-web-tokens-jwt-1164c0adfcec
* přihlášení na podobný princip jako: https://stackoverflow.com/questions/49819183/react-what-is-the-best-way-to-handle-authenticated-logged-in-state

### React
* [inspirace pro protected router v Context API](https://medium.freecodecamp.org/how-to-protect-your-routes-with-react-context-717670c4713a)
* Pro zrychlení načítání se používá *lazy loading* a `React Suspense` 
(vše zaobaleno v error-boundary pro správné fungování) - viz 
[oficiální dokumentace](https://reactjs.org/docs/code-splitting.html) a další hezké články 
[1](https://hackernoon.com/lazy-loading-and-preloading-components-in-react-16-6-804de091c82d), 
[2](https://itnext.io/async-react-using-react-router-suspense-a86ade1176dc), 
[3](https://www.peterbe.com/plog/react-16.6-with-suspense-and-lazy-loading-components-with-react-router-dom)

### další
* [blog o djangu+react+rest](https://wsvincent.com/)
* [8 no-Flux strategies for React component communication](https://www.javascriptstuff.com/component-communication/)
* [Habits of Successful React components](https://javascriptplayground.com/habits-of-successful-react-components/)
* **knihy:**
    * [*React design patterns and best practices*](https://vufind.techlib.cz/Record/000975861) (ISBN: 978-1-78646-453-8)
    * [*Don't make me think, revisited*](https://vufind.techlib.cz/Record/001839977) (ISBN: 978-0-321-96551-6)

### testování
* základy a příklady BDD/behave
    * https://www.obeythetestinggoat.com/book/appendix_bdd.html
    * https://semaphoreci.com/community/tutorials/setting-up-a-bdd-stack-on-a-django-application
    * https://help.crossbrowsertesting.com/selenium-testing/frameworks/behave/
* [super tutoriál s příklady na behave](https://jenisys.github.io/behave.example/index.html)