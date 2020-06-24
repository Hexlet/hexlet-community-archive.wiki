
zzet Yesterday at 4:53 PM
мне плакать хочется, когда я слушаю про то, что народ action_cable использует

Alexander Vagin  20 hours ago
а ты не сдерживай слез, реви реви
:heart:
2
:peepo_love:
1


Igor Inkovskiy:elixir:  20 hours ago
ведь ты не всерьёз в своей любви? :hm:
:heavy_plus_sign:
1


Igor Inkovskiy:elixir:  20 hours ago
похоже на пароль на вечеринку кому под 40 :slightly_smiling_face:
:toxic:
1


irastypain:rocket:  20 hours ago
Нужно только action_cable, как птиц, покормить с руки) (edited) 

Alexander Vagin  20 hours ago
:peepo_cry2:

vtm:elixir:  20 hours ago
а anycable?

Ignatiy Grigorashchenko  20 hours ago
А чем так плох action_cable если не секрет?

zzet  20 hours ago
для прототипа это норм, для продакшена - дорого шо пипец

Eugene  20 hours ago
дорого в плане чего?

zzet  20 hours ago
дорого в плане коннекшенов. вот типовой action_cable через что “работает” с долгоживущими конектами? что является вебсокет сервером?

m1neral  19 hours ago
90% не вникает, как там все устроено.
гем поставили, значит должно работать в соответствие описанию и точка.
и бедная пума будет носилываться, как не в себя.
Для вебсокетов очень крутое решение - https://github.com/centrifugal/centrifugo (edited) 

vtm:elixir:  19 hours ago
у нас такая штука работает https://github.com/edgurgel/poxa

edgurgel/poxa
Pusher server implementation compatible with Pusher client libraries.
Website
http://poxa.herokuapp.com/
Stars
833
<https://github.com/edgurgel/poxa|edgurgel/poxa>edgurgel/poxa | May 31st, 2013 | Added by GitHub

vtm:elixir:  19 hours ago
тут все прикол в том, что мжоно с пушера переехать почти безболехненно

Eugene  19 hours ago
Есть куча продакшенов которых сидят 10-20-100 пользователей. Там "не дорого" (edited) 

zzet  19 hours ago
100 пользователей = 100 коннектов
средняя конфигурация среднего инстанса подразумевает 16 коннектов пумы
100 / 16 = 7 инстансов
средняя стоимость 1 инстанса - Х
Можем еще посчитать число коннектов к базе (если опять же без использования, например, того же pgbouncer) это становится ощутимо на предявляемык к серверу базы требований
а все из-за того, что не знаем матчасть
:heavy_plus_sign:
1


zzet  19 hours ago
берем ту же центрифугу - и все сводится к 2 инстансам и тому же результату

zzet  19 hours ago
куда кидать номер карточки для перевода сэкономленных денег? На пиво нам хватит )

vtm:elixir:  19 hours ago
лучше счет в битках :trollface_kek: (edited) 

Eugene  19 hours ago
а где почитать про эти конекшены? (edited) 

Eugene  19 hours ago
звучит очень странно, ей богу

Eugene  19 hours ago
как тогда такие бенчмарки читать https://nebulab.it/blog/actioncable-vs-anycable-fight/ ? Где action cable выдерживает 10к параллельных соединений?

NebulabNebulab
Action Cable vs AnyCable: fight! - Nebulab
Action Cable, or AnyCable, that is the question. In this article we compared them analyzing their respective performance. Let’s see the results!(62 kB)
Reading Time
5 minutes
https://nebulab.it/blog/images/articles-images/actioncable-vs-anycable-fight/tug_of_war-0c96189a.jpg

Eugene  19 hours ago
или ты что-то другое имеешь в виду? @zzet

zzet  19 hours ago
Обожаю такие бенчмарки.

zzet  19 hours ago
а теперь по порядку - мы говорили про дефолт. а тут уже не совсем дефолт. Тут отдельный application == отдельный сервер

zzet  19 hours ago
второе - он пустой. принимает соединение и в лупе обрабатывает события, которых нет. Дай нагрузку и у тебя бенчмарк сразу упадет и очень сильно. Просто, например, если гонять hello world

