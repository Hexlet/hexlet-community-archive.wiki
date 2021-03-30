**kirill.mokevnin** давайте разберем, я покажу example и расскажу почему оно такое какое есть
[https://github.com/nodosjs/nodos/tree/master/example](https://github.com/nodosjs/nodos/tree/master/example)
вот пока можно по коду полазить, посмотреть
@channel ребята, у нас тут слаконар по нодосу. Включайтесь кто может, будем делать из вас кор разработчиков фреймворка)

**Ula T** Из меня тоже? 

**Kirill Samsonov** хардкор

**Zahar Steblovskiy** эх, js 😄 

**Kirill Samsonov** ток я решил на рельсы переключиться, а тут на js нормальный фреймворк делают

**kirill.mokevnin** вот заодно сравним щас и посмотрим че там хорошо, а тут не хватает

**Irina** Я вчера прошла Getting Started от рельсов и сегодня сделала маленький пр в нодос

**Kirill Samsonov** разбудите меня в 2030 nodos еще будет в beta :trollface: так что придется тоже насесть

**Artem Rakov** Я хочу помочь, на какие таски смотреть (ток не документацию плиз)

**Alexey Starikov** а если я совсем ждун?

**kirill.mokevnin** для всех есть дела, так гляньте пока сверху переписку и пример кода
мы сегодня обсуждали доку. внутри нодоса есть [такая штука](https://github.com/nodosjs/nodos/blob/master/MOTIVATION.md)

**Ula T** На самом деле, дока в данный момент один из блокеров для привлечения новых людей, как для контрибьютинга, так и для начала использования, КМК

**Alexey Starikov** ух

**kirill.mokevnin** Пугаться не надо сложности, со всем поможем расскажем. в общем нода штука реально хорошая, быстрая и эффективная

**Ula T** Но никому не хочется этим заниматься, к сожалению. Я тоже не фанат док

**kirill.mokevnin** асинхронность из коробки причем довольно удобно реализованная, но бекенд фреймворки в отличии от фронтенд должны быть гораздо более напичканными, чтобы там можно было нормально работать. а самое главное интегрированными

**Alexey Starikov** а как же самодокументируемость кода?

**Ula T** Имеется ввиду гайды, how to и т.д.

**Alexey Starikov** спасибо за отсылы

**kirill.mokevnin** какая бы она не была, это все же не документация для пользователей. [https://mikro-orm.io/](https://mikro-orm.io/) вот эталонный пример, на который мы будем опираться.
по доке: концептуально в любом бекенд фреймворке главное - это обработка http запросов ответов. она включает в себя роутинг + обработчики + request/response

`fastify.get('/', (request, reply) => {`
  `reply.send({ hello: 'world' })`
`})`

вот так выглядят 100 процентов микрофреймворков. мы определяем метод http + маршрут, к ним цепляется обработчик, который оперирует request и отдает response. с этой задаче справляются все плюс минус хорошо (но пачка претензий тоже есть к разным фреймворкам). но это верхушка айсберга, потому что если у нас появляется база, то все приплыли, тут нужна orm, миграции, интеграция. Если шаблоны, то шаблонизатор, хелперы, формы и многое другое. что в беке, что во фронте писать формы без всяких доп либ - это чистое безумие. простая форма на 5 полей с обработкой ошибок и сетевых запросов превращается в сотни строк кода и кучи ифов

**Ula T** Будет прикольно прямо разобрать какие нибудь недостатки на примерах. Например, почему плох тот же nest.js (или next.js?)

**kirill.mokevnin** а вот как выглядит форма на рельсах которая делает это все автоматически: [https://github.com/hexlet-basics/hexlet-basics/blob/master/app/views/web/admin/languages/edit.html.slim](https://github.com/hexlet-basics/hexlet-basics/blob/master/app/views/web/admin/languages/edit.html.slim)
чтобы вы понимали, это не просто вывод формы, тут вообще все, генерация большого хтмл, обработка ошибок, подстановка значений. интеграция переводов и автоподтягивание зависимых данных из соседних моделек, если надо. короче космос

**Alexey Starikov** факинг космос. и вопроса не задашь. 😉 

**kirill.mokevnin** [https://cv.hexlet.io/](https://cv.hexlet.io/) вот этот сайт на рельсах я не напрягась по вечерам сделал за три дня.
полностью довел до продакшена. задача состоит в том, чтобы создать фреймворк на ноде, в котором это делается так же легко и быстро
по коду example посмотрели? че пояснить?
если примерно понятно что куда, то я расскажу про сам нодос, что сделано и что надо делать
кстати конкуренты: [https://adonisjs.com/ https://nestjs.com/](https://adonisjs.com/ https://nestjs.com/)
[https://github.com/nodosjs/nodos/tree/master/example](https://github.com/nodosjs/nodos/tree/master/example) - итак, вот структура готового приложения

**Kos** А идея именно с SSR?

**Anton** так, ну например чего мне не хватает исходя из моего опыта в APS.NET? единой точки для регистрации зависимости. (что то типо централизованного встроенного DI) не нашел пока как ендпоинты настраивать

**kirill.mokevnin** app – код приложения, config – настройки, public – то что доступно по http как обычные файлы, tests – понятно тесты. ниже всякие типичные для любого проекта файлы

**Alexey Starikov** возврат есть?

**kirill.mokevnin** Идея именно: “нормальный бекенд фреймворк”. наличие логики на фронте не обязательно, но конечно прикручиваемо и будет из коробки [https://github.com/nodosjs/nodos/blob/master/example/app/templates/posts/index.pug](https://github.com/nodosjs/nodos/blob/master/example/app/templates/posts/index.pug) вот пример обычных бекендовых темплейтов на паге (это аналог [http://slim-lang.com/](http://slim-lang.com/)) единой точки для регистрации зависимости. (что то типо централизованного встроенного DI)

**Kirill Samsonov** А почему именно pug выбран был?

**kirill.mokevnin** акстись, это динамический язык без тайпхинтов

**Kirill Samsonov** DI hell

**kirill.mokevnin** но по честноку там есть di, я потом покажу. потому что haml-like темплейты, это космос, они делают код короче в разы (минимум в два), они всегда оформлены стандартно (и не надо учить команду), у тебя нет проблемы закрытый/незакрытый див, их намного проще править. в руби это в принципе стандарт

**Kirill Samsonov** а для них есть линтинг?

**kirill.mokevnin** не просто линтинг, они намного лучше валидируются

**Kirill Samsonov** тогда ясно, про haml-like я знаю. интересно почему именно pug

**kirill.mokevnin** потому что pug - это же порт слима. собственно единственный живой и популярный. раньше он назывался jade кстати, ты знаешь да?

**Kirill Samsonov** jade знаю. не знал, что раньше назывался

**kirill.mokevnin** собственно поэтому и нет выбора)
значит давайте про роутинг, Антон задал хороший вопрос. так получилось, я не понимаю как, что в подавляющем числе фреймворков роутинг полный отстой. многие большие фреймворки почему-то копируют миикрофреймворки, но подозреваю их создатели просто не видели другого. вы все видели и привыкли что роутинг описывается вместе с обработчиком

**Ula T** За роутинг я отвечаю, зуб даю ежже 😄 

**kirill.mokevnin**
`fastify.get('/', (request, reply) => {`
  `reply.send({ hello: 'world' })`
`})`

**Kirill Samsonov** роутинг будет в виде конвекций? как в рельсах?

**kirill.mokevnin** ага он уже там такой и работает

**Kirill Samsonov** после экспресс это как бальзам. не надо все описывать

**kirill.mokevnin** смотрим на роутинг рельс [https://github.com/hexlet-basics/hexlet-basics/blob/master/config/routes.rb](https://github.com/hexlet-basics/hexlet-basics/blob/master/config/routes.rb)
ключевое – он описывается отдельно от обработчиков

**Kirill Samsonov** единственное я так и не понял зачем delete называть destroy :trollface: 

**Ula T** @Kirill вот пример роутинга [https://github.com/nodosjs/nodos/blob/master/example/config/routes.yml](https://github.com/nodosjs/nodos/blob/master/example/config/routes.yml)

**kirill.mokevnin** чтобы не путаться когда ты говоришь про http методы и просто методы

**Kirill Samsonov** да ямлы огонь) @lazycoder а будут хелперы генераторы урлов? типо user_path?

**kirill.mokevnin** кстати [вот линтер](https://github.com/sds/slim-lint)

**Ula T** @Kirill уже ессть)

**kirill.mokevnin** они уже есть

**Ula T** Я их делал тоже, прямо горжусь 😄 

**Kirill Samsonov** может тогда просто написать какой-нить парсер, который рельсы портирует на js

**kirill.mokevnin** там уже много чего работает. роутинг мы по красоте сделали. он весь покрытый тестами абсолютно весь. гляньте плс роутинги и давайте про них поговорим. Кирилл, я более того скажу, наш роутинг лучше чем в рельсе. как ни странно, у феникса (который эликсир) оказался лучше проработан один момент важный - это работа с мидлварами. редкий случай, когда какой-то фреймворк, кроме рельс меня удивил. но это более продвинутая техника, давайте щас просто про роутинг.
ребят, кто понимает не понимает говорите плс. ориентируюсь на тех кто ничего не понимает. задавайте свои вопросы, глупых вопросов тут не бывает. ясен красен что я рассказываю вещи, которые многие могут не понимать ваще, это из другого мира

**Zahar Steblovskiy** роуты отдельно от контроллеров... вроде всё просто-логично

**Le Cookie** Можно про мидлвары поподробнее

**kirill.mokevnin** тут два момента 1) почему отдельно 2) почему ямл и 3) как мидлвары. М – математика

**Zahar Steblovskiy** 2) ямл думаю тут вопрос боком - иногда это просто промежуток между чем-то другим-внутренним

**kirill.mokevnin** да это просто dsl, но почему не чистый js? чтобы вы понимали, это чисто утилитарный вопрос, я не то чтобы любитель ямла, я бы сказал что мне не оставили выбора

**Kirill Samsonov** Может оно и к лучшему)

**Dmitriy Bataev** Так поэтому скоупы и взяли, как в фениксе.

**aelaa** чтобы не было желания написать кастомного говна?

**Vova Bortniak** декларативность?

**Irina** компактнее?

**kirill.mokevnin** чтобы понять это, посмотрите на то как выглядит роутинг в рельсах. так вот подобный dsl написать в js невозможно. он будет выглядеть как кусок говна

**Zahar Steblovskiy** я могу только говорить о том что я знаю)) я знаю как это в symfony т.к. я любитель symfony) а симвони берёт практики у братишки java => и в конце концов они всё равно пришли к нативному описанию конфигов + оставили возможность описания в yaml + любом другом варианте

