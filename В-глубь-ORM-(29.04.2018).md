начинаем традиционно с опроса. Плюсом минусом отметьте ваше отношение к фразе “orm не нужен“. Плюс - нужен, минус - не нужен

alienvlg [20:58]
А что такое orm ?

kirill.mokevnin [20:59]
odin raz mojno

Алексей [20:59]
joined #general.

Вертосексуал [20:59]
слой между базой и логикой, если я правильно понимаю

Denis Strelkov [21:01]
отображение данных из базы на объекты в языке программирования

kirill.mokevnin [21:01]
Ага, в двух словах что это и зачем. В типичном вебе (там где все достаточно стандартно), в котором используют фреймворки, в базу напрямую ходят редко. База данных частично скрывается под ORM.
orm расшифровывается как щиоусе кудфешщт ьфззштп
object relation mapping

mattspr [21:02]
красиво звучит

Sergey [21:02]
Щиоусе!

Yevhen [21:02]
relational

dos [21:02]
ни Щиоусе!

kirill.mokevnin [21:03]
главная идея вот в чем, что на уровне приложения мы оперируем сущностями предметной области их связями и строим вокруг этого бизнес логику

zipofar [21:03]
Для сложных запросов не подходит orm

kirill.mokevnin [21:03]
а база она как бы все портит
структура базы далеко не всегда накладывается один в один на сущности
поэтому orm разруливает это дело самостоятельно
в итоге у вас есть User и вы им пользуетесь
без использования sql и без ручного маппинга
то есть вам не надо руками делать запрос в базу, потом брать данные, разбирать их и генерировать пользователя из кода

Вертосексуал [21:04]
слой абстракции, упрощающий сложность нижнего уровня

kirill.mokevnin [21:04]
процесс этот не такой тривиальный как может показаться на первй ывзгляд

Vic [21:05]
joined #general.

kirill.mokevnin [21:05]
orm занимаются автоматическим приведением, то есть из базы вам может вернуться строчка, а на самом деле это дата
или еще что нибудь

lotgyero [21:05]
Скорее orm перераспределяет сложность

kirill.mokevnin [21:05]
и orm внутри себя все приведет к нормальному виду

robinzon [21:05]
`внутри себя все приведет к нормальному виду` прям как js:) (edited)

stonegod [21:05]
Орм это магия

lotgyero [21:06]
Тёмная магия!

kirill.mokevnin [21:06]
итого, orm позволяет сосредоточиться на предметной области
скрывая многие сложности взаимодействия внутри себя
```(master) rails-guide-application$ bin/rails c
Running via Spring preloader in process 61065
Loading development environment (Rails 5.1.4)
irb(main):001:0> Article
=> Article (call 'Article.connection' to establish a connection)
irb(main):002:0> Article.count
   (0.4ms)  SELECT COUNT(*) FROM "articles"
=> 2
irb(main):003:0> Article.first
  Article Load (0.3ms)  SELECT  "articles".* FROM "articles" ORDER BY "articles"."id" ASC LIMIT ?  [["LIMIT", 1]]
=> #<Article id: 1, title: "qwerty", text: "df", created_at: "2018-03-02 17:22:38", updated_at: "2018-03-03 08:08:24">
irb(main):004:0> a = Article.new
=> #<Article id: nil, title: nil, text: nil, created_at: nil, updated_at: nil>
irb(main):005:0> a.save
   (0.1ms)  begin transaction
   (0.1ms)  rollback transaction
=> false
irb(main):006:0> a.errors.full_messages
=> ["Title can't be blank", "Title is too short (minimum is 5 characters)"]
irb(main):007:0> a.title = 'ochen dlinii title'
=> "ochen dlinii title"
irb(main):008:0> a.save
   (0.1ms)  begin transaction
  SQL (0.6ms)  INSERT INTO "articles" ("title", "created_at", "updated_at") VALUES (?, ?, ?)  [["title", "ochen dlinii title"], ["created_at", "2018-04-29 11:08:11.085537"], ["updated_at", "2018-04-29 11:08:11.085537"]]
   (1.3ms)  commit transaction
=> true
irb(main):009:0> a
=> #<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">
irb(main):010:0>
```
давайте проанализируем код выше
посмотрите внимательно на каждую строчку

NickVinok [21:07]
joined #general.

kirill.mokevnin [21:07]
здесь в репле я сделал некоторые стандартные действия
посмотрел количество статей, выбрал из базы первую статью

lotgyero [21:07]
Оно плохо выглядит без форматирования (edited)

kirill.mokevnin [21:07]
создал новую статью, причем сначала с ошибками валидации, потом поправил их
sql который вы видите генерируется автоматически, он выводится для наглядности
Есть вопросы по коду выше?

mPut [21:09]
Да, секунду

kirill.mokevnin [21:09]
жду

Вертосексуал [21:09]
них не видно
а закон дырявых абстракций бывают что выглядывает?

kirill.mokevnin [21:10]
сложные абстракции всегда текут

mPut [21:10]
Article (call ‘Article.connection’ to establish a connection)
irb(main):002:0> Article.count
  (0.4ms)  SELECT COUNT(*) FROM “articles”

santos [21:10]
Зачем транзакция для добавления статьи?

mPut [21:10]
Синтаксис пока не успел понять, в скобках (call ‘Article.connection’ to establish a connection) это что?

kirill.mokevnin [21:10]
@mPut это вывод в репл, я просто ввел Article и нажал энтер

nikita_naumenko [21:10]
Это рельсы просят Коннект к базе

kirill.mokevnin [21:10]
когда еще ни разу не обращались к базе, то коннекта нет
это пример использования lazy load
то есть коннект в принципе не устанавливается пока не было попыток поработать с базой (edited)
@santos это сейчас только вставка, а в реальной жизни запросов может быть значительно больше, валидация уникальности, сохранение зависимых сущностей
поэтому ORM сохранение _всегда_ оборачивают в транзакцию
поехали дальше?

mPut [21:12]
Да

ktlle [21:12]
едем

lazycoder [21:12]
Пока основы)

kirill.mokevnin [21:13]
есть одна вещь, которая всегда поставляется с любой нормальной  ORM но и существует отдельно
она называется query builder
в нашем курсе js collection он и реализуется если кто его проходил
query builder позволяет строить запросы в базу из кода
без прямого использования sql

Вертосексуал [21:14]
еще один слой?

kirill.mokevnin [21:14]
```ALoading development environment (Rails 5.1.4)
irb(main):001:0> Article.where(title: nil)
  Article Load (1.8ms)  SELECT  "articles".* FROM "articles" WHERE "articles"."title" IS NULL LIMIT ?  [["LIMIT", 11]]
=> #<ActiveRecord::Relation []>
irb(main):002:0> Article.where.not(title: nil)
  Article Load (0.2ms)  SELECT  "articles".* FROM "articles" WHERE ("articles"."title" IS NOT NULL) LIMIT ?  [["LIMIT", 11]]
=> #<ActiveRecord::Relation [#<Article id: 1, title: "qwerty", text: "df", created_at: "2018-03-02 17:22:38", updated_at: "2018-03-03 08:08:24">, #<Article id: 2, title: "asdfadfasdf", text: nil, created_at: "2018-03-04 08:28:54", updated_at: "2018-03-04 08:28:54">, #<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">]>
irb(main):003:0> Article.where.not(title: nil).order(id: :desc)
  Article Load (0.2ms)  SELECT  "articles".* FROM "articles" WHERE ("articles"."title" IS NOT NULL) ORDER BY "articles"."id" DESC LIMIT ?  [["LIMIT", 11]]
=> #<ActiveRecord::Relation [#<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">, #<Article id: 2, title: "asdfadfasdf", text: nil, created_at: "2018-03-04 08:28:54", updated_at: "2018-03-04 08:28:54">, #<Article id: 1, title: "qwerty", text: "df", created_at: "2018-03-02 17:22:38", updated_at: "2018-03-03 08:08:24">]>
```

cunctat0r [21:14]
но там же "под капотом" все равно sql?

giantcherry [21:14]
как сильно усложняется процесс разработки? и на сколько примерно медленнее начинает работать сайт?

kirill.mokevnin [21:14]
query builder на то и билдер что он билдит sql

ivana [21:14]
как только имена в кавычках - сразу ясно, билдер

kirill.mokevnin [21:14]
как вы думаете, query builder влияет на производительность?

igor [21:15]
никак

kirill.mokevnin [21:15]
очевидно)
он просто делает sql
квери билдеров мильон для любого языка

ivana [21:15]
ага. но оно не орм

kirill.mokevnin [21:15]
просьба сейчас загуглить так “github <язык программирования> query builder”
вставьте свой язык
скиньте сюда примеры в ваших языках

johnhy [21:15]
когда дисконект от базы происходит? по завершению скрипта или как то иначе?

kirill.mokevnin [21:16]
“завершение скрипта” это толкьо в php так

giantcherry [21:16]
чем это orm лучше чистого sql?

kirill.mokevnin [21:16]
давайте разделять понятия

ivana [21:16]
композится

kirill.mokevnin [21:16]
мы сейчас говорим про query builder
это не ORM

johnhy [21:16]
ок

kirill.mokevnin [21:16]
он часто входит в нее

cunctat0r [21:16]
Нет результатов для "github tcl query builder".

mPut [21:16]
Racket-Query-Language

lexus [21:16]
чистый sql писать приятнее

bondiano [21:16]
Knex?

santos [21:16]
Query builder может оптимизировать запросы?

kirill.mokevnin [21:16]
knex отличный пример
может да и некоторые даже так делают

avis [21:16]
python-sql

johnhy [21:17]
pixie

kirill.mokevnin [21:17]
теперь давайте поговорим, зачем нам query builder если есть теплый ламповый sql

ivana [21:17]
1С-конструктор запросов

kirill.mokevnin [21:17]
я знаю что тут есть и защитники и противники всего этого
приведите плс аргументы

avis [21:17]
чтобы не учить sql

kirill.mokevnin [21:17]
с другой стороны можно сразу переходить к оскорблениям чтобы время не тратить (edited)

ivana [21:17]
менеджерам проще

igor [21:18]
плюс — SQL суть DSL

uunnamed [21:18]
чтобы не мешать sql кашу с кодом
:smiley:

alexpts [21:18]
Чтобы была возможность абстрагироваться от базы конкретной

mPut [21:18]
МОжно подменять конкретную реализацию базы данных подозреваю.

igor [21:18]
минус — монга

kirill.mokevnin [21:18]
самое главное уже сказал @ivana но я не думаю что ктото понял)

cunctat0r [21:18]
когда у объекта куча свойств, задолбаешься их перечислять в запросе

ivana [21:18]
чтобы семантически инсертить и композить куски запроса

santos [21:18]
На собеседованиях не спрашивают команды query builder, а sql - спрашивают. :slightly_smiling_face:

cunctat0r [21:18]
и всегда есть шанс, что ошибешься.

dafq [21:19]
:coolstorybob:

kirill.mokevnin [21:19]
да у билдеров есть и плюсы и минусы, сейчас я опишу
для начала вы должны кое что понимать
множество людей часто кричит что мол sql уже dsl (и да он декларативен и функционален) и мол нафига поверх него еще что то
проблема в том что sql остается строкой, а работать со строкой в коде неудобно, простой пример, попробуйте вообразить себе фильтр яндекс маркета и то как будет собираться данный sql
если вы такое сделаете, ваш код будет адом
sql был придуман лет 40 назад если не больше
современные языки запросов для разных систем все структурированные
кроме может быть сфинкса, но он ставил перед собой цель быть совместимым с мускулом

Вертосексуал [21:20]
Hexlet пора открывать курсы DBA) (edited)

avis [21:20]
никогда не видели как SQL запросы "рендерят" хтмл-шаблонизаторами?:)))