Eugene  19 hours ago
ну с какой скоростью гонять? Если 100 пользователей, каждый раз в 5 секунд будет отправлять сообщение - у меня сервак не справится?

zzet  19 hours ago
какое сообщение?

Eugene  19 hours ago
хеллоу ворлд

Eugene  19 hours ago
тупо слать данные на сервер, или получать от него раз в 5 секунд

zzet  19 hours ago
если дефолт конфигурация (когда через пуму они идут) нет

zzet  19 hours ago
если как в бенчмарке описано да

zzet  19 hours ago
НО!

zzet  19 hours ago
но у тебя уже отход от дефолта

Eugene  19 hours ago
а что будет при дефолтном способе?

zzet  19 hours ago
504 для обычных пользователей

zzet  19 hours ago
это long live connection. для того, чтобы у тебя рельса не держала такие коннекты - перед ней ставят вебсервер. пума - это не вебсервер, это аппликейшен сервер

Eugene  19 hours ago
а, ты об этом. О случаях, когда напрямую в пуму из интернета запросы получают?

Eugene  19 hours ago
Т.е. если у меня nginx перед пумой, мне action cable сойдет?

zzet  19 hours ago
https://edgeguides.rubyonrails.org/action_cable_overview.html#standalone

Ruby on Rails Guides
Action Cable Overview — Ruby on Rails Guides
Action Cable OverviewIn this guide, you will learn how Action Cable works and how to use WebSockets to incorporate real-time features into your Rails application.After reading this guide, you will know: What Action Cable is and its integration backend and frontend How to set up Action Cable How to set up channels Deployment and Architecture setup for running Action Cable(13 kB)
https://avatars.githubusercontent.com/u/4223

zzet  19 hours ago
давай будем отталкиваться от основного гайда, который все читают и на него пальцем показывают

zzet  19 hours ago
вот тебе пума тут

zzet  18 hours ago
а теперь давай обсудим как работает пума

zzet  18 hours ago
что там за режим кластеризации и как это вообще работает

zzet  18 hours ago
про форки процесса и про треды в этих процессах

zzet  18 hours ago
и про то как оно обрабатывает соединения

zzet  18 hours ago
ответы на этот наброс и как раз ответ на твой вопрос

zzet  18 hours ago
повторюсь - для маленького бложика и задачки в реалтайме счетчики обновлять - да, хватит

zzet  18 hours ago
если это что-то большое - нет, не хватит

zzet  18 hours ago
потом будут костыли как в статье с бенчмарками, потом будешь плеваться что с этим связался :slightly_smiling_face:

Eugene  18 hours ago
Т.е. если у меня nginx перед пумой, мне action cable сойдет?

zzet  18 hours ago
ок, смотрю троллинг начался :slightly_smiling_face:

zzet  18 hours ago
ок, у меня с полчасика есть :slightly_smiling_face:
@plugin73 попахивает слаконар-собесом ) только пока не понятно кто кого собеседует :slightly_smiling_face:

Eugene  18 hours ago
я не троллю

Eugene  18 hours ago
так да, или нет?

Alexander Vagin  18 hours ago
:popcorn:

Alexander Vagin  18 hours ago
может вы на нашем канале побенчмаркаетесь?

zzet  18 hours ago
ща, бенчмаркалку расчехлю

vtm:elixir:  18 hours ago
:popcorn: я жду когда будет про phoenix

Alexander Vagin  18 hours ago
так чтоб молодежь охренела от ваших знаний

zzet  18 hours ago
@vtm кыш

Alexander Vagin  18 hours ago
во и виталю возьмите

vtm:elixir:  18 hours ago
меня не взяли

Alexander Vagin  18 hours ago
потрачено.

Eugene  18 hours ago
бля нахера все это? Я же просто вопрос задал про нгикс. Ну окажется что кабель медленный, ну и что? С этим никто не спорит

Eugene  18 hours ago
Я лишь пытаюсь понять границы применимости кабеля, а @zzet пишет так, словно его ни при каких обстоятельствах нельзя использовать на проде.

