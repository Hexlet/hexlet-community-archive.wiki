Kirill Samsonov 19:36
https://github.com/devSchacht/clean-code-javascript на заметку тем, кто не читал Clean Code или не дружит с англ, выжимка best practice
devSchacht/clean-code-javascript
:bathtub: Адаптированные для JavaScript концепции Чистого кода
Stars
92
Language
JavaScript
<https://github.com/devSchacht/clean-code-javascript|devSchacht/clean-code-javascript>devSchacht/clean-code-javascript | Apr 9th, 2017 | Added by GitHub
:+1:
1



2 replies
Last reply today at 20:46View thread
Gyorgy Darvas (Дьордь Дарваш) 20:09
ну и для  php есть https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
kirill.mokevnin 20:12
я там могу вредные советы еще выделить из этих
https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md#аргументы-функций-в-идеале-два-или-меньше – вот это хорошо/плохо должно по совершенно другому критерию оцениваться
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md#функции-должны-делать-что-то-одно вот это лажа полная
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
так просто не работает. Тут другой критерий
это дядя боб SRP типа для функций определил, но оно так не работает
https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md#функции-должны-быть-лишь-одним-уровнем-абстракции идея важная (тут целую книгу нужно писать), но блин, показывать как пример хорошего разбиения три разных класса вместо просто функций
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
это эребор
вводить состояние там где был просто процесс
и потом все начинают думать что классы это решение всех проблем (нет)
https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md#не-используйте-флаги-в-качестве-параметров-функций вопрос поднят хороший, но вывод неверный
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
потому что флаг это не обязательно “разные вещи”
соответственно решение может быть совершенно другим
https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md#не-пишите-в-глобальные-функции вот это полный булшит. Опять классы ни к селу ни к городу.
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
Инверсия зависимостей и глобальные переменные проблема ортогональная тому как хранятся данные
второе вообще не важно для рассматриваемой темы “избегайте глобалов”
https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md#не-используйте-шаблон-одиночка-singleton
описанные проблемы только частично раскрывают проблему и частично притягивают за уши то чего там нет.
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md#избегайте-условных-выражений
вот это опять передргивание
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
имеют смысл оба подхода, все зависит от ситуации. Причем ни один из них не лучшего другого. Это давно известная тема и называется expression problem
ну а показывать что любой свитч надо менять на такое количество классов (сколько кейсов) это ваще простите жесть
дальше устал
)
к этой книге всегда было много претензий
могу сказать что с тех пор как дядя боб ее написал, он многое переосознал
если кто читает его блог
https://github.com/peter-gribanov/clean-code-php/blob/ru/README.md#избегать-текучий-интерфейс-fluent-interface вот тут тоже обман чертов
README.md
# Чистый код на PHP