kirill.mokevnin [21:21]
в общем откройте монгу или эластик серч или любую документоориентированную базу
они все используют структуры
они удобнее
так вот фильтр на билдерах сделать просто
но за любую абстракцию надо платить, мы как инженеры всегда должны это учитывать

lotgyero [21:21]
sql тьюринг полный ... кекекеке (edited)

kirill.mokevnin [21:21]
абстракция требует того чтобы вы знали что лежит под ней если хотите быть успешным в этой штуке
особенно это касается sql
плюс бывают достаточно сложные запросы, которые в конкретном query builder может быть сложно реализовать
особенно если это продвинутые фичи типа полнотекста в постгресе

uunnamed [21:22]
https://prnt.sc/j403zl
вот такому учат в школных кружках....хм
Lightshot
Screenshot
Captured with Lightshot
https://image.prntscr.com/image/EC-5iz7bThq4ih5KDWSTSQ.jpeg

kirill.mokevnin [21:22]
или какой нибудь jsonb
еее, мой любимый код
так что общий вывод такой query builder очень нужен и полезен, но бывают ситуации когда придется без него и это нормально

ivana [21:23]
и там про телеграм...

kirill.mokevnin [21:23]
да посмотрите linq в c#
которым они очень гордятся
вопрос с билдерами закрываем? Чтобы не возвращаться уже

igat [21:24]
Понятие “The Object-Relational Impedance Mismatch” как-то связно с ORM?

kirill.mokevnin [21:24]
спрашивайте если что непонятно

Amrah [21:24]
joined #general.

kirill.mokevnin [21:24]
честно говоря по названию не могу сказать о чем речь

vtm [21:25]
Где jsonb используешь?

ivana [21:25]
(я - везде)

kirill.mokevnin [21:26]
вот кстати более интересный пример
```irb(main):011:0> Article.joins(:comments).where(comments: { commentor: 'kirill' })
  Article Load (0.4ms)  SELECT  "articles".* FROM "articles" INNER JOIN "comments" ON "comments"."article_id" = "articles"."id" WHERE "comments"."commentor" = ? LIMIT ?  [["commentor", "kirill"], ["LIMIT", 11]]
=> #<ActiveRecord::Relation [#<Article id: 2, title: "asdfadfasdf", text: nil, created_at: "2018-03-04 08:28:54", updated_at: "2018-03-04 08:28:54">, #<Article id: 2, title: "asdfadfasdf", text: nil, created_at: "2018-03-04 08:28:54", updated_at: "2018-03-04 08:28:54">]>
```
я нигде
мы вообще не используем вроде ничего за рамками стандартных штук
а и еще, вам нужно знать что SQL это стандарт и он описан в ANSI SQL

nikita_naumenko [21:27]
Так жсонб вроде стандартный и рельсы и постгрес с ним работают без костылей

ivana [21:27]
а толку? если мс и постргес пилят свое

kirill.mokevnin [21:27]
jsonb нет в ANSI SQL
это исключительно постгресовая приблуда

zipofar [21:27]
В общем, чтобы пользовать билдер, надо точно знать, че оно там набилдит

kirill.mokevnin [21:27]
как и тыща других

nikita_naumenko [21:27]
А ну это да

kirill.mokevnin [21:28]
@zipofar да, но в рамках стандартный order limit where это тривиальный маппинг всегда один в один
с одним join тоже самое, а вот дальше да, нужно уже немного начинать думать
кстати забыл сказать билдер еще кое что решает

nikita_naumenko [21:28]
Там типа в одном поле лежит только одно значение, никаких массивов и т.д забыл как это называется

kirill.mokevnin [21:28]
1. унификация между разными базами, это бывает
```irb(main):012:0> Article.where(id: [1, 2, 3, 4])
  Article Load (0.3ms)  SELECT  "articles".* FROM "articles" WHERE "articles"."id" IN (1, 2, 3, 4) LIMIT ?  [["LIMIT", 11]]
```
билдеры умеют вот такие штуки

kirill.mokevnin [21:29]
так же умеют понимать если null то надо писать не field = null а field is null

kirill.mokevnin [21:30]
или как вам такое
```irb(main):014:0> Article.where(created_at: 4.days.ago...Time.current)
  Article Load (0.2ms)  SELECT  "articles".* FROM "articles" WHERE ("articles"."created_at" >= ? AND "articles"."created_at" < ?) LIMIT ?  [["created_at", "2018-04-25 18:29:58.944818"], ["created_at", "2018-04-29 18:29:58.945497"], ["LIMIT", 11]]
```

a.k. [21:30]
joined #general.

nikita_naumenko [21:31]
Да в рельсах годная орм

kirill.mokevnin [21:31]
билдер ты хотел сказать :wink:
он там хорош да

ivana [21:31]
мы про билдер вроде пока (edited)

Вертосексуал [21:31]
в чем отличие менеджера запросов от ОРМ ?

ivana [21:31]
вот в 1С и билдер и орм круче всех

kirill.mokevnin [21:31]
что такое менеджер запросов?

Вертосексуал [21:32]
билдер

kirill.mokevnin [21:32]
билдер билдит sql
он не маппит данные из базы в сущности (в типичных языках представлены объектами) (edited)
это вообще не пересекающиеся задачи

avis [21:32]
редактор запросов?

kirill.mokevnin [21:32]
редактор запросов это phpmyadmin

avis [21:33]
конструктор запросов?:)

Katerina [21:33]
joined #general.

Вертосексуал [21:33]
вы не могли использовать устоявшиеся русские или английские слова?

kirill.mokevnin [21:33]
когда ты говоришь “конструктор запросов” то можно подумать что ты имеешь ввиду визуальный конструктор

avis [21:33]
да, типа для начинающих

ivana [21:33]
и кое-где он таки такой

kirill.mokevnin [21:33]
не называет никто билдер конструктором

alexp11223 [21:34]
строитель жи!

avis [21:34]
речь про менеджер

kirill.mokevnin [21:34]
словом конструктор в разработческой среде принято называть визуальную среду
какой менеджер?

ivana [21:34]
визардд по-русски

avis [21:34]
тема: менеджер запросов, не?

kirill.mokevnin [21:34]
менеджер тоже имеет абсолютно другой смысл (edited)
я ни разу этого слова не употреблял

avis [21:35]
https://hexlet-ru.slack.com/archives/C06BMTR47/p1525026714000109
kirill.mokevnin
что такое менеджер запросов?
Posted in #generalYesterday at 9:31 PM

ivana [21:35]
(а еще есть провайдер доступа к данным :kolobok:)

alexpts [21:35]
поехали дальше?

zipofar [21:35]
Да,

kirill.mokevnin [21:35]
так теперь про orm собственно
для того чтобы сработал маппинг, нужно описать сущность
в ооп языках обычно это класс
например User (edited)
сейчас я буду говорить именно про activerecord на примере рельсовой orm, потому что там много магии и полезно ее понять

Вертосексуал [21:36]
маппинг это сборка, да?

kirill.mokevnin [21:37]
маппинг это отображение
когда что то отображается во что то

Evgeniy Gryaznov [21:37]
joined #general.

santos [21:37]
Чем отличаются active record и orm?

zipofar [21:37]
Сопоставление

ivana [21:37]
соответствие

kirill.mokevnin [21:37]
active record это способ реализации ORM
есть разные способы

santos [21:37]
Связывание

ivana [21:38]
изоморфизм

kirill.mokevnin [21:38]
@ivana кажется нужно показать людям как на самом деле звучит определение функции)

avis [21:38]
Active record (AR) — шаблон проектирования приложений, описанный Мартином Фаулером в книге Patterns of Enterprise Application Architecture

kirill.mokevnin [21:38]

Фу́нкция (отображе́ние, опера́тор, преобразова́ние) — в математике соответствие между элементами двух множеств, установленное по такому правилу, что каждому элементу одного множества ставится в соответствие некоторый элемент из другого множества.

вот это ахине якстати

aelaa [21:38]
в 8 классе так учили

kirill.mokevnin [21:39]
мартин выпустил книгу и у всех сложилось ощущение что он его придумал
и теперь везде пихают

kirill.mokevnin [21:39]
надо тоже чтоли выпустить книгу по ООП

kirill.mokevnin [21:39]
:smile:
будут думать что я его придумал

ivana [21:39]
после Егора будут сомневаться

kirill.mokevnin [21:39]
я чуть позже расскажу что значит ActiveRecord
пока пример
```class Article < ApplicationRecord
  has_many :comments, dependent: :destroy
  validates :title, presence: true,
                    length: { minimum: 5 }
end
```

сначала вникаем и пытаемся понять
`<` наследование

kirill.mokevnin [21:40]
легко же читается?

Вертосексуал [21:40]
ага

avis [21:40]
а двоеточие то слева то справа?

kirill.mokevnin [21:40]
это тип данных символ
типа как строка, но символ
:kolobok:
в некоторых языках они называются чуть по другому атомы или кейворды

zipofar [21:41]
Dependent?

alex_r [21:41]
руби не лучший язык для примеров)

kirill.mokevnin [21:41]
как раз лучший, потому что читается на раз два

aelaa [21:41]
руби лучший язык для примеров

kirill.mokevnin [21:41]
и нет булшита

nikita_naumenko [21:42]
Руби лучший язык

kirill.mokevnin [21:42]
так давайте вернемся в тему

lazycoder [21:42]
Кто тут против руби? Я вам щас нативные функции переопределю

kirill.mokevnin [21:42]
что понятно глядя на Article?
что мы можем сказать

mPut [21:42]
Имеет связь один к многим.

kirill.mokevnin [21:42]
ага у статьи есть комменты

johnhy [21:42]
связь и валидация

kirill.mokevnin [21:42]
а еще валидация на title

Evgeniy Gryaznov [21:42]
Почему?
kirill.mokevnin
вот это ахине якстати
Posted in #generalYesterday at 9:38 PM

mPut [21:43]
dependent: :destroy

mPut [21:43]
Это что значит?

ivana [21:43]
какие-то поля коллекции, какие-то требуют валидации по длине >=5

nikita_naumenko [21:43]
Что связь с коментами has many, комменты удаляются при удалении артикул и валидация на пресенс и длину для тайтла

radmir-shkred [21:43]
joined #general.

mPut [21:43]
Кто такой дестрой?

kirill.mokevnin [21:43]
:smile:
щас дойдем
давайте по порядку
```irb(main):021:0> a = Article.find(3)
  Article Load (0.2ms)  SELECT  "articles".* FROM "articles" WHERE "articles"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
=> #<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">
irb(main):022:0> a.title
=> "ochen dlinii title"
irb(main):023:0> a.created_at
=> Sun, 29 Apr 2018 11:08:11 UTC +00:00
```
с помощью find я извлек статью из базы

igor [21:44]
несведущему ничего не понятно, чего уж там

kirill.mokevnin [21:44]
3 - это айдишник

alex_r [21:44]
>Это что значит?
ты не смог прочитать самый читабельный язык? :troll:

kirill.mokevnin [21:44]
дальше я обращаюсь к полю title и created_at

ivana [21:45]
еще бы двоеточия слева и все совсем нормально и привычно бы выглядело :kolobok:

kirill.mokevnin [21:45]
возникает вопрос, откуда взялись title и created_at когда я их не определял в классе

mPut [21:45]
Наследованны

kirill.mokevnin [21:46]
наследование идет от общего класса, который предоставил нам метод find

johnhy [21:46]
магия в действии)

nikita_naumenko [21:46]
С базы

kirill.mokevnin [21:46]
а еще у него есть save и destroy

uunnamed [21:46]
из столбцов таблицы видимо

ivana [21:46]
ты в классе не перечисляешь все поля возможно

kirill.mokevnin [21:46]
короче этот класс дает нам общую логику взаимодействия
из таблицы да
orm штука хитрая и сложная

zipofar [21:47]
А в запросе только id

mPut [21:47]
А как они в таблице тогда появились? Или добавлялись не через созданный Класс.

kirill.mokevnin [21:47]
это я сделал заранее, про создание отдельно поговорим