**kirill.mokevnin** с другой стороны, такой подход (когда данные а не код) открывает крутые возможности по кодогенерации

**Zahar Steblovskiy** т.е. в любом случае всё будет конвертиться в нативное

**kirill.mokevnin** например я сегодня в полпинка прикрутил генерацию роутов, в скафолде

**Anton** Как в роутинге описываются параметры роута?
Например вот тут
`      - resources:`
          `name: posts`
          `routes:`
            `- resources: comments`
Как описать, что Id comment'а приходит с query string'а, а остальные данные из тела запроса?

**Kirill Samsonov** Честно говоря не всегда нравится этот подход с dsl, когда нужно постоянно запоминать какие-то дикие хелперы, а yaml можно генерить и он понятен

**kirill.mokevnin** _Как описать, что Id comment’а приходит с query string’а, а остальные данные из тела запроса?_
тут тебе придется немного по другому думать начинать. то, что тут реализовано, это ресурсный роутинг

**Kirill Samsonov** там все попадет просто в парамсы и все?

**kirill.mokevnin** который в рельсах появился довольно давно и потом был адаптирован большинством фреймворков

**Kirill Samsonov** и объект прилетит в обработчик

**kirill.mokevnin** @lazycoder можешь показать вывод команды routes?

**Anton** т.е нельзя модел байдинг заюзать, мол это проперти модели забери из боди, это из хедера, это из квери?

**Kirill Samsonov** Что же дотнет с тобой сделал, добрый человек

**Ula T**
Вывод команды `nodos routes` внутри example
Name             Verb   URI Pattern                       Pipeline Controller#Action
apiUsers         GET    /api/users                        api      api/users#index
buildApiUser     GET    /api/users/build                  api      api/users#build
apiUsers         POST   /api/users                        api      api/users#create
apiUser          GET    /api/users/:id                    api      api/users#show
editApiUser      GET    /api/users/:id/edit               api      api/users#edit
apiUser          PATCH  /api/users/:id                    api      api/users#update
apiUser          PUT    /api/users/:id                    api      api/users#update
apiUser          DELETE /api/users/:id                    api      api/users#destroy
root             GET    /                                 browser  root#default
users            GET    /users                            browser  users#index
buildUser        GET    /users/build                      browser  users#build
users            POST   /users                            browser  users#create
user             GET    /users/:id                        browser  users#show
editUser         GET    /users/:id/edit                   browser  users#edit
user             PATCH  /users/:id                        browser  users#update
user             PUT    /users/:id                        browser  users#update
user             DELETE /users/:id                        browser  users#destroy
buildSession     GET    /session/build                    browser  session#build
sessions         POST   /session                          browser  session#create
session          GET    /session                          browser  session#show
editSession      GET    /session/edit                     browser  session#edit
session          PATCH  /session                          browser  session#update
session          PUT    /session                          browser  session#update
session          DELETE /session                          browser  session#destroy
posts            GET    /posts                            browser  posts#index
buildPost        GET    /posts/build                      browser  posts#build
posts            POST   /posts                            browser  posts#create
post             GET    /posts/:id                        browser  posts#show
editPost         GET    /posts/:id/edit                   browser  posts#edit
post             PATCH  /posts/:id                        browser  posts#update
post             PUT    /posts/:id                        browser  posts#update
post             DELETE /posts/:id                        browser  posts#destroy
postComments     GET    /posts/:post_id/comments          browser  posts/comments#index
buildPostComment GET    /posts/:post_id/comments/build    browser  posts/comments#build
postComments     POST   /posts/:post_id/comments          browser  posts/comments#create
postComment      GET    /posts/:post_id/comments/:id      browser  posts/comments#show
editPostComment  GET    /posts/:post_id/comments/:id/edit browser  posts/comments#edit
postComment      PATCH  /posts/:post_id/comments/:id      browser  posts/comments#update
postComment      PUT    /posts/:post_id/comments/:id      browser  posts/comments#update
postComment      DELETE /posts/:post_id/comments/:id      browser  posts/comments#destroy

**Ula T** yml файл генерирует вот это ^

**Irina** а где код, который это генерирует?

**Ula T** `/packages/nodos-routing`

**Irina** спасибо

**Kirill Samsonov** Кстати у меня такой вопрос про роутинг, я увидел pipeline

**Zahar Steblovskiy**
вот симфони:
  api_send_fcm                                          POST           ANY      ANY    /api/failedWs                                       
  api_get_online-users                                  POST           ANY      ANY    /api/onlineUsers                                    
  ajax_change_lang                                      GET            ANY      ANY    /api/ajax/changeLang/{lang}                         
  ajax_desactive                                        GET            ANY      ANY    /api/ajax/desactive/{userId}/{action} 

**Irina** что такое Pipeline?

**Zahar Steblovskiy** по сути аналог)

**Kirill Samsonov** то есть разделяется ресурс скафолдинг и API

**Dmitriy Bataev** Вообще лучше называть скоупом их. Потому что не понятно, что на самом деле там набор мидлвар под этим именем скрывается.

**Zahar Steblovskiy**
 ----------------------------------------------------- -------------- -------- ------ ---------------------------------------------------- 
  Name                                                  Method         Scheme   Host   Path                                                
 ----------------------------------------------------- -------------- -------- ------ ---------------------------------------------------- 
  _wdt                                                  ANY            ANY      ANY    /_wdt/{token}                                       

**aelaa** Как описать, что Id comment’а приходит с query string’а, а остальные данные из тела запроса?
а как вообще это к роутингу относится?

**Dmitriy Bataev**
pipelines:
  browser:
    - checkMigrations
    - handleDbErrors
    - protectFromForgery
    - setCurrentUser
    - fetchFlash
    # - accepts
    # - setLocale
    # - fetchSession
  api:
    # - accepts
    - setLocale

**Irina** api и browser - произвольные названия, могут быть любые?

**Ula T** Да

**Irina** спасибо

**Ula T** можно написать admin, moderating. и делать там свои мидлвары (проверки, модификация и т.д.). У нас есть еще опции `only` и `except`, можно писать
`resources:`
    `name: users`
    `only: ['show']`

**aelaa** а пример кастомного метода?

**Ula T** @aelaa мы еще не завезли, руки не дошли

**kirill.mokevnin** я пока отвечу на вопрос почему роуты отдельно. сразу видно что из себя представляет все приложение 2) можно генерировать роуты описывая гораздо меньше, посмотрите на resources. щас увидите. да кастомные методы пока не сделали, это одна из задач
members collections
как видите фреймворк автоматом создает имена параметров в маршруте. по стандарту автоматом связывает с контроллерами и экшенами