## Содержание

  1. [Введение](#Введение)
 Show more
<https://github.com/peter-gribanov/clean-code-php|peter-gribanov/clean-code-php>peter-gribanov/clean-code-php | Added by GitHub
то что он описывает имеет отношения только к мутациям. И это нарушение принципа CQS. Тут fluent это вообще следствие этого принципа.
а он выдает его за причину
fluent interface можно и нужно всегда использовать там где immutable chain
Я за вебинар на эту тему
:bleat-man:
могу разложить все это
Gyorgy Darvas (Дьордь Дарваш) 20:26
лучше в письменном виде
kirill.mokevnin 20:26
лучше но тяжлее
меня не хватит
Gyorgy Darvas (Дьордь Дарваш) 20:26
много инфы
Mikhail M 20:26
Даешь вебинар?
kirill.mokevnin 20:26
Угу, надо будет замутить
:catshake:
1

ХОрошая тема разобрать по косточкам эти советы
Сергей Мелодин:spongebob: 20:27
Вебинар в реальность - реалинар?
Kirill Samsonov 20:28
Никто не говорил, что clean code - абсолютная истина
надо любую информацию критически воспринимать
Сергей Мелодин:spongebob: 20:28
Роберт Мартин говорил :kekeke:
kirill.mokevnin 20:28
Кирилл ты не дооцениваешь
я могу тебе так сказать, она настолько наслуху, что очень у многих в списке что почитать она на первом месте
Kirill Samsonov 20:28
прочитал книгу - выделил для себя нужное
kirill.mokevnin 20:28
я регулярно общаюсь с ребятами и рекомендую перключиться на другое
это работает с опытными людьми
Kirill Samsonov 20:29
Это не значит, что пошел применять сразу все безоговорочно
kirill.mokevnin 20:29
работает это негативно
Kirill Samsonov 20:29
это была одна из первых книг кстати, которую я прочитал по программированию
kirill.mokevnin 20:29
даже сюда посмотри, люди ведь не всю книгу целиком переложили
они переложили то что посчитали важным
в тот труд на гитхабе
и там столько косяков (иногда очень серьезных)
это говорит как раз о непонимании
просто потом видны следствия из вот таких вот книг
и конкретно тут претензия к дяде бобу
ты видел его выступления?
он умный дядька
много сделал
но его стиль и подача
он всегда говорит немного свысока, как будто он познал жизнь
Kirill Samsonov 20:30
Причем тут Боб, если человек не видит причину и следствие и начинает бездумно следовать правилам
kirill.mokevnin 20:30
остальные малыши которых надо научить
и книги так же
ну то что авторитеты влияют
люди прислушавают (edited) 
критический аппарат он не в вакууме работает
он появляется от знания предметной области
Kirill Samsonov 20:31
Если ты не можешь выделить для себя причину почему так делать, а просто следуешь - это очень странно
kirill.mokevnin 20:31
тогда все странные
:heavy_plus_sign:
1

возьми те же паттерны
сколько людей по настоящему понимает что они делают зачем и почему
какие были альтернативы
Kirill Samsonov 20:31
Надо просто задавать вопрос почему так делают и применимо ли это к текущей ситуации
kirill.mokevnin 20:31
и почему нужно это решение
кому?
Kirill Samsonov 20:32
себе в первую очередь
kirill.mokevnin 20:32
если нет понимания что происходит, это бесплезное занятие
Kirill Samsonov 20:32
А то это будет напоминать человека который прочитал GoF и везде херачит паттерны
я сталкивался с таким
где надо и не надо
kirill.mokevnin 20:32
ты щас описал почти любого кто прочитал гоф


5 replies
Last reply today at 20:36View thread
Kirill Samsonov 20:32
все обмазал
kirill.mokevnin 20:32
в том числе и меня кстати (много лет назад)
в общем если кому интересно, я обязательно сделаю такой вебинар, где покажу вещи с разных сторон, и глубже чем они даны в тех выжимках
kirill.mokevnin 20:34
кстати я помню Юля когда еще тут была забавную фразу сказала (edited) 


7 replies
Last reply today at 20:35View thread
kirill.mokevnin 20:34
помнишь про js и php?
по поводу ооп
я хотел записать, это прямо классика заблуждений
Сергей Мелодин:spongebob: 20:34
Что JS и PHP токсичные?
kirill.mokevnin 20:35
там что то было на тему что в php без паттернов нечего делать и так далее
и надо знать наизусть гоф
как-то так
Kirill Samsonov 20:35
Хочешь глубже - прочитать надо книгу полностью, во первых будет контекст, во-вторых даже те советы которые ты посчитал заблуждениями рассмотришь более глубоко и их предпосылки там описываются) а принимать их или нет уже другое дело
Просто ты их сходу называешь вредными
но это опять же твое субъективное мнение как и мнение автора книги
где действительно много спорных советов
и если следовать им всем получиться полная херня)
Это в смысле не тебе конкретно призыв к действию) а условному читателю
kirill.mokevnin 20:37
По поводу дяди боба как я уже говорил, можно почитать его переписки с другими
посмотреть за его блогом
во первых он очень сильно поменял свое мнение во многих вещах и теперь пишет что кложа лучший язык на свете
во вторых очень умных людей много ему говорили и говорят что он много где неправ
Kirill Samsonov 20:37
Нафига вообще учить паттерны, если все они строятся на основе одних и тех же принципах построения правильных абстракций, просто выделили наиболее частые частные случаи)
kirill.mokevnin
и надо знать наизусть гоф
Posted in #general | Today at 20:35 | View message
Иметь общее представление надо) учить - очень странно реально
kirill.mokevnin 20:38
https://habr.com/ru/post/189094/ вот вдруг кто не видел
ХабрХабр
О книге Боба Мартина «Чистый код»
(Картинка без намека, просто уж очень хотелось котика в статью добавить! Ведь это основной залог популярности в интернетах, правда? :)) У меня очень неоднозна...(28 kB)
https://habr.com/share/post/189094/a4105c810ec47f5e52b12214b395a26a/?v=1
noclue:java: 20:38
я могу тебе так сказать, она настолько наслуху, что очень у многих в списке что почитать она на первом месте
у нас тут как начнёшь смотреть вакансии, так где то в каждой второй будет упомянут клин код :joy:
Kirill Samsonov 20:38
Ты про другую книгу вообще говоришь
kirill.mokevnin 20:39
про эту
Kirill Samsonov 20:39
Я про Code Clean
Роберт Мартин
Чистый код, там мне кажется одни заблуждения как раз и есть :smile:
kirill.mokevnin 20:39
его зовут дадюшка боб
это и есть роберт мартин
https://blog.cleancoder.com/
The Clean Code Blog
by Robert C. Martin (Uncle Bob)
Kirill Samsonov 20:39
Я про ту, которая Совершенный код
а не чистый код
kirill.mokevnin 20:40
а мы тут про clean code
он же чистый код
noclue:java: 20:40
гудлиф
kirill.mokevnin 20:40
а совершенный код это вообще из другой оперы
noclue:java: 20:40
же
kirill.mokevnin 20:40
и написал ее макконнелл (edited) 
:heavy_plus_sign:
1