vtm:elixir:  18 hours ago
@apavlyut, вроде бы его юзал на проде

zzet  18 hours ago
NGINX тут не решает ничего. У него задача простая - взять клиента (установить соединение с ним), сделать запрос в твой бек (например пуму) и полученный запрос кинуть клиенту обратно. То есть реальное соединение тут держит nginx, не пума
когда у тебя история с вебсокетами, ситуация меняется.
Соединение держит nginx. Потом он устанавливает соединение с websocket сервером (пума?) и держит соединение с ним.
Таким образом, число соединение (вебсокет) ограничено числом соединений, которые может себе позволить поднятая пума

zzet  18 hours ago
например, у тебя 4 cpu и ты знаешь что ресурсов CPU не будет использоваться от слова совсем. Тогда ты можешь себе позволить сделать 25 тредов в каждом процессе. И в такой конфигурации 100 соединений будут будут благополучно установлены

Eugene  18 hours ago
а 101 свалится?

zzet  18 hours ago
не установит соединение

zzet  18 hours ago
да, свалится

Eugene  18 hours ago
почему тогда пусть даже отдельная пума держит 10к?

Eugene  18 hours ago
у нее 10к тредов?

zzet  18 hours ago
подними истанс и дай мне его пощупать :slightly_smiling_face:

zzet  18 hours ago
10к тредов (соединений) моя любимая задачка на собеседовании

vtm:elixir:  18 hours ago
про apache vs nginx?

zzet  18 hours ago
@plugin73 помнишь байки Валкина?)

zzet  18 hours ago
https://en.wikipedia.org/wiki/C10k_problem (edited) 

Eugene  18 hours ago
а все-таки?

zzet  18 hours ago
Ну я предложил вариант урегулирования несогласия - практический

zzet  18 hours ago
могу vps выдать :slightly_smiling_face:

Eugene  18 hours ago
нет, я не пытаюсь спросить

Eugene  18 hours ago
я просто спрашиваю
:trollface:
3


Eugene  17 hours ago
RAILS_ENV=production rails s
=> Booting Puma
=> Rails 5.2.4.3 application starting in production
=> Run `rails server -h` for more startup options
Puma starting in single mode...
* Version 3.12.6 (ruby 2.4.2-p198), codename: Llamas in Pajamas
* Min threads: 5, max threads: 5
* Environment: production
* Listening on tcp://0.0.0.0:3000
@zzet Если я так стартую пуму, то после 5 вебсокет коннектов, остальные должны отваливаться и прочие запросы тоже? Я правильно тебя понял? (edited) 

Eugene  17 hours ago
нет, я не пытаюсь спросить
)) Я имел в виду "не пытаюсь спорить"

Alexander Pavlyut:mjolnir:  17 hours ago
но вышло хорошо

Alexander Pavlyut:mjolnir:  17 hours ago
я гоняю свою акшон кабли на хероке диносах

Alexander Pavlyut:mjolnir:  17 hours ago
все живы здоровы - anycable ждал про запас, но так и не понадобился

Alexander Pavlyut:mjolnir:  17 hours ago
у меня не фейсбук - мобильные приложухи для курьеров

Alexander Pavlyut:mjolnir:  17 hours ago
сейчас на смене 300-400 примерно, все онлайн

Alexander Pavlyut:mjolnir:  17 hours ago
два диноса, вроде по стандартному размеру там все

Alexander Pavlyut:mjolnir:  17 hours ago
пума

Alexander Pavlyut:mjolnir:  17 hours ago
очень радует что все просто работает и не имеет мозги, знаю что должны быть проблемы - пока нет

Alexander Pavlyut:mjolnir:  17 hours ago
ходят неподтвержденные слухи что хероку не особо ограничивает коннекшны - там лимиты упрутся в коннекшны с редисами, дальше с постгресами и тд - но это хероковская проблема, в смысле органичения - с этим я живу в норме. Что надо докупаю

zzet  17 hours ago
https://hexlet-ru.slack.com/archives/C06C9JN2Z/p1592927077473800?thread_ts=1592916795.455000&cid=C06C9JN2Z
старт приложения никак не раскрывает вопрос конфигурации. Но если мы говорит про stateful persistent connection - то да, 5 тредов, 5 коннектов можно держать persistent, 5 пользователей