nikita_naumenko [21:47]
Ну а на объект устанавливается attr_accessor эти поля

kirill.mokevnin [21:47]
нет ничего не устанавливается

mPut [21:47]
А в какой момень идет проверка что поле тайтл существует?

kirill.mokevnin [21:47]
дело в том что любой orm нужно знать довольно много информации для правильного маппинга

aelaa [21:47]
define_method животворящий?

kirill.mokevnin [21:48]
и есть два пути, 1) заставлять вас описывать всю структуру таблицы в Article

kirill.mokevnin [21:48]
2) пытаться понять все самому
тут вступает в дело convention over configuration (соглашение вместо конфигурации)

zipofar [21:48]
А в итоге тащим все столбцы, вместо id

kirill.mokevnin [21:48]
@zipofar не путай понятия, ищем по id но выбираем все, по дефолту find в любой orm выбирает всегда все
и вообще всегда выбираются все столбцы если не указано иного
так вот соглашение заключается в том, что если мы создали класс Article то в базе должна быть таблица  с именем articles ( про ее создание отдельно) (edited)
и если она есть, то orm делает запрос на извлечение метаданных
это происходит при первом обращении (или при загрузке класса0
как вы понимаете в базе есть вся инфа по количеству столбцов, типу данных в них и ограничениям
вот orm все это достает
и на основе этой информации конфигурирует Article
эти запросы в логах как правило не видны
и возникает ощущение что происходит какая-то магия
но на самом деле просто запрос
и дальше конфигурация
в ActiveRecord используется понятие db first
грубо говоря, изменения которые происходят в базе, идут через базу а не через код, например вы хотите добавить новую сущность, вам придется создать таблицу (edited)
изменить столбец, добавить удалить, вы должны это сделать сами

lazycoder [21:52]
с помощью миграций

kirill.mokevnin [21:52]
миграции потом отдельно рассмотрим, главное что каким то образом в базе появляются сущности
то есть выполняются запросы на изменение структуры (edited)

nikita_naumenko [21:52]
Ну миграции то все равно тебе писать)

kirill.mokevnin [21:53]
миграции пишет человек, либо они автогенерируются
такое тоже возможно

ivana [21:53]
непонятна магия. достали строку таблицы с полями, промапили по схеме в обхект, провалидировали. какие еще запросы кроме этого? подчиненные комменты к артиклю джойнятся что-ли волшебным образом? не видно.

kirill.mokevnin [21:53]
мета инфа она только о структуре, связи уже не попадают в эту схему
orm главное понять что за поля у тебя и что за ограничения
она генерирует геттеры сеттеры
делает трансформацию данных при извлечении

santos [21:54]
А если без магии? Например, в модели есть поля $table,  $fields = []. Это уже не ActiveRecord?

kirill.mokevnin [21:54]
это просто рукопашка

aelaa [21:54]
ActiveRecord без магии не ActiveRecord)

kirill.mokevnin [21:54]
то есть да, в других orm уже надо писать геттеры руками

kirill.mokevnin [21:55]
или даже указывать имя таблицы

kirill.mokevnin [21:55]
что кстати не очень круто

alexpts [21:55]
с магией подсветки кода нет, либо магия там настолько глубоко, что даже код подсвечивается? (edited)

kirill.mokevnin [21:55]
давайте посмотрим примеры
кто пишет на php загуглите какую нибудь orm и посмотрите определение сущности
тоже самое кто пишет на js
щас надо увидеть то как это происходит в ваших языках
скиньте плс примеры
ссылками
да тут пишут что не все в курсе про геттеры

mPut [21:56]
const User = sequelize.define(‘user’, {
 username: Sequelize.STRING,
 birthday: Sequelize.DATE
});
http://docs.sequelizejs.com (edited)

kirill.mokevnin [21:56]
это методы вида getTitle getName

ivana [21:56]
подозреваю, что в жс из постгреса сразу летит все жсонб поле и магия искаропки

kirill.mokevnin [21:57]
в js все сильно хуже
вообще в js с orm все просто отвратительно откровенно говоря

igat [21:57]
import {Entity, PrimaryGeneratedColumn, Column, BaseEntity} from “typeorm”;

@Entity()
export class User extends BaseEntity {

   @PrimaryGeneratedColumn()
   id: number;

   @Column()
   firstName: string;

   @Column()
   lastName: string;

   @Column()
   age: number;

}

kirill.mokevnin [21:57]
не считая typeorm но это уже typescript

zipofar [21:57]
Laravel, там такая же примерно магия (соглашения)

uunnamed [21:57]
```
class CreateUsersTable extends Migration
{
   /**
    * Run the migrations.
    *
    * @return void
    */
   public function up()
   {
       Schema::create('users', function (Blueprint $table) {
           $table->increments('id');
           $table->string('name');
           $table->string('email')->unique();
           $table->string('password');
           $table->rememberToken();
           $table->timestamps();
       });
   }

   /**
    * Reverse the migrations.
    *
    * @return void
    */
   public function down()
   {
       Schema::drop('users');
   }
}
```
kirill.mokevnin [21:57]
ага а это пример миграции
как видите тут тоже dsl в коде, а не чистый sql

alexpts [21:58]
https://www.doctrine-project.org/projects/doctrine-orm/en/2.6/tutorials/getting-started.html#starting-with-the-product-entity
Doctrine
Getting Started with Doctrine - Object Relational Mapper (ORM) - Doctrine
Doctrine Object Relational Mapper Documentation: Getting Started with Doctrine

kirill.mokevnin [21:58]
в принципе читается легко

Vladislav Dobrovolskiy [21:58]
Java

https://stackoverflow.com/questions/6033905/create-the-perfect-jpa-entity
stackoverflow.com
Create the perfect JPA entity
I've been working with JPA (implementation Hibernate) for some time now and each time I need to create entities I find myself struggling with issues as AccessType, immutable properties, equals/hash...

igat [21:58]
typeorm и js умеет

aelaa [21:58]
`local sql = orm.create_query():from('table_name'):where('[id] = ?d', 99):one()`

kirill.mokevnin [21:58]
умеет конечно, но пока я не видел чтобы кто то юзал его из js и было удобно

kirill.mokevnin [21:58]
вся надежда на то что секвалайзер допилят (а они вроде двигаются)

mPut [21:59]
А какие у секвалайзера проблемы?

kirill.mokevnin [21:59]
и так, подведем небольшой итог, сущности маппятся на таблицы в базу данных
один в один, одна сущность - одна таблица

Дмитрий [21:59]
joined #general.

kirill.mokevnin [21:59]
большинство orm самостоятельно извлекает метаданные из таблицы и использует их

ivana [21:59]
класс = таблица в смысле?

kirill.mokevnin [21:59]
некоторые больше некоторые меньше
вот тут раскрыавется суть ActiveRecord
одна из
то что сущность описанная классом отображается в таблицу в базе
всегда один в один (edited)

kirill.mokevnin [22:00]
не может быть такого что сущность одна  а таблиц две

ivana [22:01]
а как же коллекшен поля?

Vladislav Dobrovolskiy [22:01]
Many to Many?

kirill.mokevnin [22:01]
в many to many ничего не меняется
но это позже давайте

ivana [22:01]
будет класс кросстабле?

kirill.mokevnin [22:01]
она добавляет только связь, но сама сущность от этого не перестает маппиться только на одну таблицу
давайте в дебри не уходить, а то щас еще всплывут всякие embedded value и object value

mPut [22:02]
А можно пример, когда сущносте требуется мапиться на несколько таблиц?

kirill.mokevnin [22:02]
до них мы не доберемся

santos [22:02]
```<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Flight extends Model
{
    /**
     * The connection name for the model.
     *
     * @var string
     */
    protected $connection = 'connection-name';
}
```
```<?php

use App\Flight;

$flights = App\Flight::all();

foreach ($flights as $flight) {
    echo $flight->name;
}
```

kirill.mokevnin [22:02]
@mPut поговорим отдельно когда дойдем до DataMapper

ivana [22:03]
нетривиальная сущность всегда лежит в нескольких таблицах имхо

kirill.mokevnin [22:03]
честно говоря я думал что это будет слаконар для тех кто уже немного  в теме и готовил другое для обсуждения, но так как пошло по другому, то давайте сейчас остановимся и ответим на все вопросы которые возникли по тому что прошли, я уверен что они есть, не стесняйтесь гглупых вопросов не бывает
тема сложная и большая
а мне понять где вы не поняли не реально без обратной связи
поэтому 10 минутка вопросов и разобра что обсудили (а я поссать сбегаю)

Vladislav Dobrovolskiy [22:04]
Мы в теме, продолжай)

Вертосексуал [22:05]
Nope, мне надо почитать книгу

ivana [22:05]
а я не в теме. получается, мы вынуждены тащить в архитектуру классов всю структуру бд с какой работаем?
вмето того чтобы делать удобные классы?
с убогими примитивными типами полей из скул?
сомнительная магия, если оно так

aelaa [22:06]
поля можешь преобразовывать
а какая архитектура у тебя первичнее, классов или бд?

ivana [22:07]
классов конечно. бд я завтра на монгу заменю и всю реляционку выкину

aelaa [22:08]
ну и строй бд под свои классы)

ivana [22:08]
а если у меня не дай бог поле класса  массив, то приплыли (в мс-скул)

kirill.mokevnin [22:09]
Да, ты прав, это и есть осообенность ActiveRecord

ivana [22:09]
а какой профит от такого бондажа?

kirill.mokevnin [22:09]
структура классов и базы друг на друга мапятся почти один в один, база прибита гвоздями к сущностям и ты завязан на ту базу которую начал юзать
грубо говоря в этой схеме ты не можешь сделать сущность свзяанную с другим бекендом или вообще без бека
тоесть ты можешь, но работать вместе они не будут
в примерах выше вы это уже видели
Article.find
то есть у нас вроде сущность, но мы тут еще и фигачим в базу
то есть налицо нарушение SRP, за который так топят все
но в итоге юзают ActiveRecord

ivana [22:10]
было про достаем, с фигачим и полный круд не было

someden [22:10]
В одном из прошлых слаконаров мы уже говорили про ActiveRecord и выяснили что это штука нехорошая, так как в ней чистый код смешивается с побочными эффектами и лучше использовать DataMapper. Сейчас мы тоже к этому идём?

igat [22:11]
а как описываются связи сущностей, плоско или иерархией?

kirill.mokevnin [22:11]
нет, мы идем к другому
я хочу кое что сказать по этому поводу
опять же, смотрите на мир как инженеры
ActiveRecord связывает базу с вашим кодом намертво, но за это вы получаете простоту
правда orm это все равно сложно всегда
но сильно проще чем другие варианты
альтернативный подход DataMapper отвязывает базу от сущностей которые вообще не знают про ее существование никак
но цена за это может быть очень серьезной
+ 10 новых сущностей только самой ORM
плюс куча более сложных кейсов взаимодействия и так далее
больше кода опять же (edited)
и обычно в DataMapper code first
то есть вы сначала меняете сущность ,а ORM сама типа догадывается как базу поменять
в простых случаях конечно
и типа вы можете автоматом миграцию по этому изменению сделать
в ActiveRecord повторюсь base first
вы меняете базу, а оно само подхватывается (зависит от языка конечно) (edited)
давайте немного примеров

ivana [22:14]
то есть актив-рекорд это удобный скул

kirill.mokevnin [22:14]
```irb(main):024:0> a = Article.new
=> #<Article id: nil, title: nil, text: nil, created_at: nil, updated_at: nil>
irb(main):025:0> a.save
   (0.2ms)  begin transaction
   (0.1ms)  rollback transaction
=> false
```
нет, не удобный sql, я еще раз повторюсь что билдер это одно, а маппинг то другое
главное что вы оперируете сущностями и не занимаетесь маппингом (а он может быть адски сложный) (edited)

ivana [22:14]
а я не про текстогенератор а про работу крудов