Kirill Samsonov 20:40
блин я дебил
:joy:
3

я перепутал с Code Complete
kirill.mokevnin 20:41
кирилл и его воображаемые кириллы
:kolobok:
4

Kirill Samsonov 20:41
Два Кирилл Кириллыча
Короче я говорил про Code Complete
noclue:java: 20:41
а как кстати “Ремесло программиста”
кто нибудь осилил?


4 replies
Last reply today at 20:47View thread
Kirill Samsonov 20:41
Code Clean там вообще очень много странных советов неоднозначных
и все сверху еще и джавой намазали (edited) 
kirill.mokevnin 20:42
именно поэтому у нас в рекомендованных есть совершенный код но нет чистого кода
и там на хабре в статье тоже показано
он говорит одно а в коде делает абсолютно другое
показывает не эквивалентные примеры
передергивает
Kirill Samsonov 20:42
TLDR совершенный код - топчик, чистый код - говно
kirill.mokevnin 20:42
так вот все те советы они по чистому коду
Kirill Samsonov 20:42
* для людей без критического мышления
kirill.mokevnin 20:43
представь как это влияет
Kirill Samsonov 20:43
подытожил
Ну там есть парочка ничего таких)
kirill.mokevnin 20:43
в инете тьма вот таких статей https://dev.to/bosepchuk/why-i-cant-recommend-clean-architecture-by-robert-c-martin-ofd
The DEV CommunityThe DEV Community
Why I can't recommend Clean Architecture by Robert C Martin
Software architecture is an important topic. Let me explain why you might want to skip reading Clean Architecture and what you should read instead.(41 kB)
https://res.cloudinary.com/practicaldev/image/fetch/s--EvPYKfzv--/c_imagga_scale,f_auto,fl_progressive,h_500,q_auto,w_1000/https://thepracticaldev.s3.amazonaws.com/i/ni67jvkaxclrf5e0lob9.jpg
Kirill Samsonov 20:43
Кстати тут советы по руби были
kirill.mokevnin 20:44
это касается большинства его книг
Kirill Samsonov 20:44
Там на класс 100 строк ограничение
https://habr.com/ru/post/181434/
ХабрХабр
Правила для разработчиков от Sandi Metz
В январе этого года, Sandi Metz представила свои правила для разработчиков в эфире подкаста Ruby Rogues. Примерно в это же время, я и моя команда начали новый пр...(29 kB)
https://habr.com/share/post/181434/f44d3c0d6676c9845d6b4a0c607f3267/?v=1
kirill.mokevnin 20:44
можно как в си шарпе, класс разбить на 100 файлов
:kekeke:
Kirill Samsonov 20:44
Ладно это еще ничего
на метод 5 строк
чтобы нельзя было делать if else elseif
:facepalm:
1

Я немножко был удивлен честно говоря
irastypain:rocket: 20:46
Делаешь просто все эти if elsif else гардами.
:roll_safe:
1
:batya:
1

Kirill Samsonov 20:47
Все советы из серии делай только так и никак иначе, вот тебе ограничения и без какого либо контекста они все какие-то странные
irastypain:rocket: 20:48
С одной стороны в этом есть рациональное зерно. Некая стандартизация кодирования.
Igor Morozov:qlean: 20:48
ты думаешь, почему меня считали поехавшим, когда я втирал про расово верное использование монадок в руби? вот попробуй дать десятку программистов один контекст перед тем, как вы внедрите что-то
kirill.mokevnin 20:49
правильно, не надо туда слушать, ты сюда слушай, меня
:kolobok:
5

Kirill Samsonov 20:50
Ты же не написал книгу, которая известная во всем мире миллионными тиражом, в которой хуевые советы
Так что извини
Igor Morozov:qlean: 20:50
я думал, это Остер сделал :thinking:
:heavy_plus_sign:
1