Eugene
RAILS_ENV=production rails s
=> Booting Puma
=> Rails 5.2.4.3 application starting in production
=> Run `rails server -h` for more startup options
Puma starting in single mode...
Show more
From a thread in #ruby | Yesterday at 7:44 PM | View reply

zzet  17 hours ago
ruby 2.4.2-p198
поддержка закончена
https://www.ruby-lang.org/en/news/2020/04/05/support-of-ruby-2-4-has-ended/
:wink:

zzet  17 hours ago
А еще у меня есть гвоздь в крышку гроба для action_cable :slightly_smiling_face:
message ordering
action cable никак не гарантирует соблюдение последовательности доставки сообщений (сообщения отправленные через него не содержат никаких порядковых номеров и последовательность на основании самих сообщений никак не может быть восстановлена (про данные внутри сообщения не говорим))

Eugene  17 hours ago
каким образом у павлюта по несколько сотен клиентов работают?

vtm:elixir:  17 hours ago
Magic

vtm:elixir:  17 hours ago
Я думаю что вебсокет с редисом работает, но это не точно

Alexander Pavlyut:mjolnir:  16 hours ago
конечно же редис, по другому вы что

Eugene  16 hours ago
редис же не про конекты клиентов с пумой

Eugene  16 hours ago
я серьезно, без троллинга, не понимаю какие тогда коннекты должны отваливаться с пумой у кабеля, что именно @zzet имел ввиду

Alexander Pavlyut:mjolnir:  16 hours ago
у него режимы - либо он в памяти полностью живет, либо в редис кладет очередь

Eugene  16 hours ago
Ну мы тут про дефолтный режим. Дефолтный с редисом

Alexander Pavlyut:mjolnir:  16 hours ago
в проде

zzet  16 hours ago
Редис в данном случае шина данных, так?

zzet  16 hours ago
или я что-то не знаю?)

Eugene  16 hours ago
редис тут для pubsub queue - https://guides.rubyonrails.org/action_cable_overview.html#what-is-pub-sub

Ruby on Rails Guides
Action Cable Overview — Ruby on Rails Guides
Action Cable OverviewIn this guide, you will learn how Action Cable works and how to use WebSockets to incorporate real-time features into your Rails application.After reading this guide, you will know: What Action Cable is and its integration backend and frontend How to setup Action Cable How to setup channels Deployment and Architecture setup for running Action Cable(13 kB)
https://avatars.githubusercontent.com/u/4223

Alexander Pavlyut:mjolnir:  16 hours ago
шина шина

zzet  16 hours ago
ок, тут не шина, да. Не совсем шина
ну смотри, давай на пальцах разберем.
У тебя есть квартира, в ней 5 комнат.
В каждой комнате есть (или можно установить) несколько “телефонов“.
Пользователь заходит в комнату и говорит что ему нужно принимать звонки по такому-то телефону (устанавливается подписка)
дальше он сидит на стуле и ждет, когда к нему поступит звонок (или может сам позвонить)
На этом месте все понятно?

Eugene  16 hours ago
да

zzet  16 hours ago
Вопрос: сколько пользователей может находиться в 1 комнате?

zzet  16 hours ago
В данном случае connection == число пользователей в комнате

Eugene  16 hours ago
ты про то, что у тебя сервак в каждый конкретный момент времени будет обрабатывать максимум 5 или там 16 сообщений? Ну так это не отличается от одновременных http запросов, не?

zzet  16 hours ago
image.png 
image.png



zzet  16 hours ago
это комната. Пока 1 пользователь сидит - она занята

Eugene  16 hours ago
почему тогда моя пума больше 5 вебсокет соединений держит? пинги шлются, сообщения досылаются?

zzet  16 hours ago
Но! Если у тебя вебсокеты реализованы через лонг поллинг - это означает что пользователь заходит, ждет какое-то время, выходит. На его место заходит другой и так до бесконечности

zzet  16 hours ago
Пинги в вебсокет протоколе были придуманы для “установки соединения, если оно разорвано“.