kirill.mokevnin [22:15]
давай щас разберем
вот выше я создал новую статью
из вывода видно что у нее все пустое
и я ее попробовал сохранить
сразу отметим что метод save есть прямо у объекта у нашей сущности

ivana [22:15]
в голом sql сложнее было бы?

bondiano [22:15]
А как насчёт такой практики, как Prisma для graphQl?

kirill.mokevnin [22:15]
воу ребят, мы даже не начали обсуждать то что я хотел анчать
а  у нас почти полтора часа прошло
давайте двигаться дальше
мы еще основы разбираем
так вот выше видно что сейв не прошел
почему кто скажет?

mPut [22:16]
Основы это тоже хорошо!)

someden [22:16]
false

ivana [22:16]
титле нет

kirill.mokevnin [22:16]
потому что валидация да

mPut [22:16]
Видимо не обязательных данных

kirill.mokevnin [22:16]
что надо сделать?

avis [22:17]
указать заголовок:)

ivana [22:17]
в конструктор титле задать

kirill.mokevnin [22:17]
воспользоваться сеттерами, то есть установить все нужные значения и попробовать еще раз

mPut [22:17]
Указать нужные поля

kirill.mokevnin [22:17]
но еще до этого мы можем посмотреть на ошибку
```irb(main):026:0> a.errors.full_messages
=> ["Title can't be blank", "Title is too short (minimum is 5 characters)"]
```

uunnamed [22:17]
a.title='hello' 
a.save

kirill.mokevnin [22:17]
этот список хранится прямо в сущности (и на самом деле с точки зрения нормального кода это адище, но в условиях круда так работать легко) (edited)
```irb(main):027:0> a.title = 'lalala'
=> "lalala"
irb(main):028:0> a.save
   (0.1ms)  begin transaction
  SQL (1.4ms)  INSERT INTO "articles" ("title", "created_at", "updated_at") VALUES (?, ?, ?)  [["title", "lalala"], ["created_at", "2018-04-29 19:17:54.877387"], ["updated_at", "2018-04-29 19:17:54.877387"]]
   (1.8ms)  commit transaction
=> true
```
что интересного видно из запроса?
о чем знает orm?
и что она делает сама?

someden [22:18]
Даты ставит

kirill.mokevnin [22:18]
ага, created_at и updated_at
что еще?

johnhy [22:19]
(?, ?, ?)

kirill.mokevnin [22:19]
она знает что изменился только title, и об этом мы поговорим позже

mPut [22:19]
Валидирует

kirill.mokevnin [22:19]
валидация да
@johnhy это обычный плейсхлодер как в sprintf
а еще что делает база?
щас покажу

johnhy [22:19]
я за то что от инекций спасает)

avis [22:19]
транзакцию, сохранение

kirill.mokevnin [22:20]
а да, она еще защищает он инъекций
у вас всегда гарантировано происходит эскейпинг данных
транзакции да
короче куча всего
представьте если бы работали на чистом уровне

ivana [22:20]
пару оберток - функций и все

kirill.mokevnin [22:20]
вам бы пришлось один фиг городить абстракции так или иначе чтобы получить тоже самое поведение
да да пара
теперь поехали дальше
```a.title = "asdfasdf'asdfa)sdf"
=> "asdfasdf'asdfa)sdf"
irb(main):032:0> a.save
   (0.1ms)  begin transaction
  SQL (0.4ms)  UPDATE "articles" SET "title" = ?, "updated_at" = ? WHERE "articles"."id" = ?  [["title", "asdfasdf'asdfa)sdf"], ["updated_at", "2018-04-29 19:20:35.990748"], ["id", 4]]
   (1.6ms)  commit transaction
=> true
```

mPut [22:21]
эскейпинг данных - что это?

kirill.mokevnin [22:21]
обновление
эскейпинг это когда в урле вместо русского ты видишь проценты
экранирование

ivana [22:21]
ну понятно что весь круд оно так умеет

kirill.mokevnin [22:21]
иначе можно передать такие данные, которые сломают тебе код
или запрос

ivana [22:22]
типа как в 1С работа с данными без запросов

kirill.mokevnin [22:22]
это уже основы безопасности в интернете
https://en.wikipedia.org/wiki/SQL_injection
Wikipedia
SQL injection
SQL injection is a code injection technique, used to attack data-driven applications, in which nefarious SQL statements are inserted into an entry field for execution (e.g. to dump the database contents to the attacker). SQL injection must exploit a security vulnerability in an application's software, for example, when user input is either incorrectly filtered for string literal escape characters embedded in SQL statements or user input is not strongly typed and unexpectedly executed. SQL injection is mostly known as an attack vector for websites but can be used to attack any type of SQL database.
SQL injection attacks allow attackers to spoof identity, tamper with existing data, cause repudi… Show more
https://upload.wikimedia.org/wikipedia/commons/thumb/a/a3/KD_SQLIA_Classification_2010.png/1200px-KD_SQLIA_Classification_2010.png
ознакомьтесь

ivana [22:22]
методами соответствующих объектов (edited)

kirill.mokevnin [22:22]
вообще надо курс делать по основам секьюрити в вебе, а то потом выходят программисты и их код ломают налево и направо
если вы в коде сделаете так `insert into articles values (title, $title)`
то вы не попадете в рай

ivana [22:23]
наверное и итераторы по таблицам поддерживаются (edited)
с фильтрами по индексированным полям

kirill.mokevnin [22:23]
и так, выше я показал пример изменения
и заметьте что с точки зрения работы orm нет разницы между созданием и изменением
мы всегда вызываем просто save
довольно удобно
теперь покажите плс код удаления, как удалить сущность?
по аналогии соответственно

ivana [22:24]
метод делит
с предварительным позиционированием объекта (edited)

kirill.mokevnin [22:24]
```irb(main):033:0> a.destroy
   (0.1ms)  begin transaction
  Comment Load (0.7ms)  SELECT "comments".* FROM "comments" WHERE "comments"."article_id" = ?  [["article_id", 4]]
  SQL (1.6ms)  DELETE FROM "articles" WHERE "articles"."id" = ?  [["id", 4]]
   (1.3ms)  commit transaction
=> #<Article id: 4, title: "asdfasdf'asdfa)sdf", text: nil, created_at: "2018-04-29 19:17:54", updated_at: "2018-04-29 19:20:35">
```

santos [22:24]
a.delete

someden [22:24]
Article.delete(id)

kirill.mokevnin [22:24]
destroy звучит эпичнее
@someden а вот это неверный подход
потом тоже поговорим почему
хорошо, а теперь вопрос знатокам объектов
а если я еще раз дерну destroy?

ivana [22:25]
хрен

kirill.mokevnin [22:25]
с чем?

ivana [22:25]
с ошибкой

uunnamed [22:25]
c ошибкой)

kirill.mokevnin [22:25]
иванов, садись два!
destroy идемпотентен

santos [22:25]
select не найдет запись

ivana [22:26]
после аналогии что это как в 1С все стало сразу понятно :kolobok:

kirill.mokevnin [22:26]
мы вызываем дестрой на объекте
нам не нужен селект
он и так знает что это
а вот попытка вызывать изменение тайтла после удаления

ivana [22:26]
а мог бы и исключение кидать

kirill.mokevnin [22:26]
```a.title = 'ehu'
Traceback (most recent call last):
        1: from (irb):35
FrozenError (can't modify frozen Hash)
```

mPut [22:26]
А для чего перед deletom выполнялся select?

kirill.mokevnin [22:26]
о! отличный вопрос
давайте об этом поговорим
вспомните определение класса Article
почему выпоняется селект?
повторяю код
```irb(main):033:0> a.destroy
   (0.1ms)  begin transaction
  Comment Load (0.7ms)  SELECT "comments".* FROM "comments" WHERE "comments"."article_id" = ?  [["article_id", 4]]
  SQL (1.6ms)  DELETE FROM "articles" WHERE "articles"."id" = ?  [["id", 4]]
   (1.3ms)  commit transaction
=> #<Article id: 4, title: "asdfasdf'asdfa)sdf", text: nil, created_at: "2018-04-29 19:17:54", updated_at: "2018-04-29 19:20:35">
```

ivana [22:27]
для валидаций перед удалением? :kolobok:

kirill.mokevnin [22:27]
ноуп

aelaa [22:27]
Comment Load

melnik_vasya [22:27]
Проверяет наличие коментариев для удаления

aelaa [22:27]
гусары молчат, но подсказки ж можно

kirill.mokevnin [22:27]
потому что мы написали `has_many :comments, dependent: :destroy`
то есть хотим чтобы комменты удалялись вместе со статьей
вот orm и пошла смотреть че бы удалить

ivana [22:28]
все подчиненные удалят, ок

mPut [22:28]
! Круто

Vladislav Dobrovolskiy [22:29]
Можно ж просто on delete constraint добавить

kirill.mokevnin [22:29]
можно, но сейчас речь идет про возможности orm
они сами умеют решать вопросы зависимостей
но естественно тут есть важное “но”
вот собственно вы и увидели базу при работе с orm
описание, и круд
ни одного намека на sql
не считая билдера
и главное никакого маппинга
вы просто работаете с юзером
как будто базы нет
взять юзера
сохранить юзера
остальное прозрачно
это хорошая часть нашего повествования
теперь, я хочу вам кое что показать

ivana [22:30]
я про итератор не зря писал - иные языки при такой модели их умеют

kirill.mokevnin [22:30]
определение модельки юзера из хекслета
как вы думаете, сколько там связей?)

zipofar [22:31]
100

ivana [22:31]
1000?

uunnamed [22:31]
столько сколько моделей от него зависящих)

kirill.mokevnin [22:31]
эко хитрец

santos [22:31]
10

ktlle [22:31]
0?

kirill.mokevnin [22:31]
чет вы недооцениваете наш проект)