Ula T [https://guides.rubyonrails.org/routing.html#adding-more-restful-actions](https://guides.rubyonrails.org/routing.html#adding-more-restful-actions) - это про members и collections. Вот тоже хороший [гайд](https://rubyinrails.com/2019/07/11/rails-routes-member-vs-collection/)

**kirill.mokevnin** достаточно написать `resources :users` и у вас генерится 7 маршрутов! одной командой, плюс тоже самое делается для вложенных маршрутов

`      - resources:`
          `name: posts`
          `routes:`
            `- resources: comments`

**Anton** что делать когда нужен более детальный контроль над процессом генерации маршрутов?

**Ula T** Это кажется про кастомные роуты

**kirill.mokevnin** собственно вот /posts/:post_id/comments/:id
это маршрут комментария поста. он всегда будет, но я тебе точно скажу, если тебе надо так кастомайзить, то ты пошел не по той дорожке. потому что рельсы это про бестпрактис из коробки. выше был пример из code-basics, можешь его глянуть, это реальные маршруты

**Irina** Convention Over Configuration

**kirill.mokevnin** на хекслете файл с маршутами под 500 строк. это в том числе позволяет практически автоматом генерить sdk для рест апи. потому что надо знать только название ресурса и все, дальше стандарты и дефолты. то есть кастомизация есть, но рассматривается как “поддержка легаси”. а не как нормальный способ писать код. понятно что на нижнем уровне там можно сделать все, вот эти resources это просто абстракция над очень простыми примитивами. route. то есть чисто архитектурно библиотека спроектирована так, что там можно навернуть вообще все что угодно. но тут было просто, эти либы пишутся легко если знать как они устроены

[https://guides.rubyonrails.org/routing.html#resources-on-the-web ](https://guides.rubyonrails.org/routing.html#resources-on-the-web )

про мидлвары ребят поняли? то есть мы задаем пайплайны, а потом применяем их к скоупам. соответственно мы можем гибко настраивать, какие роуты под какой пайплайн попадают

**Anton** Давайте простенький пример разберём. у нас есть форма с заполнением данных юзера, одно из полей служит для аттача фотографии пользователя. Жмакаем кнопку создать нового юзера, на бэк улетает [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData/Using_FormData_Objects#sending_files_using_a_formdata_object). Нодос такое сам переварит, дополнительной конфигурации не потребуется?

**kirill.mokevnin** Я не очень понимаю о каких проблемах идет речь

**kirill.mokevnin** Что не переваривает хекслет или гитхвб или airbnb?

**Zahar Steblovskiy** думаю это уже вопрос обработчика конкретного (контроллера) ,которого присобачишь к роуту) мы сейчас говорим о генерации множества роутов чтобы "раз-раз и много по феншую"

**kirill.mokevnin** Вот да, антон о каких-то других вещах говорит

**kirill.mokevnin** Роутинг с данными не связан

**Ula T** @ReDBrother все же pipelines лучше доносит идею, потому что это реально труба из функций, которую проходит запрос перед тем как попасть в обработчик

**Anton** то есть грубо говоря в теле запроса кроме полей будет еще, что то типо вот такого
Content-Type: multipart/form-data; boundary=---------------------------9051914041544843365972754266
Content-Length: 554
-----------------------------9051914041544843365972754266
Content-Disposition: form-data; name="text"
text default
-----------------------------9051914041544843365972754266
Content-Disposition: form-data; name="file1"; filename="a.txt"
Content-Type: text/plain
Content of a.txt.
-----------------------------9051914041544843365972754266
Content-Disposition: form-data; name="file2"; filename="a.html"
Content-Type: text/html
<!DOCTYPE html><title>Content of a.html.</title>
-----------------------------9051914041544843365972754266--

помимо полей ФИО юзера и т.д

**kirill.mokevnin** так а роутинг то тут причем? с такой же легкостью это можно делать только в фениксе

**Anton** я просто пытаюсь понять, раз получается, что сгенерировал раз и получил уже готовый меджик, то какие варианты работы он покрывает

**Dmitriy Bataev** Бизнес логику магией не сделаешь.

**Ula T** Роутинг не генерирует обработчиков

**Anton** то есть имея роут, что я могу с ним делать

**Zahar Steblovskiy** по одному роуты не создавать - вот что

**kirill.mokevnin** то, что ты описываешь, не имеет связи с роутингом

**Zahar Steblovskiy** 🙂  пока только это, а логику по-прежнему ручками пилить, ручками вот этими золотыми 

**Anton** то есть просто сгенерируется конфиг файл в котором будет списочек готовых роутов? а дальше я сам уже контроллеры и вьюхи делаю?

**Dmitriy Bataev** И не только, он весь пайплайн мvc тебе заскафолдит.

**kirill.mokevnin** погоди, никто ни разу не говорил, что мы за тебя приложение пишем. мы обсуждаем РОУТИНГ ПЩП Щ. роутинг - это роутинг, он не связан с обработкой ваще никак

**Anton** видимо у меня подмена понятий произошла

**kirill.mokevnin** погугли на гитхабе библиотеки для роутинга, чтобы понять, что такое роутинг
так окей, для всех остальных по роутингу понятно или надо добавить?

Irina [http://blog.firsthand.ca/2011/10/rails-is-not-your-application.html](http://blog.firsthand.ca/2011/10/rails-is-not-your-application.html) 🙂 

**Vova Bortniak** а где связывается роутинг с обработчиками?

**kirill.mokevnin** convention over configuration. нигде, это соглашение. выше был вывод с примером

Name             Verb   URI Pattern                       Pipeline Controller#Action
apiUsers         GET    /api/users                        api      api/users#index
buildApiUser     GET    /api/users/build                  api      api/users#build
apiUsers         POST   /api/users                        api      api/users#create
apiUser          GET    /api/users/:id                    api      api/users#show
editApiUser      GET    /api/users/:id/edit               api      api/users#edit
apiUser          PATCH  /api/users/:id                    api      api/users#update
apiUser          PUT    /api/users/:id                    api      api/users#update
apiUser          DELETE /api/users/:id                    api      api/users#destroy
root             GET    /                                 browser  root#default
users            GET    /users                            browser  users#index
buildUser        GET    /users/build                      browser  users#build
users            POST   /users                            browser  users#create
user             GET    /users/:id                        browser  users#show
editUser         GET    /users/:id/edit                   browser  users#edit
user             PATCH  /users/:id                        browser  users#update
user             PUT    /users/:id                        browser  users#update
user             DELETE /users/:id                        browser  users#destroy
buildSession     GET    /session/build                    browser  session#build
sessions         POST   /session                          browser  session#create
session          GET    /session                          browser  session#show
editSession      GET    /session/edit                     browser  session#edit
session          PATCH  /session                          browser  session#update
session          PUT    /session                          browser  session#update
session          DELETE /session                          browser  session#destroy
posts            GET    /posts                            browser  posts#index
buildPost        GET    /posts/build                      browser  posts#build
posts            POST   /posts                            browser  posts#create
post             GET    /posts/:id                        browser  posts#show
editPost         GET    /posts/:id/edit                   browser  posts#edit
post             PATCH  /posts/:id                        browser  posts#update
post             PUT    /posts/:id                        browser  posts#update
post             DELETE /posts/:id                        browser  posts#destroy
postComments     GET    /posts/:post_id/comments          browser  posts/comments#index
buildPostComment GET    /posts/:post_id/comments/build    browser  posts/comments#build
postComments     POST   /posts/:post_id/comments          browser  posts/comments#create
postComment      GET    /posts/:post_id/comments/:id      browser  posts/comments#show
editPostComment  GET    /posts/:post_id/comments/:id/edit browser  posts/comments#edit
postComment      PATCH  /posts/:post_id/comments/:id      browser  posts/comments#update
postComment      PUT    /posts/:post_id/comments/:id      browser  posts/comments#update
postComment      DELETE /posts/:post_id/comments/:id      browser  posts/comments#destroy

когда мы запускаем в терминале команду `npx nodos routes`, то мы видим список всех роутов, список хелперов для генерации урлов, пайплайн и собственно контроллеры/экшены справа. посмотрите на эту таблицу еще раз внимательно

**Zahar Steblovskiy** не нравится мне это слово "pipeline" - все остальное понятно 😃 

**Anton** пипелина

**kirill.mokevnin** пайплайн это стандартизированное слово. ты знаешь про пайплайны в языках или в шеле?

lala | lala | lala
one |> two |> …

**Zahar Steblovskiy** а в этом контексте это что? вход?

**kirill.mokevnin** тоже самое. это концепция

**Irina** миддлвары?

**Zahar Steblovskiy** где задаётся пайплайн?

**kirill.mokevnin** в нашем случае списком мидлвар

**Zahar Steblovskiy** вооот, ясн

**Vova Bortniak**
apiUser          PATCH  /api/users/:id                    api      api/users#update
apiUser          PUT    /api/users/:id                    api      api/users#update
на patch и put один и тот же метод `update`?

**kirill.mokevnin** там косяк

**Vova Bortniak** принято

**Ula T** Какой? В рельсах так же вроде 🤔 

**aelaa** по смыслу не совсем, но в рельсах да, так

**Zahar Steblovskiy** согласно этому [https://guides.rubyonrails.org/routing.html#resources-on-the-web](https://guides.rubyonrails.org/routing.html#resources-on-the-web) = косяка нет

**Ula T** Ну все, какие тогда претензии?

**aelaa** просто метод replace нужен почти никогда

**Vova Bortniak** @lazycoder тогда в чём смысл генерить два маршрута?

**Zahar Steblovskiy** просто по феншую никто не юзает patch как надо) https://symfonycasts.com/screencast/rest/patch

**aelaa** put, не patch

**kirill.mokevnin** здесь объединением с помощью специального оператора

`pipelines:`
  `browser:`
    `- checkMigrations`
    `- handleDbErrors`
    `- protectFromForgery`
    `- setCurrentUser`
    `- fetchFlash`

**Zahar Steblovskiy** отлично

**kirill.mokevnin** сразу очевидно через что пройдет наш экшен

**Artem Rakov** Вопрос про базу. Не вижу нигде, где создаются миграции или создаются ли вообще. Это в планах?

**kirill.mokevnin** кстати Захар, вот тут как раз можно сравнить с симфони. там можно вот так просто нагенерить разных наборов мидлвар и цеплять их к разным маршрутам? наборам маршрутов. с базой пока хуже всего, я уже две orm сменил и щас третья будет [https://mikro-orm.io/](https://mikro-orm.io/)
надеюсь на ней остановимся, если зайдет, то сгенерить миграции и все остальное будет делом пяти секунд

**Ula T** Не напоминай смену ОРМ, много нервных клеток потрачено)

**Zahar Steblovskiy** просто мидлвары в симфони в роутах не отображается, ищи сам что называется :D 

**kirill.mokevnin** но я надрочился делать это за пол дня. так что мне что одна что вторая. щас третью поставлю

**Anton** с чем связаны такие метания по разным ОРМам?

**kirill.mokevnin** с тем же, почему мы делаем новый фреймворк

**Ula T** Но мы не будем делать свой ОРМ

**kirill.mokevnin** открываешь ишьюсы в каждой из них, и там везде “проект покинут, у меня нет времени, автор мудак делает херню”

**Anton** типо много, но долго не живут и быстро забрасываются?

**kirill.mokevnin** я уже не говорю про сами орм, как они работают и выглядят. опять же нет некой стройной экосистемы, где был бы стандарт. каждый сам пилит. в итоге это какая то ловушка

**Irina** С Objection.js та же проблема?

**kirill.mokevnin** да( там еще и интерфейс у нее плохой. очень неудобная. но ребят радость есть, новая орм очень вкусная. я прямо обрадовался 

**Ula T** К sequelize нельзя подпускать никого даже на пушечный выстрел

**Dmitriy Bataev** А злые ребята с хекслета в 2017 на нем заставляли писать проект;)

**Ula T** Не напоминай)

**kirill.mokevnin** и мы страдали не меньше!

**Vova Bortniak** а что так?

**Ula T** @Vova ты пробовал с ним работать? Начинаю от скрещивания его с кодом, заканчивая боилерплейтом и интерфейсами, там все плохо

**Vova Bortniak** разве если немного тыкал

**Dmitriy Bataev** Даже hibernate в джаве выглядел лучше, на мой вкус.

**Artem Rakov** А как ты понимаешь хорошая орм или нет?

**kirill.mokevnin** наметан глаз че сказать) ладно, про базу особо говорить нечего, это мой крест и я его добью

**Irina** а в 4 проекте кажется objection остался

**kirill.mokevnin** да, если mikro зайдет то поменяем и 4 проект
окей, поехали дальше?

**Artem Rakov** Есть планы всякие штуку для view делать? тип как action_view

**Irina** возможно поэтому в ноду тащат монгу 🙂 

**kirill.mokevnin** вот как раз вью самая такая тема куда можно прикладываться. но давайте сначала посмотрим конфигурацию v
[https://github.com/nodosjs/nodos/tree/master/example/config](https://github.com/nodosjs/nodos/tree/master/example/config)
изучите плс application.js и файлики внутри envrionments/
кстати у нас есть экстеншен с вебпаком, так что считайте что оно из коробки. вебпак сам стартует при старте нодоса. естественно там настроено крутое логгирование и из коробки тесты, которые сами все делают. тестирование маршрутов без поднятия сервера. автоматический откат транзакции. нет только фикстур и фабрик, но оно придет с новой орм

**Anton**
export default async (app) => {
  app.addExtension(nodosDb);
  app.addExtension(nodosView);
};
тут только Nodos'овские экстеншены регистрировать можно?

**kirill.mokevnin** да, потому что это по сути конфигураторы самого nodos. они внутри добавляют в него генераторы, плагины и много чего еще

**Anton** а как зарегать, что то своё, чтоб прокидывалось в контроллеры потом например?

**Ula T** но никто не мешает написать свои по образу и подобию

**kirill.mokevnin** щас покажу

**Artem Rakov** Это типо как railtie подгружаются в рельсе?

**kirill.mokevnin** похоже да

**Anton**
  addDependency(name, value) {
    log('addDependency', name);
    this.container[name] = value;
  }
похоже на то, что я искал

**kirill.mokevnin** там прямо в example ты можешь посмотреть как оно используется

**Ula T** В проблему прежних ОРМ тоже входила кривые фикстуры или их отсутствие

**kirill.mokevnin** обратите внимание на то что в конфиг там передается app. app по сути объект приложения, именно в него собирается наше приложение при старте. там внутри все и хранится

**Irina** а в основе фреймворка же используется fastify?

**Ula T** Да

**kirill.mokevnin** и оно может напрямую обрабатывать запросы без сервера (спасибо fastify). да, тоже хотел сказать что в ядре фастифай

**Irina** его расширения не совместимы с нодосом?

**kirill.mokevnin** мы естественно не полные кретины и не пишем все с нуля. все это базируется на на fastify. все что можно подключить к fastify можно подрубить и к nodos. сам app это объект данного класса [https://github.com/nodosjs/nodos/blob/master/packages/nodos-core/lib/Application.js](https://github.com/nodosjs/nodos/blob/master/packages/nodos-core/lib/Application.js)
собственно тут ответы на все вопросы. здесь же видно, как можно расширять нодос. например если нужно добавить зависимость во все контроллеры то app.addDependency(name, value).  и все. DI-контейнер для убогих

**Dmitriy Bataev** Кстати про экстеншены, webpack 5 починили? А то hexlet-editor без него совсем никуда.

**kirill.mokevnin** хм, внутри нодоса сейчас точно все работает. глянь плс какая там версия вебпака

**Artem Rakov**
  "dependencies": {
    "webpack": "^5.26.3",
    "webpack-cli": "^4.5.0",
    "webpack-merge": "^5.7.3"
  }

**Dmitriy Bataev** Речь про hexlet-editor

**kirill.mokevnin** Если в нодосе пятая, значит я починил

**Dmitriy Bataev** Она вроде и раньше была 5ой. Короче, я потом проверю и скину скрин ошибки, если она вновь появится. Там с версией всё в порядке было, просто не со всеми плагинами самого вебпака работал он корректно.

**Anton** Хм, а можно как то жизненным циклом зависимостей в контейнере рулить?

**kirill.mokevnin** Это проблема специфичная для джавы и дотнета. Здесь такого нет. расскажи кейс и я скажу почему ты не прав

**Anton** То есть тут нет необходимости например делать новый экземпляр под каждый запрос?

**kirill.mokevnin** Ну вот приведи кейс, где такое могло бы понадобится
а теперь давайте попробуем че нибудь сделать, запустите у себя `npm init @nodosjs ./superproject`
в нодосе как и в рельсах зашито сразу 3 энвайрмента. в application.js идет общая конфигурация, в envrionments/<name>.js она дополняется тем что нужно для конкретной среды. например вебпак в продакшене не нужен, поэтому он там не добавляется

development/production/test

в каждой среде по разному работают разные штуки, все это определяется настройками. например кеширование классов

**Anton** что-то всё сломалось

**kirill.mokevnin** одна из фишек нодоса, это поправил файл (не конфигурацию) нажал f5 и увидел результат сразу. не надо прикручивать всякие наркомакнские nodemon. которые рестартят все приложение на каждое изменение! это ад конечно как щас разрабатывают бекенды на ноде

**Anton**
nodos server
nodos.js <command>
Commands:
  nodos.js new <appPath>  Create new Nodos application
Options:
  --help     Show help                                                 [boolean]
  --version  Show version number                                       [boolean]
Unknown argument: server

**kirill.mokevnin** npx nodos server?

**Anton**
npx nodos server
nodos.js <command>
Commands:
  nodos.js new <appPath>  Create new Nodos application
Options:
  --help     Show help                                                 [boolean]
  --version  Show version number                                       [boolean]
Unknown argument: server

**kirill.mokevnin** а стоп. там все работает, это просто мы не дописали немного доку вывод. сделай `npm install`. после этого заработает

**Anton** да, теперь всё ок, кучу деприкейтид пакетов только накидало

**kirill.mokevnin** в ноде так всегда. это к нодосу не относится. мне для этого пришлось похачить конечно внутри

**Artem Rakov** А что ты делал? Где это можно посмотреть

**kirill.mokevnin** грепни по слову cache. кстати подпишитесь на #hexlet-js-framework там все апдейты по проекту
[https://github.com/nodosjs/nodos/blob/master/example/app/controllers/users.js#L3](https://github.com/nodosjs/nodos/blob/master/example/app/controllers/users.js#L3) еще одна фишка нодоса это соглашения в темплейтах 
посмотрите что тут не указывается то место где они хранятся. расположение контроллера + имя экшена автоматом определяют имя темплейта и его местонахождение. поэтому в конце обработчика просто: `response.render({ users });]`
users окажется в шаблоне. в отличии от рельс тут явная передача данных в шаблон. в отличии от феникса она сделана красиво, так как у нас есть сокращенный способ определения объектов. без наркоманских `{ users: users }`. на целый экран

**Ula T** или django. laravel

**kirill.mokevnin** да, в целом js такая штука, на которой можно написать шикарный фреймворк

**Ula T** боль питона в том, что там надо прямо строчками писать ключи
`{ 'users': users }`

**kirill.mokevnin** который будет лучше почти по всем показателям все остальное (кроме эликсира по явному управлению стейтом к сожалению и руби в плане дсл)

**Irina** но в джс же тоже можно затащить стейт-машины? xstate?

**kirill.mokevnin** это да, но xstate не нужен. он для фронта. только я говорил не про стейт машины. а про стейт самого фреймворка. в js все на мутациях в мидлварах. это довольно плохо, даже в php не так

**Irina** а как правильно в эликсире нужно смотреть? 🙂 

**kirill.mokevnin** ну тут не в элексире, тут скорее просто опыт работы в фп языках где нельзя менять данные

**Irina** а можно пример из кода, а то я кажется не совсем поняла о чём речь?

**kirill.mokevnin** ну тут нужно концептуально понимать скорее. код тот тот же самый. просто тут везде мутации. там их нет вообще. это так не объяснить

**Irina**
`this.extensions.push([extension, options]);`
`this.middlewares[middlewareName] = filepath;`
ты про такие мутации?

**kirill.mokevnin** да конечно. ты просто все время меняешь приложение по ходу дела
дальше, из интересного еще это команды
@lazycoder какую там команду надо вводить?) покажи вывод плс

**Ula T** опять роуты?)

**kirill.mokevnin** список команд

**Ula T** 
➜  example git:(master) ✗ nodos --help
nodos <command>
Commands:
  nodos console  run console
  nodos server   run server                                         [aliases: s]
  nodos routes   display routes
Options:
  --help     Show help                                                 [boolean]
  --version  Show version number                                       [boolean]

Там хелпер встроенный

**kirill.mokevnin** а генераторы он так не показывает? в общем тут будет тьма команд на все случаи жизни, это стандартная штука для работы в рельсах. кроме того, тут куча генераторов. можешь показать генерацию контроллера? и самая шикарная фишка рельс это консоль

 example git:(master) npx nodos console
> app.get('/')
Chain {
  option: { method: 'GET', url: '/', headers: {}, payload: null },
  dispatch: [Function (anonymous)],
  _hasInvoked: false,
  _promise: null
}
> query: BEGIN TRANSACTION
query: SELECT * FROM "sqlite_master" WHERE "type" = 'table' AND "name" IN ('post', 'user')
query: SELECT * FROM "sqlite_master" WHERE "type" = 'index' AND "tbl_name" IN ('post', 'user')
query: SELECT * FROM "sqlite_master" WHERE "type" = 'table' AND "name" = 'typeorm_metadata'
query: CREATE TABLE "post" ("id" integer PRIMARY KEY AUTOINCREMENT NOT NULL, "title" varchar NOT NULL, "body" text NOT NULL)
query: CREATE TABLE "user" ("id" integer PRIMARY KEY AUTOINCREMENT NOT NULL, "email" varchar NOT NULL, "firstName" varchar NOT NULL)
query: COMMIT
[1616961726823] INFO (43350 on Kirills-MacBook-Pro.local): incoming request
    req: {
      "method": "GET",
      "url": "/",
      "hostname": "localhost:80",
      "remoteAddress": "127.0.0.1"
    }

Просто представьте что тут происходит

**Ula T**

![nodos команды](https://i.imgur.com/NtIfJJA.png)

**aelaa**
`aelaa@wh-j ~/projects/temp/superproject $ nodos generate controller users                                                                                                                    `
`...`
`Неизвестные аргументы: generate, controller, users`

**Ula T** @aelaa а ты сделал npm install?

**aelaa** после npm install
`fastify not found, proceeding anyway`
`Nodos installed, but there is no application.js file`
`Cannot find module '/Users/aelaa/projects/temp/superproject/config/environments/[object Object].js'`

из корня только что сгенерированного проекта запускаю. разобрался, конфликт версий случился)

**Ula T** Фух, я только голову ломал что за хрень

**kirill.mokevnin** консоль в которой полный доступ к приложению и можно делать все что угодно, просто из консоли - создавать сущности в базе, делать запросы

**Anton** Похоже на то, что Кирилл из базы селектит что-то 🙂 

**kirill.mokevnin** не я селекчу, посмотри, что я сделал, какую команду выполнил
`> app.get('/')` внутри репла, попробуй у себя локально зайди `npx nodos console` и поизучай app

**Ula T** repl для твоего приложения

**Anton** удобненько, но, в реалиях SSRа где такое может пригодится?

**Ula T** Какие реалии SSR?

**Irina** во время разработки?

**Anton** да, но если я вьюшку запрошу

**kirill.mokevnin** рубисты в таком репле проводят очень много времени. здрасте приехали. вот тебе надо пойти быстро в базу создать пять юзверей для тестов? или походить по конкретному юзеру посмотреть связи. как ты это делать будешь? пойдешь селекты делать в базу?

**Anton** не. тут спору нет. это удобно

**kirill.mokevnin** речь только про это

**Anton** я про вьюшки спрашиваю

**kirill.mokevnin** вьюшки тут не нужны. в основном в репле работа с сущностями, хелперами, ну и самим руби, если надо потыкаться. как видите уже много чего есть. но еще больше нет. нет генератора форм и большого числа хелперов. все знают что такое вью хелперы?
[https://guides.rubyonrails.org/action_view_helpers.html](https://guides.rubyonrails.org/action_view_helpers.html)
например маршруты
`user_path(user)`

**Anton** хелперы тут имеется ввиду некий объект, который позволяет тебе сгенерировать разметку или получить маршрут до экшена на контроллере?

**kirill.mokevnin** почему объект? тут ни лайвтайма ни идентификации. это просто тупые функции

**Anton** Типо вот поле модели с типом дата, а хелпер-функция тебе сразу под неё формирует пикер соответсвующий например? почему объект?
по привычки пытаюсь найти корреляцию с похожими терминами в асп 🙂 

**kirill.mokevnin** ну это ж булшит чистой воды. у тебя по своей сути хелпер это просто действие, тут нет никакого состояния. ты ведь ооп понимаешь в целом а не асп-ооп?

**Anton** стараюсь внести ясность проходя ООП на Хекслете

**kirill.mokevnin** ага, потом можно будет поговорить про то, что такое объект и где они берутcя.
в рельсе сгенерирует урл на юзера. почему так а не просто ручками?
time_ago_in_words(3.minutes.from_now) # => 3 minutes
distance_of_time_in_words(Time.now, Time.now + 15.seconds)
# => less than a minute
distance_of_time_in_words(Time.now, Time.now + 15.seconds, include_seconds: true)
# => less than 20 seconds
number_to_human_size(1234)    # => 1.2 KB
number_to_human_size(1234567) # => 1.2 MB
number_to_percentage(100, precision: 0) # => 100%

и так далее. в рельсе все это из коробки

1.11.1 sanitize
This sanitize helper will HTML encode all tags and strip all attributes that aren't specifically allowed.
sanitize @article.body

strip_links('<a href="https://rubyonrails.org">Ruby on Rails</a>')
# => Ruby on Rails

<%= button_to "Sign in", sign_in_path %>
<%= button_to "Sign in", sign_in_path %>
Copy
would roughly output something like:
<form method="post" action="/sessions" class="button_to">
  <input type="submit" value="Sign in" />
</form>

просто куча разных штук, которые нужны в типичной веб разработке
типа `truncate article.body, length: 70` 

[https://github.com/nodosjs/nodos/tree/master/packages/nodos-view-extension/lib](https://github.com/nodosjs/nodos/tree/master/packages/nodos-view-extension/lib) вот здесь они и будут храниться плюс хелперы для генерации html

**Ula T** Вот пример применения хелпера в консоли (правда немного криво)
> app.get(app.router.route('users'))
Chain {
  option: {
    method: 'GET',
    url: 'http://localhost:8080/users',
    headers: {},
    payload: null
  },
  dispatch: [Function: bound lookup],
  _hasInvoked: false,
  _promise: null
}
> [1616962246875] INFO (8582 on LazyMac.local): incoming request
    req: {
      "method": "GET",
      "url": "/users",
      "hostname": "localhost:8080",
      "remoteAddress": "127.0.0.1"
    }
    reqId: "req-3"
query: SELECT "User"."id" AS "User_id", "User"."email" AS "User_email", "User"."firstName" AS "User_firstName" FROM "user" "User"
[]

**kirill.mokevnin** [https://github.com/sindresorhus/create-html-element](https://github.com/sindresorhus/create-html-element) типа такого, но лучше [sindresorhus/create-html-element](sindresorhus/create-html-element)
потом нужна поддержка i18n для управления строками (подробно тут не остановлюсь, это отдельная тема). отдельно нужен генератор форм как я выше показывал в рельсе, который делает все сам и интегрирован с сущностямии orm (поэтому так важно взять хорошую орм)

**Anton** очень похоже на вот такое в реалиях асп `@Html.AntiForgeryToken()`

**kirill.mokevnin** [https://api.rubyonrails.org/v6.1.3/classes/ActionView/Helpers/TagHelper.html](https://api.rubyonrails.org/v6.1.3/classes/ActionView/Helpers/TagHelper.html) вот кучка хелперов

**Anton** видимо  кто-то  у кого-то решил перенять подход

**Vova Bortniak** Node on Rails больше подходит 

**Artem Stepanenko** Jails )

**kirill.mokevnin** асп из рельс много взяла да, с jails конечно смешно бы получилось

**aelaa** это же механизм изоляции приложений в bsd

**kirill.mokevnin** ну в первую очередь это тюрьмы 😄 
Is ASP.net [MVC a direct copy of Ruby on Rails concepts](https://stackoverflow.com/questions/2842601/is-asp-net-mvc-a-direct-copy-of-ruby-on-rails-concepts/2842617)

**aelaa** сразу понятно, что разработчики русские

**kirill.mokevnin** Should ASP.NET MVC developers really learn Ruby on Rails ...https://stackoverflow.com › questions › should-asp-net-...
3 answers
Jul 5, 2009 — I would disagree that ASP.NET was inspired by RoR. Not Urgent-Not Important. That said I have used RoR and its great, but it will not help you ...
Is there an equivalent to ASP.NET Web API in the ...
6 answers
Mar 23, 2012
Is there a .NET equivalent for Groovy and Grails or ...
9 answers
Jul 2, 2009
Moving towards Ruby on Rails from ASP.NET ...
5 answers
Dec 3, 2008
Ruby on Rails vs ASP.NET MVC 3 for a .NET Guy ...
4 answers
Jun 23, 2011
More results from stackoverflow.com

 Jan 11, 2021 — ASP.NET is an open source, cross-platform web application framework, which makes programming web applications easier. It does this by following convention over configuration approach, which was invented and popularized by Ruby on Rails framework [1]. ... ASP.NET runs on C# programming language.

насмешили конечно, учитывая то сколько в asp.net надо делать руками и конфигурить. окей, в общем если коротко то вот. на самом деле там больше всего. видите сколько успели на программировать. в целом оно сейчас уже способно работать по полной. на нодосе уже удобнее создавать приложения. но! зиро документейшен

**Artem Stepanenko** Даже жалко, что я не умею в js (пока)

**kirill.mokevnin** собственно ребят, кто говорит что “я ваще ниче не понимаю“, самое простое что можно сделать это поднять и настроить сайт для доки, там у нас уже стоит движок от фейсбука. хороший на нем написано https://mikro-orm.io/ нам надо сделать минимум две доки.
getting started. в котором написано как с нуля установить все и сгенерировать что нибудь простое и тут же запустить. и вторая это описание работы роутинга. дальше есть еще куча всего, типа описание хелперов. часть вещей будет генериться на основе доки jsdoc. которую тоже надо написать с примерами. дальше нужны типы для typescript (прямо внутри). чтобы оно подсвечивало и дополняло все

**Irina** для внешнего использования?

**kirill.mokevnin** ага для всяких tsserver

**Anton** У меня общий концептуальный вопрос возник. А зачем вообще вот это всё? Какие плюсы в таком фреймворке в реалиях ноды?
В целом смотря на экосистему вокруг ноды возникает резонный вопрос, почему раньше никто не сделал, что то подобное если у ноды большое комьюнити. Наверное есть какие то причины почему на ноде такая ситуация сложилась?

**kirill.mokevnin** причины есть конечно и они не в том что всем хорошо. ты легко увидишь это если загуглишь. ты знаешь что в кложе или в той же ноде миллион вещей утащили с рельсы? а когда не утащили, то было хорошо? экосистемы развиваются как раз маргиналами. теми кто пришел из других экосистем или работает с ними. все стоят на плечах гигантов. на ноде пишут много и все страдают адово. как мои личные знакомые/кого собеседую/кого консалчу так и посмотри что пишут в сети. так вот в ноде мало людей которые видели хорошо (это видно по разговорам насколько люди не понимают простых штук). а из тех кто есть не берется за написание таких фреймворков. а кто берется один не справляется
[https://github.com/adonisjs/core](https://github.com/adonisjs/core) вот посмотри, этот фреймворк делает почти все из того что я тут описал

многое делает через одно место ,но пытается

 AdonisJs is a fullstack Web framework with focus on ergonomics and speed . It takes care of much of the Web development hassles, offering you a clean and stable API to build Web apps and micro services.

**Artem Stepanenko** Звезд зато сколько уже

**kirill.mokevnin** [https://github.com/adonisjs/core/issues/2097](https://github.com/adonisjs/core/issues/2097)

Let me join in thanking!
Adonis 5 with lucid - The best framework ever!
Wish you great mood and energies to continue developing.

люди тащатся. но! плашка “вышла 5 версия!” висит три года. он писал что нет времени. плюс с моей позиции там много архитектурных косяков. он местами пошел вообще не туда. да и опять же, это один человек который че то там пилит после работы (а у нас таки есть ресурсы). короче редкий кейс, когда можно что то сделать мирового масштаба. и оно горит у всех. ну и что важно, я за это взялся хорошо понимая объем работы и полностью представляя то как оно устроено. потому что съел на этом собаку

**Anton** я немного про другое пожалуй
если нужна работа с железом на прямую - то тут С++
если веб - тот тут много зрелых вариантов, Рельсы, Джанга, ASP :kekeke:
что даст нода такого, чего нету в более зрелых собратьях?
Не будет ли это попыткой сделать крутой инструмент, который потонет в реалиях ноды?
Не является ли сама нода сдерживающим фактором развития такие фреймворков на ней?

**kirill.mokevnin** я напомню что на ноде было уже 1000 микрофреймворков и появился fastify который за пару лет с нуля дошел до 20 тыщ звезд и огромное комьюнити

**Irina** я напомню что на ноде было уже 1000 микрофреймворков и появился fastify который за пару лет с нуля дошел до 20 тыщ звезд
когда у меня на собесе спрашивали про ноду, я рассказывала, что имела дело с koa и fastify, а у меня в ответ спрашивали: а почему вы такие неизвестные фреймворки выбрали? 🙂 

**Artem Rakov** Звучит круто, Кирилл. Постараюсь помочь , чем смогу 🙂 

**kirill.mokevnin** плюс дикая популярность js, что из коробки позволит ему стать более предпочительным выбором через django/rails. При всей моей любви к рельсам, я бы легко свичнулся на тот же nodos, если бы у него была подобная экосистема и фичи. как так? а вот так, потому что в ноде полная задница. о, а  вот это отличный вопрос, асинхронность. ты знаешь хоть один полноценный асинхронный фреймворк для приложений с кучей бизнес логики? можно открыть ишьюсы рельс/джанги/пхп и увидеть там миллионы вопросов и огромные переписки. это нерешаемая боль. синхронные рантаймы и синхронные фреймворки приводят к тому, что для нормальной асинхронности считай что надо писать все с нуля и оно будет другое, нода тут рвет просто всех (вместе с го и эликсиром, но нода таки это js)

**Dmitriy Bataev** Фронтенд интегрировать в другие экосистемы это огромная боль.

**kirill.mokevnin** единственное такое решение это феникс из вменяемого, но он всегда останется нишевым

**Ula T** Слушай, асинхронность из коробки может убрать отдельные воркеры (sqs, celery)?

**Ula T** Чуть подумал, думаю не

**kirill.mokevnin** ну а как они тебе помогут чат сделать например? или стримить файлы? вот мне щас надо тяжелый файл отдавать с рельсы

**Ula T** Да, согласен

**kirill.mokevnin** это сразу жопа. а быстрое апи? у тебя рельса выдает 20 запросов в секунду это если очень постараться. как и любой другой фреймворк на пхп питоне и так далее. а тут у тебя просто адовая скорость

**Anton** но нода под капотом это всё равно браузерный движок, пусть и на стероидах. Не мешает это легаси ей?

**kirill.mokevnin** нет, в ноде под капотом никакой связи с браузером

**Ula T** Рубисты скажут что есть ханами, но это не полноценный фреймворк олл инклюзив

**kirill.mokevnin** это браузеры используют движки. чтобы добавить туда “браузер”. движок ноды это просто интерпретатор, хороший интерпретатор

**Dmitriy Bataev** v8 движок отвязан от браузеров, да.

**Vova Bortniak** Так а в чём нода рвет го?

**Ula T** Спустя несколько лет Кирилл перепишет hexlet-basics во второй раз и на нодос 😄 

**kirill.mokevnin** го ужасный язык как это ни странно

**Vova Bortniak** В плане?

**kirill.mokevnin** в плане как язык. сначала нужно посмотреть в его историю, что это язык plan9 который был создан очень давно, оочччееень давно. и потом переименован. на нем физически невозможно писать нормальные приложения со сложной бизнес логикой. про это тоже отдельно можно много говорить

**Irina** а какие задачи решает асинхронность на бэкенде? обращение к базе данных?

**kirill.mokevnin** асинхронность это IO. http, файлы, база. это стейт в памяти. это вебсокеты. про го давайте отдельно, но чтобы просто подвести черту, на го не может появиться фреймворк уровня рейлс. го это нишевая штука на которой круто писать сетевые демоны/прокси. системные вещи типа докера, но не erp/crm системы. проблема именно в самом языке. вы знаете, почему nginx адски быстрый а apache нет? почему nginx решил проблему 10k, а apache нет? почему в апаче есть проблема медленных клиентов (вы в курсе про нее?). а в nginx нет?

**Artem Rakov** расскажи. не в курсе

**kirill.mokevnin** [https://www.brianstorti.com/the-role-of-a-reverse-proxy-to-protect-your-application-against-slow-clients/](https://www.brianstorti.com/the-role-of-a-reverse-proxy-to-protect-your-application-against-slow-clients/)
не могу не напомнить что “учите операционки и сети”, у нас в курсе про это рассказывается немного, про веб разработку на php

**Artem Rakov** не успеваю все учить(

**kirill.mokevnin** да ну один раз книгу прочитаешь и сразу ответы на половины вопросов. в общем nginx асинхронный, это позволет не блокироваться. а интернет это сеть. то есть всегда IO

**kirill.mokevnin** соответственно на node.js пропускная способность будет на порядки!!! больше чем в любом синхронном языке. вы знаете что такое soft realtime? попробуйте сделайте чат (любой вебсокет) или игрушку (хоть кодбатл) на rails/django/laravel. это физически невозможно и не будет возможно.

**Vova Bortniak** Ок, если не проводить параллели с рельсами, есть вон nest.js, щас вроде берут.

**kirill.mokevnin** угу, берут, опять же потому что не видели другого. я всегда шучу что можно взять от бекенд фреймворка, который вдохновлялся angular. да на нем можно писать, но он построен по очень другим принципам

**Dmitriy Bataev** Прошу. Только не ангуляр...

**Evgeniy Kulshan** А что не так с ним?

**Dmitriy Bataev** Так парадигма там, с упором на бизнес логику. И как всегда все это реализовано костыльно и неудобно.

**kirill.mokevnin** его делали джависты 😄  а вообще про это тоже в сети много, рекомендую у климова посмотреть

**Eldar Babaev** Есть яркие примеры что сделано "костыльно"? Удобство вещь субъективная

**Dmitriy Bataev** [https://github.com/angular/angular/issues/13590](https://github.com/angular/angular/issues/13590)

**Eldar Babaev** Так можно любой ишшью взять и тыкать туда носом.

**kirill.mokevnin** вот то что мы выше обсуждали, там вообще все другое. и да одного фреймворка не будет, в php мире как минимум три активно использующихся топовых фреймворков. и еще кучка по меньше. от неста народ страдает (тот кто сечет фишку) и фреймворк с альтернативной архитектурой и идеологией будет в тему. плюс nodosjs js first (а не ts). но естественно с типами для того чтобы можно было юзать все прелести статики даже в js)

**Artem Stepanenko** Короче, ещё немного, и Кирилл продаст нодос даже тем, кто не умеет в js

**kirill.mokevnin** я скорее не нодос продаю, а понимание происходящих процессов

**Ula T** Он с маркетологами переобщался

**kirill.mokevnin** чтобы у вас в голове была картинка того как бывает вообще. потому что большинство разработчиков сидят по своим узким направлениям и конечно им сложно понимать что хорошо и что плохо. когда не с чем сравнивать. видеть альтернативы. понимать причинно следственную связь. частая ситуация – разработчик что-то делает и думает что сложно потому что так надо (это разница между случайной и необходимой сложностью) а на самом деле сложно потому что инструмент/подход кривой, но он это не может отрефлексировать, тут нужен кто-то кто мыслит за пределами коробки (экосистемы/фреймворка)

**Artem Stepanenko** Кажется это из серии, почему важно знать 2 и больше языков. Чтоб видеть шире и тут.

**kirill.mokevnin**
In recent years, thanks to Node.js, JavaScript has become the “lingua franca” of the web for both front and backend applications. This has given rise to awesome projects like Angular, React and Vue, which improve developer productivity and enable the creation of fast, testable, and extensible frontend applications. However, while plenty of superb libraries, helpers, and tools exist for Node (and server-side JavaScript), none of them effectively solve the main problem of - Architecture.
то есть глобально нест создается как апи бекенд для фронтенд фреймворков

плюс тайпскрипт. все что делается внутри делается только под это

**Ula T** Не просто языков, а парадигм

**Vova Bortniak** Я пишу на ноде, последние 10 мес на inversify, где DI, IoC и вот это вот все. До того годик с express. И вот если смотреть на нодос, воообще не обычно.


**kirill.mokevnin** именно, тем более di это же просто каркасная история по технической части, это совсем не про решение типичных проблем веб разработки. типа работы с формами, роутинг, хелперы
я же вижу фреймворк как способ лабать любые классические сайты с возможностью подрубить фронт и юзать его там где надо. многие разработчики действительно уверовали что генерация html на беке это типа фуфу так не бывает, но смешно то что весь фронт сейчас двинулся именно в эту сторону

**Vova Bortniak** Ну это не удивительно, с учётом того, что девы разделились на специализации

**kirill.mokevnin** удивительно как раз то что фронт шел максимально отдельно и удалялся. а потом SSR и в конце концов полностью фронт с бека. ты знаешь про hotwire?

**Vova Bortniak** Ага, читал что-то

**kirill.mokevnin** мы недавно с соловьёвым на вебинаре обсуждали

**Irina** а hotwire на сокетах работает, за их счет обеспечивается быстрое изменение фронта?

**Anton** да, было дело

**Dmitriy Bataev** hotwire полностью повторил liveview, и да они оба на вебсокетах.

**kirill.mokevnin** htmx, hotwire, stimulus и так далее. phoenix live и уже стековерфлоу переписали на него) я уже не говорю про реальные сайты, в которых этого spa намного меньше чем думают люди. вон тот же хекслет, там фронт очень эпизодически, скорее виджеты. или гитхаб
[https://hotwire.dev/](https://hotwire.dev/) вот кстати
короче есть ниша, и есть запрос. Мне лично очень хочется войти в историю с этой штукой

**Dmitry K** Можно ещё про Java. Там асинхронности нет? Это история про медленный апач?

**kirill.mokevnin** там есть, но чтобы она была надо исползовать event loop. а в нем нельзя просто так брать и работать с синхронными инструментами. в этом смысле java тоже самое что и любые другие синхронные языки типа php. у вас в них два режима работы, либо синхронный, либо асинхронный (работают совсем другие подходы). в джаве в синхронном режиме можно запускать треды (как и в других языках), но это такая себе история мягко говоря. собственно выше в статьях про медленных клиентов это объясняется

**Anton** Вообще было бы здорово увидеть на Хекслете какой нибудь тезаурус по основным терминам которые хорошо бы погуглить

**kirill.mokevnin** что такое потоки и их порождение. [https://dev.to/lampewebdev/node-on-rails-finding-the-backend-server-exploring-nestjs-5753](https://dev.to/lampewebdev/node-on-rails-finding-the-backend-server-exploring-nestjs-5753) вот смотрите
люди ищут рельсы на ноде

**Anton** что то типо вот такого [https://roadmap.sh/backend](https://roadmap.sh/backend)

**kirill.mokevnin** ну там есть такой вопрос. другое дело что за этими словами не увидеть суть. там написано “веб сервер”, а точнее “веб сервера”. и их список и возникает ощущение что надо знать разные сервера. но их знать не надо, надо знать что такое веб сервер концептуально ,как он устроен. как связан с приложением. модели взаимодействия cgi/fastcgi

**Ula T** ОС короче

**kirill.mokevnin** модели сетевых соединений process per request/trhead per request (thread pool)/event loop (state machine)
да это все туда ближе к операционкам и сетям. ребят я не шучу когда говорю что там ответы почти на все вопросы

**Irina** в интенсиве по девопс будут подобные темы раскрыты?

**kirill.mokevnin** часть будет да. там целый урок будет про это - про операционки и сети
что такое select/epoll. собственно, если кто знает nest.js, попробуйте сделать аналог https://cv.hexlet.io/ и просто заценим сколько это займет времени. [cv.hexlet.iocv.hexlet.io](cv.hexlet.iocv.hexlet.io)
тесты кстати тоже нужно и ci настроить. если подводить итог, я про нодос не забываю и постепенно начинаю его внедрять (он уже в проектах используется некоторых) это приводит к тому что я чаще его подпиливаю. надеюсь что в течении этого года он дойдет до момента когда можно будет прямо публично его релизить. у него внутри неплохой код и архитектура, там все покрыто тестами (нормальными) и его довольно легко дебажить и разрабатывать. кода в целом немного. так что ух. но так как это все же фреймворк а не прикладное приложение, то чтобы его разрабатывать прямо в кор, то нужно иметь недюжее понимание чего куда. Хорошая новость в том, что там вокруг кора очень много задач именно во вспомогательных штуках. это как язык и его стандартная либа. типа вьюшные истории, база, вебпак/фронт. у вас кстати получилось его поставить и запустить?

**Vova Bortniak** Ну я б не назвал себя девом уровня «запилить фреймворк». Но мелочь какую-то можно

**Ula T** Да я тоже не такого уровня, но вкладываюсь в кор. Надо просто разобраться

**Vova Bortniak** @lazycoder ну я сикп только думаю начать 😅 

**Ula T** СИКП это косвенный показатель по мне. Я сам только на 2.59 упражнении

**Vova Bortniak** Даже если так, можно будет козырять, в чатиках например

**Dmitriy Bataev** Так главное просто взять и читать код, разбирать что написано. Если конечно вы знакомы с синтаксисом языка.
После чего взять задачу и решить как можете. Кирилл уже напишет всё что нужно переписать.

**Anton** да

**kirill.mokevnin** хотите заценить скафолд?

**Anton** Что для тебя является основным движетелем в выборе нодоса относительно другие языков/фреймворков?
_внутри неплохой код и архитектура, там все покрыто тестами (нормальными) и его довольно легко дебажить_
это ключевые моменты я так понимаю?

**kirill.mokevnin** это просто к слову что там нет такого типа код как придется написан. как бывает часто. и можно умереть пытаясь его понять
сделайте так npx nodos generate resource user. у вас создастся полноценный круд юзера

**Александр Пушин** Только index и create. В контроллере. и билд

**kirill.mokevnin** а точно, я не допилил)

**Dmitry K** Скиньте плиз ещё раз ссылку про медленных клиентов

Irina [https://www.brianstorti.com/the-role-of-a-reverse-proxy-to-protect-your-application-against-slow-clients/](https://www.brianstorti.com/the-role-of-a-reverse-proxy-to-protect-your-application-against-slow-clients/)

**Dmitry K** Спасибо!

**Ula T** Ну вот, у меня прежнее желание контрибьютит появилось, теперь надо время после работы находить

**Dmitriy Bataev** Ну, если hexlet-editor заведем на новой версии, то даже пользовательские фич реквесты появятся ;) 

**Ula T** И умудриться не сломаться

**Anton** да... поломки слишком дорого обходятся 😞 

**kirill.mokevnin** прочитайте на вики про 10k problem. [https://ru.wikipedia.org/wiki/C10k](https://ru.wikipedia.org/wiki/C10k)

**Anton** c10k?

**kirill.mokevnin**
> Ряд известных веб-серверов особо подчёркивают решение задачи C10k, среди таковых Nginx, Lighttpd, Cherokee HTTP Server, Tornado, Node.js, Yaws
обратите внимание что тут именно асинхронные сервера. и нода здесь записана как сервер (хотя она не сервер, но у нее встроенный модуль). апача тут нет и быть не может. ну а даже если у вас nginx а на беке что то синхронное, то nginx не поможет. в общем всем спасибо за внимание, я надеюсь что у нас соберется команда типа кодобатла и мы с ней зафигачим. с меня созвоны и наставления, прокачаетесь аки боги

**Ula T** И сделаем футболки 🙂 

**kirill.mokevnin** [https://github.com/nodosjs/nodos/tree/master/site](https://github.com/nodosjs/nodos/tree/master/site)
[https://nodosjs.github.io/](https://nodosjs.github.io/)

**Anton** забавно конечно, что node.js местами ставят на отстающие позиции в сравнении производительности асинхронных запросов
типо вот таких
![https://i.imgur.com/e10zhhI.png](https://i.imgur.com/e10zhhI.png)

**kirill.mokevnin** потому что нода это не вебсервер не забывай. а ты про это. помнишь я тебе про это говорил как раз тогда?

**Anton** да

**kirill.mokevnin** то есть когда ты понимаешь как работает нода. то для тебя должно быть очевидно что там профанация какая-то

**Anton** я как раз об этом и вспомнил

**kirill.mokevnin** потому что это физические особенности среды. асинхронные веб-сервера недосягаемы для синхронных. при условии что внутри них нет синхронных вызовов. синхронный вызов внутри по сути любую асинхронщину убивает на 100 процентов сразу. один синхронный вызов и все. это легко сделать в java/php/ruby/python. так как там случайно можно вызывать или либа вызовет. а в nodejs это надо что то нереальное делать потому что там по дефолту все асинхронно. и синхронно не напишешь. но можно заюзать какой нибудь readFileSync. и тогда попа. но это считай что нереально почти, плюс они тебе подсказывают

**Ula T** Сегодня в этом канале написали больше, чем за последние полгода

**Anton** я больше про то, что когда начинаешь гуглить по теме и много разных мнений выплывает с такими вот тестами

**kirill.mokevnin** кстати хочешь прикол, я щас посмотрел. и да действительно asp.net может быть полностью асинхронным. молодцы однако

**Anton** для не особо разбирающего тяжеловато отделить зёрна от плевел

**kirill.mokevnin** ну так это везде, ты вон возьми парадигмы. или статьи где написано что джава лучшая потому что там ооп. или что там про память думать не надо (до сих пор такие статьи пишут). или .net только на винде работает. у кого-то и руби с пхп умер

**Ula T** Мы же руби каждый день хороним. С утра встал, почистил зубы, похоронил руби, поел и работать

**aelaa** причем рабочий проект на руби

**Anton** В целом такая разношерстность и обилие разные спорных моментов (трактовок парадигм и т.д.) больше свойственно разработке прикладного ПО в целом и вебу в частности?
Интересно в системной разработке такая же ситуация

**aelaa** парадигмы - вещь скорее высокоуровневая. разношерстности-то там хватает, на графические библиотеки посмотри. а людям это все поддерживать потом. вот кстати в вебе наоборот, если мы говорим про бекенд фреймворки. то они почти все как две капли воды. все так или иначе копировали рельсы. потому что все построено вокруг простого http запроса/ответа. особо по разному не придумаешь. а вот во фронте там реально по разному. а фронт это считай любой толстый клиент. туда же мобилки/игры/десктоп

**Anton** видимо да

**kirill.mokevnin** например именно поэтому тесты встроены прямо во фреймворки. потому что там все понятно. тоже самое сделать во фронте просто нереально. кто тебя знает как ты там код организуешь

**Anton** а веб формочки кто у кого копировал? или это чисто микрософтовская поделка?

**kirill.mokevnin** большинство графических историй пришло к нам очень из далека

**Anton** вот это желание сделать веб разрабоку аналогом разработки десктоп приложений

**kirill.mokevnin** а основные паттерны прилетели из смолтолка. думаю майкрософт тут была одной из первых да. в джаве тоже так пытались. джава может первее. вот как раз нужно внедрять в нодос https://github.com/martinandert/inflected

 A port of ActiveSupport’s inflector to Node.js. Also usable in the browser.

и как раз порт рельсового дополнения)

**Eldar Babaev** А в чем преимущество подхода с типами в документации, вместо перехода на Ts? Потыкал пример блога на нодосе. С теплотой вспомнился Эмбер с его кли 🙂 

**kirill.mokevnin** Преимущество жс в том ято это не тайпскрипт