Eugene  16 hours ago
Я стартую пуму с 5 тредами. Создаю 50 вебсокет соединений. Сообщения шлются, все работает.
В чем проблема с ActionCable в этом случае?

Eugene  16 hours ago
ты говоришь, что мне даже на 100 соединений понадобится куча инстансов. Я не понимаю ты имеешь в виду в общем, или какой-то конкретный кейс?

zzet  16 hours ago
ok, я понял на что мы смотрим под разным углом

zzet  16 hours ago
Я считаю negative case, ты positive

zzet  16 hours ago
негативный случай когда вебсокеры работают в режиме over http (потребляют активное соединение)
А может быть positive - когда происходит upgrade http соединения и тогда включается select/epoll/kqueue или что там в бекенде конкретной имплементации

zzet  16 hours ago
если мы говорим про второй кейс - то тут лимит в числе файловых дескрипторов.

Eugene  16 hours ago
во...

Eugene  16 hours ago
а в каком случае будет первый кейс? (edited) 

vtm:elixir:  16 hours ago
ActionCable: Rails 5 WebSocket protocol, uses nio4r for a WebSocket server

zzet  16 hours ago
если про первый - то в числе потенциально возможных коннектах

zzet  16 hours ago
первый случай относится к “старым” или “примитивным” клиентам, что довольно распространено в интернете

zzet  16 hours ago
и при проектировании принято считать что таких будет большинство

zzet  16 hours ago
nio4r
а что он под капотом использует?

vtm:elixir:  16 hours ago
This is why ActionCable uses the nio4r gem, which offers support for epoll, kqueue and poll.

socketry/nio4r
Cross-platform asynchronous I/O primitives for scalable network clients and servers.
Stars
832
Language
C
<https://github.com/socketry/nio4r|socketry/nio4r>socketry/nio4r | Dec 22nd, 2011 | Added by GitHub

zzet  16 hours ago
ну тогда щас лучше стало, да

zzet  16 hours ago
тогда action cable может держать ~1k соединений

Eugene  16 hours ago
А старые клиенты - это старые браузеры в общем случае?

zzet  16 hours ago
старые клиенты - да, старые браузеры (или старые js библиотеки)

Eugene  16 hours ago
Ага, спасибо

Eugene  16 hours ago
Тогда возвращаюсь к своему тезису, что для продакшенов с 10-20-100 активными юзерами кабеля может хватать.
Особенно если можно не поддерживать старые клиенты.

zzet  16 hours ago
так же могут быть кастомные клиенты с примитивной имплементацией протокола (несмотря на то, что есть уже готовые библиотеки, некоторые компании реализуют протокол сами и не инвестируют в это много денег). Почему они это делают? говорят из-за вопросов безопасности

vtm:elixir:  16 hours ago
а число дескрипторов же можно очень большим сделать? (edited) 

Eugene  16 hours ago
ну мы о дефолтном конфиге

Alexander Pavlyut:mjolnir:  16 hours ago
про файловые сокет (puma) дескрипторы posix уже была тема, и это вопросы к пуме потому что она как раз и выедает лимиты на открытие дескрипторов. это же обсуждали рядом с появлением anycable на го и все эти бенчмарки синтетические тоже можно сказать мимо, я тут согласен.
С точки зрения проектирования в теории учитывать грейсфул деградейшн надо - по факту нет. Не все проекты подрастают до бизнес-успеха и потребления, где уже начинаются в комплекте другие проблемы и возможности их решения.
И понятно откуда про лонг-полниг через http идет - да он так пытается, но я везде вижу upgrade и никогда не встречал такой вот старый вид.

zzet  16 hours ago
https://hexlet-ru.slack.com/archives/C06C9JN2Z/p1592933547486200?thread_ts=1592916795.455000&cid=C06C9JN2Z
а тут уже другие истории начинаются

vtm
а число дескрипторов же можно очень большим сделать?
From a thread in #ruby | Yesterday at 9:32 PM | View reply