kirill.mokevnin [22:31]
added this Ruby snippet: Untitled 
# frozen_string_literal: true
```
class User < ApplicationRecord
 attachment :avatar, type: :image
​
 mark_as_outdated :current_paid_time_end, :stripe_subscription_id, :image,
          :subscription_current_period_end, :stripe_plan_id, :plan_id, :subscription_state, :linkedin_uid, :can_mentoring,
          :slack_nickname
​
 extend Enumerize
​
 SOURCE_SITES = ['hexlet.org', 'tengs.ru', 'hexlet.io'].freeze
 USER_KINDS = %w[regular partner].freeze
 PUBLIC_PROFILE_POLICY = %w[all hexlet].freeze
 USER_OCCUPATION = %w[become_developer developer other].freeze
​
 has_secure_password validations: false
 validates :locale, presence: true
 validates_associated :current_email
​
 belongs_to :country, optional: true
 belongs_to :first_job_company, optional: true, class_name: 'Company'
 belongs_to :city, optional: true
 belongs_to :current_company_member, optional: true, class_name: 'Company::Member'
 belongs_to :preferred_stack, optional: true, class_name: 'Stack'
 belongs_to :last_viewed_notification, optional: true, class_name: 'Event::Acceptor::Notification'
 belongs_to :referrer, optional: true, class_name: 'User'
 belongs_to :current_subscription, optional: true, class_name: 'User::Subscription'
 belongs_to :current_stack_member, optional: true, class_name: 'Stack::Member'
 belongs_to :current_content_team_member, optional: true, class_name: 'ContentTeam::Member'
 belongs_to :current_email, optional: true, class_name: 'User::Email'
 belongs_to :expert, optional: true
​
 has_one :facebook_account, class_name: 'User::Account::Facebook'
 has_one :github_account, class_name: 'User::Account::Github'
 has_one :bitbucket_account, class_name: 'User::Account::Bitbucket'
 has_one :linkedin_account, class_name: 'User::Account::Linkedin'
 has_one :teacher
 has_one :mentor
 has_one :current_project_session_group, through: :current_stack_member
 has_one :current_subscription_period, through: :current_subscription, source: :current_period
 has_one :current_content_team, through: :current_content_team_member, source: :content_team
​
 has_many :finished_units, class_name: 'Lesson::Member::FinishedUnit'
 has_many :post_votes
 has_many :accounts
 has_many :blog_posts, foreign_key: 'creator_id'
 has_many :user_rewarding_actions, class_name: 'User::RewardingAction'
 has_many :rewarding_actions, through: :user_rewarding_actions, source: :rewarding_action
 has_many :subscriptions
 has_many :code_reviews
 has_many :project_session_members, class_name: 'Project::Session::Member'
 has_many :project_sessions, source: :session, through: :project_session_members
 has_many :finished_projects, -> { merge(Project::Session::Member.session_finished) }, source: :project, through: :project_sessions
 has_many :testimonials
 has_many :exercise_challenge_members, class_name: 'ExerciseChallenge::Member'
​
 has_many :stack_members, class_name: 'Stack::Member'
 has_many :company_members, class_name: 'Company::Member'
 has_many :companies, through: :company_members
 has_many :vacancy_responses, class_name: 'Company::Vacancy::Response'
​
 has_many :instances
 has_many :exercises, -> { web }, foreign_key: 'creator_id', inverse_of: :creator,
                  dependent: :restrict_with_exception
 has_many :member_in_lessons, through: :lesson_members
 has_many :bills, dependent: :restrict_with_exception
 has_many :orders, dependent: :restrict_with_exception
 has_many :created_projects, class_name: 'Project', foreign_key: 'creator_id'
 has_many :created_lessons, class_name: 'Lesson', foreign_key: 'creator_id',
               inverse_of: :creator, dependent: :restrict_with_exception
 has_many :created_course_challenges, class_name: 'Course::Challenge', foreign_key: 'creator_id',
                    inverse_of: :creator, dependent: :restrict_with_exception
 has_many :created_courses, class_name: 'Course', foreign_key: 'creator_id',
               inverse_of: :creator, dependent: :restrict_with_exception
 has_many :teacher_courses, class_name: 'Course', through: :teacher, source: :courses
 has_many :teacher_exercises, class_name: 'Exercise', through: :teacher, source: :exercises
 # has_many :teacher_course_challenges, class_name: 'Course::Challenge', through: :teacher, source: :course_challenges
 has_many :course_members, -> { active.joins(:course).merge(Course.web) }, class_name: 'Course::Member'
 has_many :course_challenges, through: :course_members, source: :challenges
​
 has_many :finished_course_challenges, ->(user) {
  joins(exercise_challenge: :members)
   .where(exercise_challenge_members: {
        challenge_state: :finished,
        user_id: user.id
       })
   .distinct
 }, through: :course_members, source: :challenges, class_name: 'Course::Challenge'
​
 has_many :paid_course_members, -> { active.joins(:course).merge(Course.web.paid) }, class_name: 'Course::Member'
 has_many :lesson_members, through: :course_members, class_name: 'Lesson::Member'
 has_many :courses, through: :course_members
 has_many :invoices, dependent: :restrict_with_exception
 has_many :charges, dependent: :restrict_with_exception
 has_many :stripe_events, dependent: :restrict_with_exception
 has_many :emails
 has_many :topics, -> { not_archived }, foreign_key: 'creator_id'
 has_many :notifications
 has_many :event_acceptor_notifications, class_name: 'Event::Acceptor::Notification'
 has_many :event_acceptor_emails, class_name: 'Event::Acceptor::Email', as: :recipient
 has_many :event_acceptors, class_name: 'Event::Acceptor', as: :recipient
​
 has_many :facebook_friends
 has_many :friends, through: :facebook_friends, source: :friend
​
 has_many :user_intro_emails, class_name: 'User::IntroEmail'
 has_many :intro_emails, through: :user_intro_emails
​
 has_many :capital_transactions, dependent: :restrict_with_exception
 has_many :referral_discounts
 has_many :content_team_members, class_name: 'ContentTeam::Member'
 has_many :content_teams, through: :content_team_members
 has_many :promo_codes
​
 enumerize :source_site, in: SOURCE_SITES
 enumerize :kind, in: USER_KINDS
 enumerize :public_profile_policy, in: PUBLIC_PROFILE_POLICY
 enumerize :occupation, in: USER_OCCUPATION
​
 accepts_nested_attributes_for :testimonials, reject_if: :all_blank
​
 state_machine initial: :created do
  state :created do
   validates :current_email, presence: true
   validates :username, presence: true, slug: true, uniqueness: { case_sensitive: false, allow_nil: false }
  end
  state :waiting_confirmation do
   validates :current_email, presence: true
   validates :username, presence: true, slug: true, uniqueness: { case_sensitive: false, allow_nil: false }
  end
  state :inactive do
   validates :current_email, presence: true
   validates :username, presence: true, slug: true, uniqueness: { case_sensitive: false, allow_nil: false }
  end
  state :active do
   validates :current_email, presence: true
   validates :username, presence: true, slug: true, uniqueness: { case_sensitive: false, allow_nil: false }
  end
  state :removed
​
  event :wait_confirm do
   transition created: :waiting_confirmation
  end
​
  event :confirm do
   transition %i[created waiting_confirmation inactive active] => :active
  end
​
  event :remove do
   transition all => :removed
  end
​
  event :deactivate do
   transition %i[created waiting_confirmation active] => :inactive
  end
​
  before_transition on: :remove, do: :clean
  after_transition on: :remove, do: :clean_accounts
 end
​
 state_machine :email_state, initial: :active, namespace: :email do
  state :active
  state :inactive
​
  event :mark_as_active do
   transition all => :active
  end
​
  event :deactivate do
   transition all => :inactive
  end
 end
​
 state_machine :stripe_state, initial: :synchronized, namespace: :stripe do
  state :synchronized
  state :synchronizing
  state :invalidated
​
  event :synchronize do
   transition invalidated: :synchronizing
  end
​
  event :invalidate do
   transition all => :invalidated
  end
​
  event :mark_as_synchronized do
   transition synchronizing: :synchronized
  end
 end
​
 include UserRepository
```
Collapse 

kirill.mokevnin [22:31]
вуаля

zipofar [22:32]
Жги уже :)
Я не понял

aelaa [22:32]
немного меньше 100

kirill.mokevnin [22:32]
почти 100 да

igat [22:33]
ахренеть

kirill.mokevnin [22:33]
хекслет сложная штука чтобы вы понимали
у нас тут всяких подсистем типа b2b который вы в глаза никто не видели, или раздела маркетинга или работу с контентом или менторинг

lazycoder [22:34]
Ох уж эта модель юзера

kirill.mokevnin [22:34]
порядка 500 маршрутов

lazycoder [22:34]
Всегда им пугаешь людей)

kirill.mokevnin [22:34]
:smile:
не ну некоторые могут хекслет за 2 недели сделать

ivana [22:34]
страшнее юзера на хекслете объекта нет

kirill.mokevnin [22:34]
юзер корневой да
сущностей у нас порядка 250

santos [22:34]
А для промежуточных таблиц для связи many-to-many создаются модели в Rails? Например, ArticleTag.

kirill.mokevnin [22:35]
я вам эту штуку показал чтобы вы понимали насколько все серьезно в продакшен использовании
связи на связях и связами погоняют

zipofar [22:35]
Так а в чем НО?

kirill.mokevnin [22:35]
куча логики
было много вопросов по которым можно много всяких но говорить
но сначала кое что еще
как работают связи
видя что было, накидайте псевдокод добавления комментария в статью
я прошу это сделать тех кто не знаком с orm
и не использовал их

ivana [22:36]
комм = нью Комментарий.
комм.Статья = нашаСтатья.
комм.записать()

lazycoder [22:36]
о боже
:parrot:

kirill.mokevnin [22:37]
мой тебе совет сынок, завязывал бы ты с этим
```irb(main):036:0> c = Comment.new
=> #<Comment id: nil, commentor: nil, body: nil, article_id: nil, created_at: nil, updated_at: nil>
irb(main):037:0> c.body = 'eto body'
=> "eto body"
irb(main):038:0> a = Article.last
  Article Load (2.1ms)  SELECT  "articles".* FROM "articles" ORDER BY "articles"."id" DESC LIMIT ?  [["LIMIT", 1]]
=> #<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">
irb(main):039:0> c.article = a
=> #<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">
irb(main):040:0> c.save
   (0.1ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "comments" ("body", "article_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["body", "eto body"], ["article_id", 3], ["created_at", "2018-04-29 19:37:05.314060"], ["updated_at", "2018-04-29 19:37:05.314060"]]
   (2.0ms)  commit transaction
=> true
```
собственно вот

ivana [22:37]
то же самое что и у меня :slightly_smiling_face:

kirill.mokevnin [22:37]
опять вникаем в код и понимаем кто куда установился
выше создается коммент, добавляется боди, потом выбирается из базы последняя статья, в c.article она устанавливается и дальше мы сохраняем коммент
важно что мы не оперируем идентификаторами
мы опреируем сущностями
все остальное берет на себя orm

mPut [22:38]
Тоесть в коммент добавилась ссылка на статью а не наоборот.

kirill.mokevnin [22:38]
так ребят, пишет очень мало людей, кто еще тут смотрит и понимает поставьте плюсики плс.

lazycoder [22:39]
Я бы писал, но не могу

kirill.mokevnin [22:39]
@mPut да, можно и наоборот визуально, но по сути ты прав, в ActiveRecord каждая сущность она типа сама по себе
что на самом деле нарушает кое чего важное
но на самом деле в рельсах делается по другому
```irb(main):047:0> c = a.comments.build body: 'jopa'
=> #<Comment id: nil, commentor: nil, body: "jopa", article_id: 3, created_at: nil, updated_at: nil>
irb(main):048:0> c.save
   (0.1ms)  begin transaction
  SQL (0.5ms)  INSERT INTO "comments" ("body", "article_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["body", "jopa"], ["article_id", 3], ["created_at", "2018-04-29 19:40:24.602006"], ["updated_at", "2018-04-29 19:40:24.602006"]]
   (0.9ms)  commit transaction
=> true
```
либо даже так
```irb(main):049:0>  a.comments.create body: 'jopa'
   (0.1ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "comments" ("body", "article_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["body", "jopa"], ["article_id", 3], ["created_at", "2018-04-29 19:40:42.150081"], ["updated_at", "2018-04-29 19:40:42.150081"]]
   (1.0ms)  commit transaction
=> #<Comment id: 9, commentor: nil, body: "jopa", article_id: 3, created_at: "2018-04-29 19:40:42", updated_at: "2018-04-29 19:40:42">
```

lazycoder [22:41]
я так и дождался jopa

kirill.mokevnin [22:41]
старался сохранять интригу!

ivana [22:41]
ну теперь ничто важное не нарушено

kirill.mokevnin [22:41]
как видите из кода выше, статью никуда ставить не надо
мы создаем коммент из статьи
и оно там само знает что это за статья
теперь немного примеров работы с комментами через статью

ivana [22:42]
делит олл?

kirill.mokevnin [22:42]
```irb(main):050:0> a.comments
  Comment Load (0.3ms)  SELECT  "comments".* FROM "comments" WHERE "comments"."article_id" = ? LIMIT ?  [["article_id", 3], ["LIMIT", 11]]
=> #<ActiveRecord::Associations::CollectionProxy [#<Comment id: 7, commentor: nil, body: "eto body", article_id: 3, created_at: "2018-04-29 19:37:05", updated_at: "2018-04-29 19:37:05">, #<Comment id: 8, commentor: nil, body: "jopa", article_id: 3, created_at: "2018-04-29 19:40:24", updated_at: "2018-04-29 19:40:24">, #<Comment id: 9, commentor: nil, body: "jopa", article_id: 3, created_at: "2018-04-29 19:40:42", updated_at: "2018-04-29 19:40:42">]>
irb(main):051:0> a.comments.last
  Comment Load (0.2ms)  SELECT  "comments".* FROM "comments" WHERE "comments"."article_id" = ? ORDER BY "comments"."id" DESC LIMIT ?  [["article_id", 3], ["LIMIT", 1]]
=> #<Comment id: 9, commentor: nil, body: "jopa", article_id: 3, created_at: "2018-04-29 19:40:42", updated_at: "2018-04-29 19:40:42">
irb(main):052:0> a.comments.where.not(body: 'jopa').count
   (1.8ms)  SELECT COUNT(*) FROM "comments" WHERE "comments"."article_id" = ? AND ("comments"."body" != ?)  [["article_id", 3], ["body", "jopa"]]
=> 1
```