5 replies
Last reply today at 20:53View thread
kirill.mokevnin 20:50
https://github.com/gitlabhq/gitlabhq/blob/master/app/controllers/projects_controller.rb 100 строк? не не слышал
app/controllers/projects_controller.rb
```
# frozen_string_literal: true
class ProjectsController < Projects::ApplicationController
 include API::Helpers::RelatedResourcesHelpers
 include IssuableCollections
 include ExtractsPath
 Show more
<https://github.com/gitlabhq/gitlabhq|gitlabhq/gitlabhq>gitlabhq/gitlabhq | Added by GitHub
:cry:
1

kirill.mokevnin 20:51
https://github.com/gitlabhq/gitlabhq/blob/master/app/models/user.rb 1774
app/models/user.rb
```
# frozen_string_literal: true
require 'carrierwave/orm/activerecord'
class User < ApplicationRecord
 extend Gitlab::ConfigHelper
 include Gitlab::ConfigHelper
 include Gitlab::SQL::Pattern
 include AfterCommitQueue
 Show more
<https://github.com/gitlabhq/gitlabhq|gitlabhq/gitlabhq>gitlabhq/gitlabhq | Added by GitHub

1 reply
Today at 20:52View thread
kirill.mokevnin 20:51
https://github.com/gitlabhq/gitlabhq/blob/master/app/models/user.rb#L1430
app/models/user.rb:1430
    return if ::Gitlab::Database.read_only?
<https://github.com/gitlabhq/gitlabhq|gitlabhq/gitlabhq>gitlabhq/gitlabhq | Added by GitHub
в юзере > ::gitlab::Database.read_only? !!!!
irastypain:rocket: 20:52
По-моему, модель User везде просто километровая простыня.
:yes:
2

kirill.mokevnin 20:52
в юзере проверка доступности базы для чтения через глобальную мать ее переменную!
Не везде
на хекслете юзер 400 строк из которых связи это 150, автоматы строк на 70 и остальное это геттеры бизнес логики
Igor Morozov:qlean: 20:53
местами простыня просто в консерны вынесена? :thinking:


6 replies
Last reply today at 22:05View thread
kirill.mokevnin 20:53
can_use_paid_features? в таком духе
консернов нет
а хотя вру, пара есть, но там четкое отделение логики выборок например
мы выносим это в слой репозиториев
ну и для простоты инклюдим во внутрь просто чтобы не писать против ветра
irastypain:rocket: 20:54
Ну а как же всякие там скоупы?
kirill.mokevnin 20:54
репозиторий
kirill.mokevnin 20:54
hexlet-cv видел?


2 replies
Last reply today at 20:57View thread
kirill.mokevnin 20:54
https://github.com/Hexlet/hexlet-cv/blob/master/app/repositories/user_repository.rb
app/repositories/user_repository.rb
# frozen_string_literal: true

module UserRepository
  extend ActiveSupport::Concern

 Show more
<https://github.com/Hexlet/hexlet-cv|Hexlet/hexlet-cv>Hexlet/hexlet-cv | Added by GitHub
irastypain:rocket: 20:55
Да, видел. Но это ж крошечный проект.
kirill.mokevnin 20:56
но а какая разница? принцип то не меняется
будет много скуопов, будет больше кода в репозитории
но сложность от этого не увеличится, потому что есть разделение по зонам ответственности
irastypain:rocket: 20:57
Но это да, модель - это не про таблицу в БД.
kirill.mokevnin 20:58
в теории да, на практике конечно не учитывать нельзя
но выборки явно надо уносить
это помогает понимать кто за что отвечает и не забивать на архтиктуру
irastypain:rocket: 20:58
Ещё, конечно, можно всякие QueryObject’ы делать.
kirill.mokevnin 20:58
потому что если видишь много грязи в одном месте, то перестаешь понимать что хорошо а что плохо
поэтому мы юзера держим таким, что там только логика
автоматы те же
подавляющее большинство методов в юзере такие https://www.dropbox.com/s/wyruewdjat57n5d/Screenshot%202019-10-27%2014.59.15.png?dl=0
Screenshot 2019-10-27 14.59.15.png 
Screenshot 2019-10-27 14.59.15.png


это чистая логика
то что и должно быть тут (хотя иногда есть пересечения с авторизацией, которая тут уже не должна быть) (edited) 
irastypain:rocket: 21:00
По сути одни предикаты.
kirill.mokevnin 21:00
плюс возможно какие-то рассчеты
но они как правило представляют из себя чистые функции
или не совсем чистые, но они отдельно
потому что это процессы