zzet  16 hours ago
по поводу пумы - а она случайно (пума именно) не вот это использует? https://github.com/ruby/ruby/blob/12afc11fcda570118c03e88cbb72521e33c38f78/io.c#L9021-L9144

io.c:9021-9144
static VALUE
select_internal(VALUE read, VALUE write, VALUE except, struct timeval *tp, rb_fdset_t *fds)
{
    VALUE res, list;
    rb_fdset_t *rp, *wp, *ep;
Show more
<https://github.com/ruby/ruby|ruby/ruby>ruby/ruby | Added by GitHub

zzet  16 hours ago
если да - то все ваши оптимизации коту под хвост

Alexander Pavlyut:mjolnir:  16 hours ago
да селекты

zzet  16 hours ago
ну тогда бисер мечем, господа :slightly_smiling_face:

Alexander Pavlyut:mjolnir:  16 hours ago
расходимся

zzet  16 hours ago
а такой тред красивый был...

zzet  15 hours ago
но на самом деле - тут тот бенчмарк можно вспомнить - там история про hijack

Alexander Pavlyut:mjolnir:  15 hours ago
https://github.com/boazsegev/iodine

boazsegev/iodine
iodine - HTTP / WebSockets Server for Ruby with Pub/Sub support
Stars
677
Language
C
<https://github.com/boazsegev/iodine|boazsegev/iodine>boazsegev/iodine | Oct 18th, 2015 | Added by GitHub

zzet  15 hours ago
ну я тут вернусь в сторону того, что тогда лучше использовать что-то другое :slightly_smiling_face:

vtm:elixir:  15 hours ago
:elixir:
:heavy_plus_sign:
1


zzet  15 hours ago
Виталь, ты просто сидел и ждал, да?
:kekeke:
1


Eugene  15 hours ago
Логотип эликсира - это фиолетовые слезы рубиста

zzet  15 hours ago
Ладно, пойду писать лямбды на питоне :troll:

Alexander Pavlyut:mjolnir:  15 hours ago
короче - если поставить все за балансером все будут живы

Alexander Pavlyut:mjolnir:  15 hours ago
и скейлить инстансы пока денег хватит

Alexander Pavlyut:mjolnir:  15 hours ago
или же вы плохо зарабатываете и дудь вас не пригласит

zzet  15 hours ago
@apavlyut передать ему, что ты про него думаешь?)

Alexander Pavlyut:mjolnir:  15 hours ago
он с тобой работает?

Alexander Pavlyut:mjolnir:  15 hours ago
на питоне лямбды фигачит

zzet  15 hours ago
Я знаю в какой детсад он дитя водит

Alexander Pavlyut:mjolnir:  15 hours ago
звучит как план

zzet  15 hours ago
https://hexlet-ru.slack.com/archives/C06C9JN2Z/p1592934163491100?thread_ts=1592916795.455000&cid=C06C9JN2Z
а мы еще и на го их фигачим (когда нужно с 300ms до 100 спуститься)

Alexander Pavlyut
на питоне лямбды фигачит
From a thread in #ruby | Yesterday at 9:42 PM | View reply

Alexander Vagin  15 hours ago
ребят, а есть краткое саммари?

Alexander Vagin  15 hours ago
для тех, кто пропустил всю переписку) (edited) 

Alexander Pavlyut:mjolnir:  15 hours ago
ребят, а есть краткое саммари?
Юрий будет дуть!

Alexander Vagin  15 hours ago
я уже все прочитал) тред интересный, спасибо :slightly_smiling_face:

vtm:elixir:  15 hours ago
лямбды на aws lambda?

zzet  15 hours ago
лямбды на aws lambda?
да

zzet  15 hours ago
https://hexlet-ru.slack.com/archives/C06C9JN2Z/p1592934373492000?thread_ts=1592916795.455000&cid=C06C9JN2Z
мир! дружба! жвачка!

Alexander Vagin
ребят, а есть краткое саммари?
From a thread in #ruby | Yesterday at 9:46 PM | View reply
:fast_parrot:
1


Alexander Vagin  15 hours ago
action cable будет дудь

vtm:elixir:  15 hours ago
@apavlyut, говорят для ИТ снизят налоги, можешь еще пару тачек на хероку для кабелей взять :trollface_kek:

Alexander Pavlyut:mjolnir:  15 hours ago
да мы уже взяли на контроль - там все выглядит прекрасно

Alexander Pavlyut:mjolnir:  15 hours ago
если это так будет

zzet  15 hours ago
кстати, а это как нибудь можно будет подружить с vat снимаемым зарубежным хостингом?

Alexander Pavlyut:mjolnir:  15 hours ago
елси юрлицо рф - то возможно, но там больше про налоги и ндсы и продажу своего софта и услуг в сфере it

vtm:elixir:  15 hours ago
«С 1 января 2021 года ставка [НДФЛ] повышается с 13 до 15% для тех, кто зарабатывает свыше пяти миллионов рублей в год», — уточнил глава государства. уже подружили с vat (edited) 

zzet  15 hours ago
да ну камон )

zzet  15 hours ago
пока ты ип - забей

zzet  15 hours ago
у тебя свои налоги

vtm:elixir:  15 hours ago
ну да. я вот думаю скоро его закрыть)

zzet  15 hours ago
чо так?

zzet  15 hours ago
уволили?

vtm:elixir:  14 hours ago
релокейт хочу

zzet  14 hours ago
а

zzet  14 hours ago
ну дерзай )
:+1:
1


Eugene  13 hours ago
@zzet а какие задачи вы лямбдами решаете?

naphaso:golang:  12 hours ago
руби-хайлоад-перформанс-оптимизейшон. или как заставить рельсу работать с сотней клиентов (edited) 
:fire:
3


Александр Пащенко:cat2:  10 hours ago
простите что со свиным рулом в калашный ряд.
но всё ж интересно: а что мешает задать пуме 1000 коннектов держать?
или это будет 1000 копий моего рельсового приложения?

Александр Пащенко:cat2:  10 hours ago
это не  в контексте вебсокетов, а вообще. для обычных применений

vtm:elixir:  4 hours ago
https://hexlet-ru.slack.com/archives/C06C9JN2Z/p1592933679486900?thread_ts=1592916795.455000&cid=C06C9JN2Z (edited) 

zzet
https://hexlet-ru.slack.com/archives/C06C9JN2Z/p1592933547486200?thread_ts=1592916795.455000&cid=C06C9JN2Z
а тут уже другие истории начинаются
From a thread in #ruby | Yesterday at 9:34 PM | View reply

vtm:elixir:  4 hours ago
@zzet, расскажешь парочку историй?

vtm:elixir:  4 hours ago
думаю это связано с вопросам Саши

zzet  4 hours ago
https://hexlet-ru.slack.com/archives/C06C9JN2Z/p1592942570497600?thread_ts=1592916795.455000&cid=C06C9JN2Z
у нас есть большой ETL размазанный по SFN и лямбды там мааааленькие шаги. В основном для подготовки данных, трансформации аргументов или выполнения кода, который меньше 15 минут выполняется :slightly_smiling_face:

Eugene
@zzet а какие задачи вы лямбдами решаете?
From a thread in #ruby | Today at 12:02 AM | View reply