zipofar [22:42]
Вот теперь магия

kirill.mokevnin [22:42]
через comments  можно пользоваться query builder!
и он будет делать выборки только в рамках этой статьи

ivana [22:42]
да, это уже больше на магию похоже

uunnamed [22:43]
фильтры (edited)

kirill.mokevnin [22:43]
на самом деле это настолько приятная фича в рельсах, что после них многие orm очень тяжело заходят
потому что кода тут ну прямо совсем мало
и оно очень такое fluent (edited)

ivana [22:43]
хотя можно было бы и по-другому наверное

kirill.mokevnin [22:43]
все остальное будет сложнее как ни крути

lazycoder [22:44]
после activerecord было больно въезжать в питоновский sqlalchemy

kirill.mokevnin [22:44]
в том же ecto феникса (который мне нравится) то же самое делается не тремя стркоами а 10 или даже 13

ivana [22:44]
а в 1С 3-мя но другими

kirill.mokevnin [22:44]
давайте теперь снова посмотрим в ваши щкь
orm
на ваших языках
гляньте плс как там происходит работа с сущностями и зависимостями
покажите плс пример
из гайдов
мы почти подобрались к ягодке
как оно там внутри работает

johnhy [22:45]
$post = Post::find(1);

$post->comments()->saveMany($comments);

kirill.mokevnin [22:45]
да я буду банальным, но большинство орм в php слизаны с рельсового ar
это не что-то плохое, просто исторически так сложилось

zipofar [22:46]
Ну и молодцы

kirill.mokevnin [22:46]
а в js кто нибудь найдет пример?

ivana [22:47]
у меня вопрос

aelaa [22:47]
```local user = User.get:join(News):first()
print("User " .. user.id .. " has " .. user.news_all:count() .. " news")
-- User 1 has 2 news
    
for _, user_news in pairs(user.news_all) do
    print(user_news.title)
end
```
в lua вообще плохо с orm

kirill.mokevnin [22:48]
я аж язык не узнал
lua видел только немного

ivana [22:48]
в таком подходе выборки с фильтрами и зависимыми сущностями и объединениями не работают без запросов?

postopoint [22:48]
joined #general.

mPut [22:48]
ЧТо то в секвелайз совсем подругому

santos [22:48]
```$comments = App\Post::find(1)->comments()->where('title', 'foo')->first();

$comment = new App\Comment(['message' => 'A new comment.']);
$post = App\Post::find(1);
$post->comments()->save($comment);
```

mPut [22:48]
Post.findAll({
 where: {
   authorId: {
     [Op.or]: [12, 13]
   }
 }
});

kirill.mokevnin [22:48]
@ivana тебе эксклюзивное задание посмотреть https://github.com/activerecord-hackery/ransack
activerecord-hackery/ransack
Object-based searching.
Website
http://ransack-demo.herokuapp.com
Watchers
89
Stars
3812
Forks
583
activerecord-hackery/ransackMar 31st, 2011Added by GitHub
@mPut вот эта схема была в первых версиях рельс)
но рельсы с нее давно ушли, так как подобный подход плохо композируется
теперь про зависымые сущнсоти
предположим что мы хотим из базы выбрать и статью и сразу его комменты (edited)

igat [22:49]
```javascript

import {getConnection} from "typeorm";

// this code removes a category from a given post
await getConnection()
    .createQueryBuilder()
    .relation(Post, "categories")
    .of(post) // you can use just post id as well
    .remove(category); // you can use just category id as well
```


(edited)

kirill.mokevnin [22:50]
точнее даже не одну, а набор статей

santos [22:50]
```$books = App\Book::with(['author', 'publisher'])->get();
```

kirill.mokevnin [22:50]
```irb(main):057:0> Article.where.not(text: nil).includes(:comments)
  Article Load (0.3ms)  SELECT  "articles".* FROM "articles" WHERE ("articles"."text" IS NOT NULL) LIMIT ?  [["LIMIT", 11]]
  Comment Load (0.2ms)  SELECT "comments".* FROM "comments" WHERE "comments"."article_id" = 1
=> #<ActiveRecord::Relation [#<Article id: 1, title: "qwerty", text: "df", created_at: "2018-03-02 17:22:38", updated_at: "2018-03-03 08:08:24">]>
```

ivana [22:50]
именно. и не делая вложенные селекты для каждой статьи

kirill.mokevnin [22:51]
обратите внимание на includes
щас приведу более лучший пример
```irb(main):058:0> Article.where(text: nil).includes(:comments)
  Article Load (0.2ms)  SELECT  "articles".* FROM "articles" WHERE "articles"."text" IS NULL LIMIT ?  [["LIMIT", 11]]
  Comment Load (3.0ms)  SELECT "comments".* FROM "comments" WHERE "comments"."article_id" IN (2, 3)
=> #<ActiveRecord::Relation [#<Article id: 2, title: "asdfadfasdf", text: nil, created_at: "2018-03-04 08:28:54", updated_at: "2018-03-04 08:28:54">, #<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">]>
```
фишка этого механизма в том что не делается никаких джойнов

ivana [22:51]
джойнит орм?

santos [22:51]
Почему нет join?

kirill.mokevnin [22:51]
просто берутся айдишники первой выборки и делается вторая
посмотрите на второй запрос
 `WHERE "comments"."article_id" IN (2, 3)`
ну и orm сама их пропихивает в статьи
выбранные

ivana [22:52]
да все понятно, магия

santos [22:52]
А по производительности?

kirill.mokevnin [22:52]
поэтому a.comments не полезет в базу
так идеально по производительности
это то что нужно
тебе бы самому пришлось так делать

ivana [22:52]
лучше по производительности (edited)

kirill.mokevnin [22:53]
ребят, orm хаят по производительности не из за зарпосов

santos [22:53]
Быстрее чем join?

kirill.mokevnin [22:53]
запросы тут не при делах

ivana [22:53]
быстрее

kirill.mokevnin [22:53]
выборки по первичному ключу рвут все что угодно в клочья (edited)
нет проблемы делать много запросов в базу
по первичному ключу хоть сотни запросов

ivana [22:53]
а если у тебя джойнов пяток - то совсем пипец

kirill.mokevnin [22:53]
никто не заметит
так что тут рельсовый activerecord умнее нас

uunnamed [22:54]
там наверно веселее когда нужно выбрать только те статьи где есть коммент с опредленным вхождением

kirill.mokevnin [22:54]
в хорошем смысле
если так то да там уже left join
а не
щас покажу

ivana [22:54]
нет - просто фильтр по комментам (edited)

aelaa [22:54]
там поиск комментов просто

ivana [22:55]
а статья забесплатно по ссылке

kirill.mokevnin [22:55]
```irb(main):059:0> Article.where(text: nil).includes(:comments).where(comments: { body: 'jopa' })
  SQL (0.3ms)  SELECT  DISTINCT "articles"."id" FROM "articles" LEFT OUTER JOIN "comments" ON "comments"."article_id" = "articles"."id" WHERE "articles"."text" IS NULL AND "comments"."body" = ? LIMIT ?  [["body", "jopa"], ["LIMIT", 11]]
  SQL (0.5ms)  SELECT "articles"."id" AS t0_r0, "articles"."title" AS t0_r1, "articles"."text" AS t0_r2, "articles"."created_at" AS t0_r3, "articles"."updated_at" AS t0_r4, "comments"."id" AS t1_r0, "comments"."commentor" AS t1_r1, "comments"."body" AS t1_r2, "comments"."article_id" AS t1_r3, "comments"."created_at" AS t1_r4, "comments"."updated_at" AS t1_r5 FROM "articles" LEFT OUTER JOIN "comments" ON "comments"."article_id" = "articles"."id" WHERE "articles"."text" IS NULL AND "comments"."body" = ? AND "articles"."id" = 3  [["body", "jopa"]]
=> #<ActiveRecord::Relation [#<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">]>
```
смотрите вам может показаться что запрос страшный
`"articles"."id" AS t0_r0, "articles"."title" AS t0_r1, "articles"."text" AS t0_r2, "articles"."created_at" AS t0_r3, "articles"."updated_at" AS t0_r4, "comments"."id" AS t1_r0,`
кто понимает почему orm всегда делают нечто подобное при джойнах?

aelaa [22:56]
коллизии имён

kirill.mokevnin [22:56]
да, в разных таблицах могут быть одинаковые, поэтому они их переименовывают гарантированно уникально
вам на это все равно, потому что в сущности все отмапится правильно
это еще одна история про то “почему orm” (edited)
иначе вы бы это делали руками
окей, в принципе часть “как использовать orm” в базовом варианте закончена)
есть только последний важный вопрос в этом аспекте

ivana [22:57]
но это же актив рекорд а не орм

kirill.mokevnin [22:57]
Любая ActiveRecord это ORM
ActiveRecord это определяет то как связаны сущности с базой
у dataMapper это происходит по другому
```irb(main):060:0> a.destroy
   (0.1ms)  begin transaction
  Comment Load (0.2ms)  SELECT "comments".* FROM "comments" WHERE "comments"."article_id" = ?  [["article_id", 3]]
  SQL (1.0ms)  DELETE FROM "comments" WHERE "comments"."id" = ?  [["id", 7]]
  SQL (0.1ms)  DELETE FROM "comments" WHERE "comments"."id" = ?  [["id", 8]]
  SQL (0.1ms)  DELETE FROM "comments" WHERE "comments"."id" = ?  [["id", 9]]
  SQL (0.2ms)  DELETE FROM "articles" WHERE "articles"."id" = ?  [["id", 3]]
   (1.5ms)  commit transaction
=> #<Article id: 3, title: "ochen dlinii title", text: nil, created_at: "2018-04-29 11:08:11", updated_at: "2018-04-29 11:08:11">
```
смотрите мы пока экспериментировали создали кучу комментов
я сейчас удалил статью, а orm пошла тереть комменты
теперь важный вопрос
какого черта она удаляет их по одному?
что за бред?
@aelaa молчи)
и зачем достает их из базы?
кто знает не говорите
тут нужно подумать!

ivana [22:59]
ну достает понятно зачем
мы не знаем их айди

kirill.mokevnin [22:59]
ноу
можно было сделать удаление по where article_id = 3 (edited)

realglebivanov [22:59]
кадбэки жи

kirill.mokevnin [22:59]
кадбеки!
:smile:
не только
у комментов могут быть свои зависимости

dimonnwc3 [22:59]
что это

santos [22:59]
Что?

kirill.mokevnin [22:59]
и dependent :destroy
а у них свои

ivana [23:00]
ну да, транзитивные

kirill.mokevnin [23:00]
и так по цепочке может пол базы удалиться
да это транзитивные зависимости
и в базе об этом ничего нет
вся инфа в коде
поэтому сначала все сущности вытягиываются в код

uunnamed [23:00]
*ничеси удалил комент, и полбазы"

kirill.mokevnin [23:00]
и дальше удаляются по одной
причем не через запрос
а именно так obj.destroy
который уже сам знает что делать для конкретной сущности
но это только одна часть истории
вторая это колбеки
грубо говоря у каждого объекта есть лайфсайкл
lifecycle

mPut [23:01]
! Круто )

kirill.mokevnin [23:01]
типа инициализация, сохранение, обновление
и на них можно вешать колбеки
это один в один в листенеры в dom

ivana [23:01]
типа на он дестрой можно повесить в коде что-то?

kirill.mokevnin [23:01]
не только
там их десяток
колбеки это зло и ад
но их обсуждение выходит за рамки слаконара

santos [23:02]
При удалении для каждого комментария создается объект?

kirill.mokevnin [23:02]
да

zipofar [23:02]
Видимо да?

lazycoder [23:02]
Да, поставить колбек при удалении на создание самой сущности

kirill.mokevnin [23:02]
и вот тут мы приходим к тому почему говорят что orm зло
потому что массовые операции мега тяжелые и затратные по ресурсам
память, время
через orm обновить 100 тыщ строк может занять минуты
но вы должны понимать, это не проблема orm, orm вам как раз помогает если у вас есть кастомная логика
если нет то пожалуйста, делайте Comment.where(article: a).delete_all
и он тупо выполнит один запрос
просто нужно понимать, по дефолту orm не имеет права брать и мочить все
возникнет неконсистентность
то есть если у вас есть логика на удаление, то как бы вы ни работали (через orm или мимо), вам придется эту логику реализовать
и тогда вы будете удалять комменты по одному в любом случае
чтобы выполнить эту логику
тут рельсы кстати помогают, можно сделать так Article.find_each do |comment| ….
тогда он будет доставать их из базы батчами по тысячу
что суперудобно для длительных массовых обновлений
меня пугает эта гробовая тишина
поговорите со мной

zipofar [23:05]
Короче минусов нет

mPut [23:05]
На удивление все очень понятно!

kirill.mokevnin [23:05]
orm не принуждает вас страдать, если вы ее понимаете то вы всегда можете уйти на уровень ниже

aelaa [23:05]
там про консистентность вопрос возник

ivana [23:05]
если рядом есть обычный круд по таблицам, то нет

dimonnwc3 [23:06]
так че есть смысл юзать рельсы в 2018?

kirill.mokevnin [23:06]
кто то должен был поднять этот вопрос!
нет, в топку рельсы, пишите процедуры в базе!
окей!
давйате наконец-то в кишки
вопрос такой
прошло 2 часа
подозреваю все устали
че делать будем?
про кишки будем или нет?
про “как работает снаружи” мы закончили

mPut [23:07]
Почему со всем огромным размером комьюните ЖС в нем не появился такого же уровня орм?

ivana [23:07]
а есть варианты? :kolobok:

kirill.mokevnin [23:07]
дальше если только вопросы от вас

mPut [23:07]
Давайте про кишкиЙ

kirill.mokevnin [23:07]
@mPut я могу это объяснить, но как нибудь потом

ivana [23:08]
так такой орм можно накостылить вроде самому

kirill.mokevnin [23:08]
чет народу мало осталось

zipofar [23:08]
От создателя lisp на 1с

igat [23:09]
когда выбирать AR vs DataMapper  и что еще там бывает?

Vladislav Dobrovolskiy [23:09]
Коллекция комментов в посте подтягивается лениво? А если иногда надо по всей коллекции бегать, а иногда нет?

mPut [23:09]
И про датамаппер интересно услышать, разницу понять.

zipofar [23:09]
Да, когда есть смысл?

kirill.mokevnin [23:10]
Коллекции всега можно сказать как грузиться
лениво или не лениво
через includes
короче во всех orm довольно много опций
да есть еще проблема n+1 и ее надо уметь делать
но тут дело не в orm а в том что код пишут люди со слабой подготовкой
описывать не буду, загуглите select n + 1
грубо говоря запросы в цикле
про datamapper в двух словах чтобы опять же в кишки уйти
это гораздо более сложная схема
в нем сущности вообще отделены от базы
тоесть все что касается персистентности живеть свое отдельной жизнью, а сущности отдельной. Сущности ничего не знают про существование базы, а слой персистентности умеет сущности сохранять и загружать из базы
и такой подход типа позволяет быть более гибкими что очевидно
можно как угодно маппится на базу, или даже иметь часть сущностей вообще в другом месте

zipofar [23:13]
Но жрёт?

kirill.mokevnin [23:13]
типа скрестить разные базы
главная сложность это абстракция
как вы понимаете она выше уровнем
причем эта сложность часто уже не оправдана
поэтому так популярен activerecord
то есть проще страдать от ограничений AR и костылить чем фигачить мегаабстракции и только вася понимает что там происходит (edited)
плюс много неконсистентности один фиг
эх это еще один важный вопрос про orm но мы его опустили, ладно это в следующий раз)
щас буду по верхам чтобы накидать

mPut [23:15]
Какой вопрос?

kirill.mokevnin [23:15]
про консистентность

zipofar [23:15]
Что называется, кода много, толку чуть

kirill.mokevnin [23:15]
хотя надо сказать все же
orm очень сложные в том числе потому что пытаются сделать все правильно
вот представьте
у меня в память загружен коммент
а рядом есть статья
a
article
причем комменты этой статьи загружены в память
article.comments не делает запроса в базу
теперь вопрос, объект comment который отдельно и тот который лежит в comments это один и тот же объект?
подразумевается что этот объект принадлежит статье

ivana [23:16]
а если их уже кто-то поменял в базе?

kirill.mokevnin [23:17]
вот вот, а следующий момент, если я удалю коммент c.destroy
то что будет в article.comments?
понимаете? (edited)
будет самая настоящая жопа
потому что все уже в памяти

kirill.mokevnin [23:17]
у вас сразу происходит рассинхрон

mPut [23:17]
Но у нас же все идет через код,

kirill.mokevnin [23:17]
и с этим сделать ничего нельзя

zipofar [23:17]
Так от этого хоть как не спастись

kirill.mokevnin [23:18]
да и попытка построить идеальную систему в которой все синкается сквозь все сущности обречена на провал

kirill.mokevnin [23:18]
от этого спастись невозможно нигде
везде будет все плохо
знаете почему при этом все прокатывает?

mPut [23:18]
Тоесть при артикл.дестрой удалится и объект из памяти

ivana [23:18]
потому что всем пофиг

kirill.mokevnin [23:18]
потому что мы живем в мире розовых пони (в вебе), в котором все умирает после того как закончился запрос
и дальше все с нуля
и вроде как проблемы не видно
но если у вас долгоживущие процессы
то там легко можно напороться
ну а дальше по веренице можно задать еще тысячу вопрос на которые нет нормального ответа
самый примитивный

zipofar [23:19]
Надо блочить

kirill.mokevnin [23:19]
вот есть article.comments << comment который позволяет добавлять коммент в статью
а есть comment.article = article который добавлять статью в коммент
теперь смотрите, у нас и article и comment в памяти и мы хотим добавить comment в статью
то получается что добавление коммента в статью должно добавлять статью в коммент
и наоборот

ivana [23:20]
а нефиг двусторонние связи держать

kirill.mokevnin [23:21]
налицо взаимная рекурсия
и что делать то?
у вас код просто уйдет в блок

ivana [23:21]
односторонние только

kirill.mokevnin [23:21]
и тут мы открываем Doctrine (популярная ORM на php) и там написано что мол ребята, чтобы этого не было делайте только так

mPut [23:21]
Осталось выбрать сторону

kirill.mokevnin [23:21]
и прямо описание подхода
что мол корневая сущность права, поэтому надо всегда добавлять коммент в статью
поэтому они такие сложные и все равно в issue тыщи ошибок
и вопросов

zipofar [23:23]
У всего есть свои ограничения

kirill.mokevnin [23:23]
данная проблема фундаментальна - мутабельность
изменяемое состояние порождает эту дикую сложность
кстати многие из этих проблем отсутствуют в фп языках (edited)

zipofar [23:24]
Но теперь, понятно, что это не просто маппинг, но ещё и плюшки

kirill.mokevnin [23:24]
плюшек невероятно много да
например хорошие orm позволяют делать кастомный маппинг
то есть вы можете создать свой собственный тип и описать как его маппить
из стандартного рельсовый орм позволяет храрнить в поле структурированные данные
он сам сериализует и десериализует
в json или yaml
а в базе это текстовое поле
мы этим часто пользуемся
Переходим к мякотке
a = Article.new
создание статьи
a.title = ‘lala’
сеттер

zipofar [23:25]
Как хорошо, что пхп мир все эти идеи использует

kirill.mokevnin [23:25]
давайте предположим что я реализовал сеттер так, что на установку он шлет письмо
что будет если я сделаю Article.find 4? (edited)

ivana [23:26]
так а не записан в базу еще

santos [23:26]
Куда шлет?

kirill.mokevnin [23:26]
не важно, просто шлет
если я из базы делаю выборку, будет ли вызван этот сеттер для установки свойства из базы?
при конструировании объекта
отправится ли письмо снова?
ну или я в конструкторе это сделал вообще
отправку письма
вот такой я любитель побочных эффектов

santos [23:27]
да

someden [23:27]
да

ivana [23:27]
в конструкторе - если не ленивая загрузка то да имхо

zipofar [23:27]
Ещё и такие фортеля можно!?

kirill.mokevnin [23:28]
хехе, вот вы и попались
не отправится
ни в одной нормальной orm
но если “да тут пара функций” то отправится
:smile:
я должен сделать небольшую ремарку, почему я такой шибко умный про orm, было время что я реализовывал собственную и потратил на это некоторое приличное время попутно разобрав по косточкам doctrine

ivana [23:28]
а как он поймет что надо делать а что нет?

kirill.mokevnin [23:29]
вот вот
тут главное другое
почему он так вообще делает
подумайте про семантику процесса
когда мы выбираем из базы, то мы создаем новое?

zipofar [23:29]
Нет

mPut [23:29]
Нет очевидно

kirill.mokevnin [23:29]
нет, orm обязана вернуть нам то чт омы положили в первозданном виде
это одна из ключевых ее задач
создать иллюзию отсутствия процесса сериализации
типа базы нет, мы просто взяли как будто бы из репозитория
просто положили туда и взяли объект обратно

santos [23:30]
Объект ведь создается

ivana [23:30]
но ведь конструктор объекта вызовется?

kirill.mokevnin [23:30]
а сделать это можно только одним сопсобом, пойти вобход стандартного апи
не вызывается
ребят, это называется метапрограммирование
во всех языках
объект будет создан без вызова конструктора и без вызова сеттеров

igrishaev [23:30]
насчет запросов вида `where id in (?, ?, ?)`, не все так гладко. Я видел доклад одного ДБА который люто поносил рельсы как раз за это, когда передается 10.000 айдишников и база умирает, в то время как джоин был бы быстрее. И у нас в старых проектах везде было зашито ограничение, что не больше 100 айдишников, иначе ошибка

kirill.mokevnin [23:30]
orm пропихнет все внутрь напрямую!
@igrishaev абсолютно верно, но ты ведь понимаешь что это не рпоблема рельс, они делают то что их просят
если тебе нужно выбрать 10 тысяч, то делай joins (edited)
юзать для этого includes неверно

igrishaev [23:31]
это называется prefetch_related в терминах ORM, ручной джоин. С ним тоже можно хлебнуть.

kirill.mokevnin [23:31]
окей, про find понятнО?
orm не такая умная чтобы понимать какие у вас там сеттеры и конструктор
и ваще что вы делаете
единственная гарантия это идти в обход горы

ivana [23:32]
проще следать конструктор без побочки и фабрику если нужна побочка

mPut [23:32]
Нет, но боюсь так просто мне не объяснить этот момент

kirill.mokevnin [23:32]
объясню как это работает, есть такая штука во всех языках reflection api (edited)
функции которые позволяют менять программу на ходу
например создать новый класс просто в цикле
в ruby нет отдельного reflection api оно встроено прямо в язык
то есть там метапрограммирование делается так же легко как и обычноые
в других языках есть спец подсистема с набором модулей и классов
покажите плс пример в ваших языках
в js кстати с этим тоже довольно просто, можно тупо прототип менять (хотя на самом деле не так гибко как в руби)
php/java/python