zzet  3 hours ago
https://hexlet-ru.slack.com/archives/C06C9JN2Z/p1592954549498200?thread_ts=1592916795.455000&cid=C06C9JN2Z
Если это будут треды - не будет 1000 копий
bundle exec puma
[152] Puma starting in cluster mode...
[152] * Version 4.3.1 (ruby 2.7.1-p83), codename: Mysterious Traveller
[152] * Min threads: 5, max threads: 5
[152] * Environment: development
[152] * Process workers: 2
[152] * Preloading application
[152] * Listening on tcp://0.0.0.0:3000
[152] Use Ctrl-C to stop
[152] - Worker 0 (pid: 174) booted, phase: 0
[152] - Worker 1 (pid: 184) booted, phase: 0
->
ps -auxf
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root       202  0.7  0.0   5752  3504 pts/1    Ss   05:35   0:00 bash
root       207  0.0  0.0   9392  3068 pts/1    R+   05:35   0:00  \_ ps -auxf
root       146  0.0  0.0   5752  3560 pts/0    Ss   05:27   0:00 bash
root       152  2.1  6.5 1350948 266192 pts/0  Sl+  05:28   0:08  \_ puma 4.3.1 (tcp://0.0.0.0:3000) [www]
root       174  0.0  6.1 1350948 247004 pts/0  Sl+  05:28   0:00      \_ puma: cluster worker 0: 152 [www]
root       184  0.0  6.1 1350948 247004 pts/0  Sl+  05:28   0:00      \_ puma: cluster worker 1: 152 [www]

Александр Пащенко
простите что со свиным рулом в калашный ряд.
но всё ж интересно: а что мешает задать пуме 1000 коннектов держать?
или это будет 1000 копий моего рельсового приложения?
From a thread in #ruby | Today at 3:22 AM | View reply

vtm:elixir:  1 hour ago
@zzet, так а все-таки с дескрипторами, в целом в чем проблема сделать 100к дескрипторов?

zzet  1 hour ago
Ни в чем. Проблема только в том, как будут “мониториться” эти дескрипторы. Если это select - это будет не очень оптимально.
Вопрос в том, стоит щас расписывать как работают select/epoll/kqueue? Или народ сначала хочет изучить матчасть и потом можно будет обсуждать?)

Ignatiy Grigorashchenko  39 minutes ago
@zzet а можно ссылочку какую на ресурс с матчастью?)

zzet  36 minutes ago
Информации дофига и она стара как мир https://lmgtfy.com/?q=select+vs+poll+vs+epoll+vs+kqueue

lmgtfy.comlmgtfy.com
LMGTFY
For all those people who find it more convenient to bother you with their question rather than search it for themselves.

zzet  34 minutes ago
В частности, стоит обратить внимание на select + FD_SETSIZE (спойлер про 1024)

vtm:elixir:  33 minutes ago
ну я что-то когда-то читал на эту тему, про io_uring. Но в целом поскольку с этим особо не работаешь, быстро забываешь

vtm:elixir:  26 minutes ago
 В большинстве случаев при написании современных приложений вы будете выбирать между использованием poll и epoll/libevent.
А кто-то вообще сейчас select юзает?

vtm:elixir:  26 minutes ago
читаю эту статью https://habr.com/ru/company/infopulse/blog/415259/

ХабрХабр
select / poll / epoll: практическая разница
При проектировании высокопроизводительных сетевых приложения с неблокирующими сокетами важно решить, какой именно метод мониторинга сетевых событий мы будем испо...(35 kB)
https://habr.com/share/publication/415259/a70c755aaf95625ac59ec5c59d07d73e/?v=1

Alexander Pavlyut:mjolnir:  24 minutes ago
Вот кто еще не нагуглил про селекты и про 1023 (а не 1024 :trollface:) и акшон кабель https://medium.com/@plezi_io/how-actioncable-broke-puma-fcfeceac33b0

MediumMedium
How ActionCable broke Puma
Why iodine and/or AnyCable should be used
Reading time
3 min read
Jan 25th, 2019
(905 kB)
https://miro.medium.com/max/1200/1*jpGNGP9owHhSW_wwomGsqQ.png

Eugene  23 minutes ago
А насколько медленнее 100к дескрипторов будут при селекте?

vtm:elixir:  22 minutes ago
похоже там максимум 1024

Alexander Pavlyut:mjolnir:  22 minutes ago
С ростом (не помню цифры) открытых соединений - на открытие новых соединение будет уходить все больше времени (edited) 

vtm:elixir:  22 minutes ago
я думаю что статья @apavlyut старая, и они epoll юзают

Alexander Pavlyut:mjolnir:  21 minutes ago
ну там матчасть

vtm:elixir:  21 minutes ago
не только на открытие, но и на любые действия

Alexander Pavlyut:mjolnir:  21 minutes ago
да

Alexander Pavlyut:mjolnir:  20 minutes ago
вот как раньше было хорошо - вся эта дискуссия осталась бы в почте

Alexander Pavlyut:mjolnir:  19 minutes ago
надо чтобы хекслет мейл конференцию вввел с сегрегацией по возрастному признаку