ivana [23:34]
у меня в языках нет рефлекшена ) в джаве помню баловался

zipofar [23:35]
Т.е оно переделает конструктор?

denvlsv [23:35]
Рефлекшн же антипаттерн, не?

ivana [23:35]
это детей пугают так

kirill.mokevnin [23:36]
ха
без рефлекшена у вас бы не было ничего из того что вы любите
ни инверсии зависимостей
ни анализаторов всяких хитрых
ни orm

santos [23:36]
`public object ReflectionClass::newInstanceWithoutConstructor ( void )`

kirill.mokevnin [23:36]
рефлекшены это на чем основаны все мощные либы

santos [23:37]
Или на костылях:
```<?php
function createInstanceWithoutConstructor($class){
    $reflector = new ReflectionClass($class);
    $properties = $reflector->getProperties();
    $defaults = $reflector->getDefaultProperties();
            
    $serealized = "O:" . strlen($class) . ":\"$class\":".count($properties) .':{';
    foreach ($properties as $property){
        $name = $property->getName();
        if($property->isProtected()){
                $name = chr(0) . '*' .chr(0) .$name;
            } elseif($property->isPrivate()){
                $name = chr(0)  . $class.  chr(0).$name;
            }
            $serealized .= serialize($name);
            if(array_key_exists($property->getName(),$defaults) ){
                $serealized .= serialize($defaults[$property->getName()]);
            } else {
                $serealized .= serialize(null);
            }
        }
    $serealized .="}";
    return unserialize($serealized);
}
```

kirill.mokevnin [23:37]
вот оно
да
то есть программа которая анализирует программу для модификации программы
после всяких лиспов и рубей это вообще нормально
там люди так живут
остальные конечно слегка шокируются

ivana [23:38]
ладно, конструктор не выполнится. но если я в сеттер впихнул отправку письма - тоже не будет?

kirill.mokevnin [23:38]
https://github.com/spring-projects/spring-framework/search?utf8=%E2%9C%93&q=Reflection&type=
в коде 231 упоминание
https://github.com/doctrine/doctrine2/search?utf8=%E2%9C%93&q=Reflection&type=
78 (edited)
и там прямо по списку видно что это все что мы обговаривали
https://github.com/hibernate/hibernate-orm/search?utf8=%E2%9C%93&q=Reflection&type=
180
```protected DataSource dataSource() {
        DataSource dataSource = ReflectionUtil.newInstance( "org.h2.jdbcx.JdbcDataSource" );
```
вы слегка в шоке да?
так что современные плюшки невозможны без таких финтов
вам бы пришлось писать на порядки больше кода

zipofar [23:40]
Попробуй отдебажь

kirill.mokevnin [23:40]
в либах рефлекшены абсолютно уместны
их использует множество людей, там продумано как ошибки выводить
с этим проблем нет
но если вы в прикладном коде начинаете махать налево и направо без понимания
то да, можно создать себе адовых проблем
но можно и не создать если делать все грамотно
собственно как и любой мощный инструмент он дает мощь и не прощает глупость

zipofar [23:42]
Видишь класс, а его нет

kirill.mokevnin [23:42]
в руби это так всегда и работает
видишь метод, а его нет
:trollface:
окей, поехали дальше
последняя штука которую разберем
dirty
это довольно важный механизм
```irb(main):066:0> c = Comment.last
  Comment Load (0.2ms)  SELECT  "comments".* FROM "comments" ORDER BY "comments"."id" DESC LIMIT ?  [["LIMIT", 1]]
=> #<Comment id: 6, commentor: "kirill", body: nil, article_id: 2, created_at: "2018-03-04 08:32:54", updated_at: "2018-03-04 08:32:54">
irb(main):067:0> c.body = 'nana'
=> "nana"
irb(main):068:0> c.save
   (0.1ms)  begin transaction
  Article Load (0.1ms)  SELECT  "articles".* FROM "articles" WHERE "articles"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  SQL (0.5ms)  UPDATE "comments" SET "body" = ?, "updated_at" = ? WHERE "comments"."id" = ?  [["body", "nana"], ["updated_at", "2018-04-29 20:43:30.743483"], ["id", 6]]
   (2.6ms)  commit transaction
=> true
```
как он узнал что надо обновить только body?

zipofar [23:44]
Сравнил

kirill.mokevnin [23:44]
что с чем?

someden [23:44]
Или следит

ivana [23:44]
или выставил флаг при сеттере (edited)

kirill.mokevnin [23:44]
да
в смысле и то и то
@ivana знаешь почему подход с флагом на сеттере плохой?
раньше в рельсах так было

ivana [23:45]
пока нет

kirill.mokevnin [23:45]
что легко приводило к проблемам
в руби строки изменяемы
:wink:
ты делаешь что нибудь типа comment.body.capitalize!
и comment.save
и ничего не происходит
было даже спец апи для того чтобы пометить поле грязным

santos [23:45]
Зачем `select articles`?

ivana [23:45]
потому что ссылка та же

kirill.mokevnin [23:45]
comment.body_will_change
потому что сеттер не вызвался
флаг же
мы просто взяли данные и напрямую их изменили
поэтому при загрузке из базы orm где то внутрях прячет origin
исходные значения
в ActiveRecord как правило в том же объекте который выбирался

ivana [23:46]
какая жуть
проще все поля обновлять

kirill.mokevnin [23:46]
```irb(main):073:0> a = Article.last
  Article Load (0.2ms)  SELECT  "articles".* FROM "articles" ORDER BY "articles"."id" DESC LIMIT ?  [["LIMIT", 1]]
=> #<Article id: 2, title: "Asdfadfasdf", text: nil, created_at: "2018-03-04 08:28:54", updated_at: "2018-04-29 20:35:52">
irb(main):074:0> a.title
=> "Asdfadfasdf"
irb(main):075:0> a.title = nil
=> nil
irb(main):076:0> a.title_was
=> "Asdfadfasdf"
```
не проще, ты можешь вызывать триггеры
orm продумывает гораздо больше моментов чем ты думаешь

mPut [23:47]
И при сайве все поля сравниваются с теми что были при загрузке?

ivana [23:47]
а нефиг вешать триггеры на сеттеры :slightly_smiling_face:

kirill.mokevnin [23:47]
я про триггеры в базе
orm пытаются не сломать ничего
ну и оптимизация да
да сравниваются
но тут есть задсаа
засада

ivana [23:48]
но в базе мы не можем вольничать триггерами - у нас же актив рекорд? или можем?

kirill.mokevnin [23:48]
можем конечно
ктож помешает
понятно что ты можешь нагородить
но orm  ведет себя таким образом чтобы не причинить вреда по максимуму
это же касается и загрузки из базы с рефлексией
в продвинутых orm данные сохраняются рекурсивно, тоесть если я обновил не только статью но и то что в ней лежит
то вызов save рекурсивно запустить сохранение на всех зависимых сущностях
в транзакции

ivana [23:49]
сравнивать с мутабельными объектами дорого

kirill.mokevnin [23:49]
и вот тут возникает проблема, сравнение может быть мега дорогим
а уж если цепочки длинные то еще хуже
в итоге ииспользуют гибридные подходы для dirty check
когда и на сеттер флаг и сравнение
а самые умные orm вообще позволяют руками устанавливать тип dirty для сущностей

ivana [23:50]
итишкин кот

kirill.mokevnin [23:50]
в doctrine их вроде три вида
хехе

ivana [23:50]
а ведь хотели сделать как проще

kirill.mokevnin [23:51]
в общем ребят я рассказ лишь малую часть про устройства orm но время уже полно, заканчиваем. Всем спасибо) пока еще готов отвечать на вопросы
главное я думаю вы поняли, orm чертовски сложная штука

ivana [23:51]
про отправку письма при сеттере все таки что?

mPut [23:51]
Сравнение происходить только для мутабельных типов?

kirill.mokevnin [23:51]
она не вызывается же
как и конструктор
все данные при извлечении из базу записываются напрямую в объект минуая паблик апи

santos [23:51]
Как лучше всего изучить ORM? Написать свою?

ivana [23:51]
а как валидация вызывается тогда?

someden [23:51]
Как всегда это был лучший слаконар в моей жизни)

kirill.mokevnin [23:51]
на загрузку никак конечно
валидации только при сохранении
аааа я еще один момент забыл интересный
вы знаете что после сохранения данные всегда перечитываются из базы?

ivana [23:52]
для верности?

kirill.mokevnin [23:52]
то есть делается save а в зарпосах видно что данные этой сущности перечитываются
из за возможных триггеров

uunnamed [23:52]
похоже что схема  проблема -> решение -> 3 проблемы -> 9 новых решений, растет по экспоненте)

kirill.mokevnin [23:52]
опять же orm пытается делать все чисто

dimonnwc3 [23:52]
что по поводу js? почему с таким большим компьюнити, нету аналогичнх орм?

kirill.mokevnin [23:52]
по js разговор не на 2 минуты
давайте на днях обсудим

zipofar [23:53]
js это фронт
:grin:

mPut [23:53]
Давно уже нет.

ivana [23:53]
как всегда - проще написать свою орм, простую как 3 копейки и следовать конвеншенам только

kirill.mokevnin [23:53]
я вам щас прмяо код покажу как этот сетап сущностей происходит

ivana [23:54]
запретить триггеры - и куча проблем уйдет

santos [23:54]
Вопрос не по теме: почему такой формат объяснения материала?

Maida [23:54]
joined #general.

kirill.mokevnin [23:55]
https://github.com/mokevnin/dogma/blob/master/lib/dogma/mapping/class_metadata.rb
lib/dogma/mapping/class_metadata.rb
```module Dogma
  module Mapping
    class ClassMetadata < ClassMetadataInfo
      def identifier_values(entity)
        #TODO compose keys
```
 Show more
mokevnin/dogmaAdded by GitHub
```def set_value(entity, field_name, value)
        entity.instance_variable_set "@#{field_name}", value
      end
```
вот, вход прямо в сущность напрямую через рефлексию
@santos по сравнению с чем?
вебинаром? я всегда пишу из горящего танка

ivana [23:56]
говорящего

santos [23:56]
С туториалом, статьей, например

kirill.mokevnin [23:56]
это несравнимые форматы вообще

mPut [23:57]
Позадавай статье столько вопросов,да. )

kirill.mokevnin [23:57]
вы знаете что такое сделать туториал особенно по такой теме? Это недели работы и все равно будет плохо

santos [23:57]
А по итогам делаете какое-то резюме?

kirill.mokevnin [23:57]
потому что нет обратной связи
https://github.com/Hexlet/hexlet-slack-archive
Hexlet/hexlet-slack-archive
Архивы хороших бесед из Слака Хекслета
Watchers
62
Stars
199
Forks
13
Last updated
3 days ago
Hexlet/hexlet-slack-archiveSep 19th, 2015Added by GitHub
но это на ответственности комьюнити
кто хочет тот и добавляет в вики

zipofar [23:58]
А вьюхи пр вызывают к моделям?
привязывают

kirill.mokevnin [23:59]
какие такие вьюхи?

kirill.mokevnin [00:00]
в базе чтоли?

zipofar [00:00]
Те которые в SQL (views)

kirill.mokevnin [00:00]
черт его знает как orm с ними работают, я никогда так не делал
надо гуглить
кстати забыл, за dirty check в orm отвечает unit of work (edited)
оно прямо как паттерн описано можно легко загуглить
так же есть описание в архитектуре корп приложений фаулера, книга неплохая кстати

ivana [00:03]
спасибо, было интересно и познавательно

zipofar [00:03]
Надо и в вакансиях писать - знание ar:kolobok:
Да. Появился порядок в голове

Вертосексуал [00:04]
Узнал столько новых слов)

ivana [00:04]
Все гораздо хуже - появилась шальная мысль написать свою орм