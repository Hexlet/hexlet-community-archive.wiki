
kirill.mokevnin [5:54 PM] 
https://gist.github.com/mokevnin/1148dc09d4bcfa20fbc5177f09e8ca1f

[5:54] 
Как проходит

Общий митинг на котором разбираются задания.
Кодинг, обсуждения (в #hexlet-workshops slack-ru.hexlet.io), ревью.
Разбор.

i_rastypain [6:02 PM] 
для тех, кто любит автокомплит, кто только установил docker: https://github.com/docker/docker/blob/master/contrib/completion/bash/docker
1  

[6:02] 
это для bash

eye [6:24 PM] 
ммм.. разве из коробки не работает автокомплит?

i_rastypain [6:27 PM] 
неа

[6:27] 
так же, как и у гита

vvalgis [6:28 PM] 
left #hexlet-workshops

capatillo [6:31 PM] 
для zsh есть oh-my-zsh где автокомплит есть для гита, докера и много другого https://github.com/robbyrussell/oh-my-zsh

egor_miasnikov [6:33 PM] 
А как воркшоп будет проходить?

sashashakun [6:35 PM] 
В субботу в 10 утра по мск, в течении 4 часов, Находите пару, выбираете ответственного, он получает доступ к гуглодоку, записывает вас и отмечает там прогресс. Детали по ссылке в шапке канала

eye [6:43 PM] 
просьба продублировать ссылку на таблицу в ридми к воркшопу

bedman [6:46 PM] 
drive.google.com недавние документы

jougene [6:53 PM] 
@kirill.mokevnin: https://gist.github.com/jougene/d3dc1f1db656bc239d8c93314c2c2d88 пойдет такая?

brownmoose3q [7:06 PM] 
joined #hexlet-workshops. Also, @rende11 joined.

kirill.mokevnin [7:29 PM] 
ого вы где такую нарыли?

[7:30] 
зачет

eye [7:30 PM] 
я его быстренько так спалю - он сам придумал )

sashashakun [7:31 PM] 
По-моему очень простая, не?

eye [7:31 PM] 
так для основ круто?

sashashakun [7:31 PM] 
А, ну вам видней

jougene [7:31 PM] 
сам придумал

[7:32] 
это я в онлайн редакторе векторном сидел рисовал

[7:32] 
и уже маркерную доску по 5 разу исписываю

[7:32] 
для курса нового основы программирования

[7:32] 
на js хотели

eye [7:33 PM] 
растет учитель, по-моему )

jougene [7:33 PM] 
как раз с языком познакомиться

kirill.mokevnin [7:34 PM] 
не забудь заранее настроить редактор/eslint

jougene [7:34 PM] 
я еслинт поставил

kirill.mokevnin [7:34 PM] 
поставить мало, надо еще подключить правильно

jougene [7:34 PM] 
хотел спросить где стандарты посмотреть

kirill.mokevnin [7:34 PM] 
https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb

greencode [8:07 PM] 
на винде докер лучше через вагрант поднимать?

sashashakun [8:10 PM] 
А можно еще как то?

[8:10] 
Ну в смысле, виртуалка все равно нужна

v.kolesnikov [8:10 PM] 
для 10 тки говорят не нужна)

greencode [8:12 PM] 
>для 10 тки говорят не нужна)
это обновление вроде еще не вышло, пока только презентовали

krigar1184 [8:27 PM] 
Народ, есть ещё кто свободный?

jougene [8:49 PM] 
а правильно ли будет настраивать ес линтер на хост машине?

[8:49] 
или не стоит ее засорять

someone [8:55 PM] 
настраивай там, где редактор

[8:55] 
.eslintrc все равно лежит рядом с исходниками

landstage [8:59 PM] 
joined #hexlet-workshops

landstage [9:09 PM] 
Обязательно знать TDD, или иметь общее представлание о методологии

[9:10] 
Есть ещё свободные?

twilingway [9:16 PM] 
нафлудили и когда все перечитывать? Было что важное интеерсное за день?

ryspek [9:31 PM] 
никто с такой ошибкой после команды docker run -it hexlet/hexlet-base /bin/bash не сталкивался? "Cannot connect to the Docker daemon. Is the docker daemon running on this host?"

aleks [9:33 PM] 
@ryspek: похоже у вас докер не бежит

ryspek [9:34 PM] 
docker pull отработал нормально. docker service start/restart тоже

[9:35] 
запустил через sudo, всё заработало)

i_rastypain [9:36 PM] 
добавьте вашего текущего пользователя в группу docker и можно без судо

[9:38] 
@ryspek: ОС какая?

ryspek [9:38 PM] 
xubuntu 14.04 lts

i_rastypain [9:39 PM] 
$ sudo usermod -aG docker <имя пользователя>

ryspek [9:39 PM] 
я видел недавно на форумах про добавление текущего пользователя в группу docker. И даже добавил вроде

i_rastypain [9:40 PM] 
ещё завершите сеанс и вновь залогинитесь

ryspek [9:49 PM] 
спасибо, @i_rastypain , заработало без sudo

i_rastypain [9:49 PM] 
отлично

krigar1184 [9:50 PM] 
@landstage свободные есть

godod [10:28 PM] 
А специально Supervisor (установлен докер и сделан pull с hexlet'a) запускается от рут прав? Скажите пожалуйста, почему именно так, а не без рута?

moofkit [10:37 PM] 
Мой напарник новичок не сможет принять участие. Так что я тоже ищу товарища

sashashakun [10:37 PM] 
Отпиши в доке, чтоли)

moofkit [10:38 PM] 
Как только найду, то просто поменяю) (edited)

jougene [11:11 PM] 
а babel-eslint надо ставить?

sashashakun [11:21 PM] 
https://twitter.com/geteslint/status/714642903482564608

kirill.mokevnin [11:23 PM] 
как с докером дела?

[11:23] 
все научились пользоваться?)

jougene [11:24 PM] 
а почему в хекслете в Makefile babel-node

[11:24] 
@sashashakun: спасибо )

twilingway [11:25 PM] 
есть курс Базы данных: SQL (DDL/DML) и есть Базы данных: SQL (DQL) читать оба для задания SQL?

[11:26] 
до докера еще руки не дошли

jougene [11:27 PM] 
если научиться пользоваться значит сделать pull hexlet/hexlet-base

[11:27] 
то да

[11:27] 
а как все работает пока что еще не до конца понятно

kirill.mokevnin [11:28 PM] 
@jougene: потому что мы используем там фишки es6

[11:28] 
импорты например

[11:28] 
@twilingway: надо с докера начать это важнее

[11:29] 
все что касается самой задачи это можно и в процессе выяснить, вы главное предусловия выполните

jougene [11:29 PM] 
Кирилл, а что еще из предусловий надо выполнить?

[11:30] 
вроде все что сказано в описании - сделал

kirill.mokevnin [11:31 PM] 
больше ничего

[11:32] 
так вспомнил, есть еще кое что

[11:32] 
завтра будет слаконар про супервизоры

[11:32] 
вам надо всем мастхев его послушать и разобрать

[11:33] 
https://github.com/Hexlet/example_exercise можно попробовать разобраться

sashashakun [11:34 PM] 
Сохраните плиз, меня не будет:disappointed:

strelov1 [11:50 PM] 
joined #hexlet-workshops


----- Yesterday April 1st, 2016 -----
nazyrovrh [12:08 AM] 
docer завел, floobits через atom настроил, ищу fst(_,я)

sashashakun [12:18 AM] 
У кого нет пары, отписывайтесь например в комментах к гисту

[12:19] 
Так быстрее найти, помоему)

[12:19] 
а то чатик быстро улетает

gnev [12:28 AM] 
joined #hexlet-workshops

elina.lil [12:29 AM] 
все настроено

freepad [12:39 AM] 
@kirill.mokevnin: во скок будет слаконар?

kirill.mokevnin [12:39 AM] 
в районе пяти

[12:39] 
рахим завтра объявит с утра

brokoli [1:34 AM] 
joined #hexlet-workshops

twilingway [1:45 AM] 
http://i.shotnes.com/a/31/oofmkgwt.2ig_56fd7e2531e90.png (115KB)
fatwebdev [1:52 AM] 
ex

connacte [2:39 AM] 
Где вы раньше были с example exercise (

[2:40] 
В гист бы ссылку добавить, как репа должна в конечном итоге выглядеть, было бы круто )

jougene [2:48 AM] 
как правильно настроить eslint

connacte [2:49 AM] 
А что именно не выходит ? (edited)

jougene [2:52 AM] 
ну я поставил еслинт в атом

[2:52] 
выполнил https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb

[2:52] 
отсюда верхнюю команду

[2:52] 
но я дальше ничего не понимаю

[2:52] 
у меня он поставился локально в хоум дир

[2:52] 
что должно лежать в папке с проектом, если я не могу сделать eslint --init

[2:53] 
и почему меня отправили по этой ссылке, если в оф документации говорят в гетстартеде - npm install -g eslint

[2:53] 
то есть ставить глобально

connacte [2:53 AM] 
я атомом не пользовался ни разу еще, но там написано

[2:53] 
поставьте пакет через npm

jougene [2:53 AM] 
ну не в атоме дело

connacte [2:53 AM] 
создайте `.eslintrc`

jougene [2:54 AM] 
где создать

connacte [2:54 AM] 
в папке с проектом, скорей всего

jougene [2:54 AM] 
с каким раширением

[2:54] 
что в нем должно быть

connacte [2:54 AM] 
вот прям такое имя

[2:54] 
1 в 1

[2:54] 
`"extends": "airbnb/base"`

[2:54] 
добавить в этот файл

[2:55] 
Ты использовал `eslint-config-airbnb` ?

jougene [2:55 AM] 
я на js не писал ничего ни разу

connacte [2:55 AM] 
`npm install --save-dev eslint-config-airbnb eslint-plugin-react eslint`

[2:55] 
ну то есть вот это ?

[2:55] 
самый первый блок

jougene [2:56 AM] 
это я выполнил

connacte [2:56 AM] 
ага, отлично

jougene [2:56 AM] 
теперь в хом дир

[2:56] 
есть папка node_modules

[2:56] 
там eslint

connacte [2:56 AM] 
создай папку с проектом, закинь туда это дело

sashashakun [2:56 AM] 
сделай в корне файл с именем .eslintrc и содержанием
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459457688001799

jougene [2:56 AM] 
опишите пожалуйста - чтоли цикл создание простенькой программы

[2:56] 
соответствующей стандартам

sashashakun [2:57 AM] 
Смотри

[2:57] 
Папка проекта есть?

jougene [2:57 AM] 
да, я там создал структуру файлов

[2:57] 
usr/src/app

[2:57] 
ну как на хекслете для примера

connacte [2:57 AM] 
создай в проекте файл  `.eslintrc` и добавь туда `"extends": "airbnb"`

jougene [2:57 AM] 
написал уже задачу

[2:57] 
тест для нее

[2:57] 
хорошо

connacte [2:57 AM] 
ну значит твоя папка с проектом это `app`

[2:57] 
туда и надо добавить все это добро

[2:58] 
в корень папки

sashashakun [2:58 AM] 
>написал уже задачу
>тест для нее
а что ты тогда будешь делать на воркшопе?:thinking_face: (edited)

jougene [2:58 AM] 
ну придумаю еще одну

[2:58] 
и буду понимать как все работает

[2:59] 
или рано еще понимать, и подождать субботы

sashashakun [2:59 AM] 
читер:simple_smile:

connacte [2:59 AM] 
чем больше, тем лучше )

jougene [2:59 AM] 
я просто парно не программировал

[2:59] 
тдд не умею

[2:59] 
но все жутко привлекает

[2:59] 
и хочется попробовать и настроить

eye [2:59 AM] 
​*пс*​, чувак, никто не умеет ) (edited)
1  

connacte [3:00 AM] 
тонко

eye [3:00 AM] 
Жень, я завидую твоему энтузиазму ))

jougene [3:00 AM] 
ну вот в описании - написано уметь развертывать рабочее окружение

[3:01] 
разве не это я пытаюсь сделать?

connacte [3:01 AM] 
неа

jougene [3:01 AM] 
оно же пока что не рабочее

connacte [3:01 AM] 
ты пытаешься установить плагин

jougene [3:01 AM] 
ну а это не часть общего процесса?

connacte [3:01 AM] 
который содержит в себе правила es6

jougene [3:02 AM] 
этот плагин будет проверять мой код на соовтетствие стандартам

connacte [3:02 AM] 
верно

jougene [3:02 AM] 
и ругаться на меня когда я что-то делаю не так

[3:02] 
это я понимаю

connacte [3:02 AM] 
это не совсем require

[3:02] 
но в целом, с ним лучше

sashashakun [3:02 AM] 
>и хочется попробовать и настроить
Не перестарайся, в js-мире можно в этом утонуть)

Ну суть в том что best practice в js мире оформлять свой код как пакет для ноды. Создаешь папку, заходишь и делаешь npm init, тебе зададут несколько вопросов и создастся файл package.json с метаинформацией о проекте, npm install ставит зависимости локально в папку проекта, флаг —save сохраняет инфу о зависимости в поле dependencies в package.json, потом тот кто качнет себе твой пакет, сможет зайти в него и с помощью npm install установить указанные зависимости. Там еще куча деталей, подробнее смотри npmjs.org (edited)

connacte [3:03 AM] 
Шутка про однострочные пакеты ноды

[3:03] 
js и без ноды писать можно )

[3:03] 
любой сервер

sashashakun [3:03 AM] 
Но_грустно.jpg

connacte [3:03 AM] 
и js файл в html

[3:03] 
Грустно ? )

sashashakun [3:04 AM] 
Ну все, хватит, еретик! js в html писать собрался!:kolobok:

[3:04] 
шутка, если что)

connacte [3:04 AM] 
ну всмысле манифест уж )

jougene [3:04 AM] 
@sashashakun: стало яснее, благодарю

sashashakun [3:05 AM] 
@connacte:
>Грустно ? )
Я не буду копировать сюда эту картинку, первая в гугле по запросу «но грустно» :simple_smile:

connacte [3:05 AM] 
А в чем грусть то ?

[3:06] 
Грусть это back на js

[3:06] 
эт да

[3:06] 
А наоборот, вроде все ок же :smile:

sashashakun [3:06 AM] 
Ну, я пишу клиентское приложение, это не мешает мне иметь там package.json

connacte [3:07 AM] 
В целом языку, конечно, наплевать. Был бы интерпретатор )

jougene [3:09 AM] 
js всегда нужен сервер чтобы работать?

sashashakun [3:10 AM] 
@jougene ты можешь либо настроить свое окружение так чтобы линтер проверял тебя по команде, либо чтобы ошибки подсвечивались в редакторе наживую, правда я не делал второе в атоме. А с первым просто, тебе тут расписали

[3:10] 
>js всегда нужен сервер чтобы работать?
nope

jougene [3:10 AM] 
ну ошибки в атоме подсвечиваются

sashashakun [3:10 AM] 
а ну ок

jougene [3:10 AM] 
только он на все ругается

[3:10] 
говорит const зарезервировано

jougene [3:11 AM] 
uploaded an image: Снимок экрана от 2016-04-01 00:10:49.png 
Add Comment
sashashakun [3:11 AM] 
Нене, скорее const = ( height...

jougene [3:13 AM] 
ну в курсе так делали

sashashakun [3:13 AM] 
он пишет какое конкретно правило нарушено?

jougene [3:13 AM] 
думал правильно )

sashashakun [3:13 AM] 
А, ну может я  и ошибаюсь

connacte [3:13 AM] 
это правильно должно быть

sashashakun [3:14 AM] 
а скинь код

connacte [3:14 AM] 
https://github.com/airbnb/javascript#references

jougene [3:14 AM] 
ща

connacte [3:16 AM] 
он похоже на функцию ругается все же

[3:16] 
точка красная на уровне export, а не на уровне const

jougene [3:20 AM] 
уже почему то не ругается

versusbassz [3:22 AM] 
устал он от тебя :simple_smile:

jougene [3:23 AM] 
`const m2mm = (number) => number * 1000;`

[3:23] 
а когда было в фигурных скобках одно выражение

[3:23] 
ругался

versusbassz [3:24 AM] 
не нравится мне этот number

jougene [3:24 AM] 
@sashashakun: уже вроде все исправил, зачем код

[3:24] 
наверное м

[3:24] 
надо

[3:24] 
раз метры

sashashakun [3:24 AM] 
ну раз исправил, код не нужен:)

jougene [3:25 AM] 
он даже на отсутствие пробелов в инфиксной записи ругается

eye [3:27 AM] 
ух вы разговорились )

versusbassz [3:30 AM] 
народ, чем проверять соответствие кода стандартам (например, PSR-2)?

[3:30] 
оно? https://github.com/squizlabs/PHP_CodeSniffer (edited)

[3:31] 
присоединяюсь в ваш клуб, короче :trollface: (edited)

connacte [3:33 AM] 
любой плагин аля linter

[3:33] 
без шуток

versusbassz [3:33 AM] 
ненене, у нас всё по серьёзному только тулзы

[3:33] 
в phpstorm то я всё это могу

[3:34] 
побегал по гитхабу, вроде оно, буду копать (edited)

kirill.mokevnin [9:45 AM] 
да оно

moofkit [12:57 PM] 
ребята киньте линк на табличку пожалуйста

twilingway [12:57 PM] 
https://docs.google.com/spreadsheets/d/1vV6wnFWjLITit2_XIl-qRMInp95KrtuIWEn3P_PGfPM/edit#gid=0

moofkit [12:58 PM] 
Repository (courseslug_<name>_challenge) name это название стека?

k1s [1:45 PM] 
господа, я сливаюсь, найдите пжста пару @agaspher – он славный малый(наверное)

sora [1:52 PM] 
Давай, до свидания! :guardsman:
2  

mifreal [1:58 PM] 
Кто ещё без пары и готов настроить всё, что нужно?

twilingway [1:59 PM] 
https://habrahabr.ru/post/253877/

twilingway [2:05 PM] 
https://habrahabr.ru/post/206828/

greencode [3:07 PM] 
когда будет бриф по завтрашнему воркшопу?

[3:08] 
если он вообще будет:)

kirill.mokevnin [3:10 PM] 
с утра ж завтра

[3:11] 
http://github.com/hexlet/hexlet-exercise-kit вот вам еще небольшой наброс
1  

twilingway [3:24 PM] 
какие версии php postgres mysql под UBUNTU 14/04 для воркшопа? (edited)

kirill.mokevnin [3:40 PM] 
вы по какому курсу делать будете?

rende11 [3:41 PM] 
"Условия участия:
Обязательно использовать не тот язык на котором вы работаете в текущий момент."

Я не программист, прохожу стек PHP,  - все равно нужно выбрать какой то другой инструмент?

kirill.mokevnin [3:42 PM] 
сначала целиком прочитай, чтобы понимать суть задачи

[3:42] 
а дальше можно повыбирать

twilingway [3:48 PM] 
Мы выбрали SQL DQL (edited)

kirill.mokevnin [3:48 PM] 
в sql тесты пишутся на js

[3:48] 
запустите этот курс (первый или второй урок) и посмотрите практику

[3:48] 
как она устроена

alen [3:49 PM] 
joined #hexlet-workshops

jougene [4:02 PM] 
`(courseslug_<name>_challenge)` в этой строчке name - это название курса, к которому будем делать challenge?

bedman [4:03 PM] 
вообще судя по всему  да

[4:03] 
но тогда может `(courseslug_<courseslug>_challenge)` (edited)

[4:05] 
я воспринял ее как `(<courseslug>_<name>_challenge)` и думаю ошибся) (edited)

aleks [4:24 PM] 
комрадс, нужно ли вписываться в гуглдок?

[4:24] 
и как это сделать, если да?

kirill.mokevnin [4:25 PM] 
мне емейл нужен

[4:25] 
добавлю

[4:25] 
имя может быть таким например: php_basics_add_digits_challenge

[4:25] 
вы собственно можете посмотреть урлы текущих челенджей

bedman [4:26 PM] 
а значит я был прав))

aleks [4:51 PM] 
@kirill.mokevnin: вы убрали рута из контейнера? Мы тут придумываем задачку для ансибл.

kirill.mokevnin [4:51 PM] 
убрали

[4:52] 
я только что добавил в челенджи две задачи по ansible

[4:52] 
подсмотрите

aleks [4:54 PM] 
спасибо

kritik94 [4:57 PM] 
всем привет, ищу пару. О себе:
21 год, новичок
языки: ruby (предпочтительнее), php или возможно js.

kirill.mokevnin [4:58 PM] 
@channel Давайте соберем те пары которые еще не собраны прямо сейчас. Кто в поиске?

pgavrilov [4:59 PM] 
я только в поиске девушки, а на хакатон пару нашел

sashashakun [5:00 PM] 
@kirill.mokevnin нам мы задачку на джаву, у тебя есть такие? Или с exercism.io возьмем например.

jllfsh [5:00 PM] 
Я в поиске. PHP, SQL

kirill.mokevnin [5:00 PM] 
@kritik94: + @jllfsh ?

[5:00] 
@sashashakun: а вы для какого курса хотите делать ?

[5:00] 
для java?

jllfsh [5:00 PM] 
Да, пойдёт

kirill.mokevnin [5:01 PM] 
давайте тогда емейл кто нибудь из вас

brownmoose3q [5:01 PM] 
Нуб + нуб пара катит ? Я и @rende11

sashashakun [5:01 PM] 
@kirill.mokevnin да, Java_101 (edited)

kirill.mokevnin [5:01 PM] 
у нас разве есть такой курс?)

sashashakun [5:01 PM] 
Ну

kirill.mokevnin [5:01 PM] 
@brownmoose3q: ок! давайте один емейл тоже

jllfsh [5:01 PM] 
А @kritik94 согласен?

sashashakun [5:01 PM] 
"Введение в Java"

kritik94 [5:01 PM] 
@jllfsh: да

brownmoose3q [5:02 PM] 
brownmoose3q@gmail.com

jllfsh [5:02 PM] 
Ок, тогда мой jeantonique@i.ua

kirill.mokevnin [5:02 PM] 
с java все просто, надо просто посмотреть существующие челенджи к php и какой-нибудь из них скомуниздить

[5:02] 
из тех что к php-basics

sashashakun [5:03 PM] 
Ок

[5:03] 
Понял

nitive [5:04 PM] 
Могу в js/react на уровне эксперта, хотел бы подкачать ansible/linux/алгоритмы. nitive@icloud.com

kirill.mokevnin [5:04 PM] 
те кто делают sql задание, ваш образ будет наследоваться от hexlet/hexlet-javascript

[5:04] 
php соответственно hexlet/hexlet-php

[5:05] 
@nitive следи тогда за эфиром, кто-нибудь обязательно напишет

densom [5:05 PM] 
я пасс, на этот воркаут. у меня работа.
1  

kirill.mokevnin [5:05 PM] 
тем более часть людей отваливается в процессе

maximtop [5:05 PM] 
те кто делает java - "hexlet/hexlet-java"? (edited)
1  

kirill.mokevnin [5:05 PM] 
ага

openlibser [5:06 PM] 
@kirill.mokevnin: я скачал hexlet/hexlet-base и там рут есть, оно так и надо?

kirill.mokevnin [5:06 PM] 
кто-нибудь за эти дни уже понял что докер это “то что нужно” ?

v.kolesnikov [5:06 PM] 
наставники есть ещё? пойду в подмастерья https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459508323001974 (edited)

kirill.mokevnin [5:06 PM] 
@openlibser: там не может не быть рута

[5:06] 
@v.kolesnikov: + @nitive давайте вместе)

[5:06] 
сделаете три челенджа вместо одного!

i_rastypain [5:06 PM] 
docker - крутая штука)

nitive [5:06 PM] 
Хех, было бы круто. @v.kolesnikov, ты как?

v.kolesnikov [5:07 PM] 
@kirill.mokevnin:  @nitive  я за. а что норма - один?

kirill.mokevnin [5:07 PM] 
ага

[5:07] 
Давайте кто нибудь мыло

openlibser [5:07 PM] 
@kirill.mokevnin: но в реальности рут использовать будет нельзя? Ну всмысле накатить софт ансиблом нельзя будет?

v.kolesnikov [5:07 PM] 
re.vkolesnikov@gmail.com

nitive [5:07 PM] 
nitive@icloud.com

kirill.mokevnin [5:08 PM] 
вася был первый

[5:08] 
добавляю его

v.kolesnikov [5:08 PM] 
@nitive:  а в какой курс делать будем?

[5:09] 
@kirill.mokevnin: а куда добавляешь? сори я чатик не читал почти(

kirill.mokevnin [5:09 PM] 
https://docs.google.com/spreadsheets/d/1vV6wnFWjLITit2_XIl-qRMInp95KrtuIWEn3P_PGfPM/edit#gid=0

nitive [5:11 PM] 
@v.kolesnikov: Ты куда хочешь? Можно в какой-нибудь js-ный, если хочется js/react прокачать, а мне хотелось бы алгоритмов пописать, или ansible/linux прокачать, у тебя с этим гораздо лучше.

[5:11] 
Давай в лс

ivanlemeshev [5:11 PM] 
может в гист добавить эту ссылку?

[5:11] 
и то кому от какого образа наследоваться, чтобы не потерялось

nitive [5:11 PM] 
 Pinned a message. See all pinned items in this channel.
kirill.mokevnin
https://docs.google.com/spreadsheets/d/1vV6wnFWjLITit2_XIl-qRMInp95KrtuIWEn3P_PGfPM/edit#gid=0
Yesterday at 5:09 PM

v.kolesnikov [5:12 PM] 
а в дефициете то какие курсы? нужно узкое горлышко всегда закрывать)

sanykey [5:15 PM] 
SQL говорили.

nitive [5:16 PM] 
@fatwebdev: ты нашел себе пару?

kirill.mokevnin [5:16 PM] 
ru.hexlet.io/challenges вот существующие задачки (edited)

fatwebdev [5:16 PM] 
@nitive: да
1  

[5:17] 
@nitive: а ты на чем будешь делать?

cyril [5:17 PM] 
А зачем комнаты на Флобитс открыты?

nitive [5:18 PM] 
@fatwebdev:  js/ansible скорее всего

sanykey [5:18 PM] 
Чтобы можно было посмотреть, чем пары занимаются.

kirill.mokevnin [5:18 PM] 
:smile:

[5:18] 
“подглядывающие"

[5:19] 
кто-нибудь уже попробовал парно код пописать?

cyril [5:19 PM] 
Можно зайти и снести всё у конкурентов.

[5:19] 
:simple_smile:

jllfsh [5:20 PM] 
В таблицу нужно самому данные внести? А то у меня там только комментирование возможно

kirill.mokevnin [5:20 PM] 
вносит кто то один из пары

[5:20] 
я вроде твоему напарнику доступ дал

jllfsh [5:20 PM] 
Ок, тогда у него узнаю

ivanlemeshev [5:21 PM] 
мы вчера настроили окружение, все работает, но кода много не писали ))

openlibser [5:22 PM] 
@kirill.mokevnin: я правильно понимаю, что устанавливать софт ансиблом не получится?

kritik94 [5:22 PM] 
@kirill.mokevnin: я не получал доступа, я же не давал email

jllfsh [5:23 PM] 
Письмо получал я, но по факту могу только комментировать в файле. ЧЯДНТ?

kirill.mokevnin [5:27 PM] 
секунду

[5:27] 
@jllfsh: попробуй еще раз

[5:27] 
@openlibser: не получится к сожалению

[5:28] 
но если вы очень хотите это реализовать, то можете поднять локальное зеркало какого-нибудь apt (edited)

jllfsh [5:28 PM] 
@kirill.mokevnin: Спасибо! Теперь работает

kirill.mokevnin [5:29 PM] 
и из него ставить (но опять же не глобально, а в homedir, который добавить в PATH)

[5:29] 
так можно

[5:30] 
@openlibser: https://www.packtpub.com/books/content/create-local-ubuntu-repository-using-apt-mirror-and-apt-cacher

sashashakun [5:36 PM] 
Есть вопрос, вот я настроил парный кодинг, качнул образ, сделал репу. А как мне все это скрестить? Я правильно думаю что мне нужно кодить внутри контейнера, потом закоммитить это и запушить на гитхаб?

kirill.mokevnin [5:39 PM] 
внутри контейнера ничего кодить не надо

[5:39] 
тесты запускаются внутри контейнера

[5:39] 
https://github.com/hexlet/hexlet-exercise-kit

sashashakun [5:40 PM] 
То есть локальной работы с контейнером нет?

kirill.mokevnin [5:40 PM] 
есть

[5:40] 
запускаются тесты

sashashakun [5:40 PM] 
А

kirill.mokevnin [5:40 PM] 
все ответы внутри docker.mk

[5:40] 
в репозитории выше

sashashakun [5:40 PM] 
Понял

krigar1184 [6:17 PM] 
я ещё никого не нашёл, если чо

kirill.mokevnin [6:19 PM] 
@agaspher: вроде один остался

[6:19] 
потому что @k1s не сможет

[6:19] 
@agaspher: + @krigar1184 угу?

krigar1184 [6:23 PM] 
я за

anatol_s [6:33 PM] 
@kirill.mokevnin: Здесь случайно не опечатка `mkdir courses/course-<name>/<lesson-name>_exercise`? Может так `mkdir courses/course-<name>/<lesson-name>/exercise`? (edited)

anatol_s [7:00 PM] 
Как js тестировать? Пишу тест в `test.js`, а решение в `solution.js`.  Тест из `test.js` не видит решение в `solution.js`. В `Dokerfile` добавил строку `RUN { cat /root/solution.js; } >> /root/test.js;`, но он ничего не копирует. Думаю проблема в `Dokerfile`. Я в правильном направлении?

sashashakun [7:01 PM] 
А что вы делаете чтобы тест увидел солюшн?

anatol_s [7:01 PM] 
Я копирую его содержимое в `test.js`

zxhell [7:02 PM] 
joined #hexlet-workshops

sashashakun [7:03 PM] 
По-моеу это не правильно. Вам нужно сделать module.exports =  %ваша функция% в решении, и const solution =  require("solution") в тесте (edited)

someone [7:04 PM] 
@anatol_s: я что-то неправильно понимаю? у вас в test.js должен быть тест, а в solution.js - решение (где тут кэп)

anatol_s [7:05 PM] 
added a Plain Text snippet 
ReferenceError: assert is not defined
      at Context.<anonymous> (test.js:3:5)
Add Comment
anatol_s [7:06 PM] 
@someone: все так и есть, но тест не видит решение, потому как в разных файлах они

someone [7:06 PM] 
логично

sashashakun [7:06 PM] 
А для ассерта вам нужна например mocha

[7:06] 
https://mochajs.org/

[7:07] 
ну или что-то что хекслет юзает, я не знаю

someone [7:07 PM] 
@sashashakun: https://nodejs.org/api/assert.html

sashashakun [7:07 PM] 
а

[7:07] 
точно

[7:07] 
да

anatol_s [7:09 PM] 
added a JavaScript/JSON snippet 
// Вот тест
describe("sayHello", function() {
  it("Говорит \"Hello <name>!\"", function() {
    assert.equal(sayHello("Hexlet"), "Hello Hexlet!");
  });
Add Comment Click to expand inline 10 lines
sashashakun [7:10 PM] 
const assert = require("assert") (edited)

[7:10] 
в начале

anatol_s [7:10 PM] 
Я так понял добавить импорты и все заработает?

sashashakun [7:11 PM] 
Ну так попробуйте:simple_smile:

kirill.mokevnin [7:18 PM] 
ребят, только es6

[7:18] 
не надо require(‘assert’)

[7:18] 
откройте плс практику в основах программирования и посмотрите как она сделана

anatol_s [7:18 PM] 
Все заработало :simple_smile: Нужно было функцию после `assert.equal` писать

kirill.mokevnin [7:18 PM] 
практика к уроку “функции"

[7:18] 
вам надо тупо оттуда копипастить

anatol_s [7:19 PM] 
Я открыл, вы ведь сколько раз твердили посмотреть. Вчера смотрел, сегодня забыл

kirill.mokevnin [7:19 PM] 
да одно и тоже пять раз говорю

[7:19] 
а вопросы  те же

[7:20] 
жизнь такой

[7:20] 
к основам программирования тесты на js добавляются через стандартную либу assert

[7:21] 
в sql используя моку

[7:21] 
но опять же, нужно просто посмотреть практику к тому курсу который вы берете и все встанет на свои места

jougene [7:25 PM] 
у нас вроде все работает

[7:25] 
тесты по make test пашут

sora [7:25 PM] 
Да, мы умные :simple_smile:

[7:25] 
Больше ноду чинили.

sashashakun [7:25 PM] 
А то, сели и написали все заранее)

jougene [7:25 PM] 
она была 0.10 версии

[7:25] 
:smiley:

kirill.mokevnin [7:26 PM] 
в hexlet/hexlet-javascript версия ноды 5.9.1 (edited)

[7:27] 
вы локально еще ноду ставили?

jougene [7:27 PM] 
нет, в вагранте

sora [7:27 PM] 
Я в маке поставил

jougene [7:27 PM] 
5.10 у меня

kirill.mokevnin [7:28 PM] 
как прошел воркшоп? :smile:
2  

connacte [7:28 PM] 
:smile:

kirill.mokevnin [7:28 PM] 
тдд, парно программировали?

sora [7:28 PM] 
Не, Женя.

jougene [7:29 PM] 
мы можем завтра придумать еще задачу

kirill.mokevnin [7:30 PM] 
покажи репозиторий

freepad [7:30 PM] 
а в каком канале будет слакатон?

kirill.mokevnin [7:30 PM] 
щас побрюзжим немного

jougene [7:30 PM] 
так нет же его
1  

kirill.mokevnin [7:30 PM] 
а как вы сделали?

i_rastypain [7:31 PM] 
походу, локально

sora [7:31 PM] 
Да не было как такового программирования, через слак общались и гуглили...

sashashakun [7:32 PM] 
Ну, вполне себе программирование:+1:

kirill.mokevnin [7:32 PM] 
совместное гугление это кстати как парное программирование, тоже очень мощная техника

sora [7:32 PM] 
Женя все написал, я ему починял ноду и бабель...

jougene [7:32 PM] 
так что нужно сделать? репозиторий запилить?

kirill.mokevnin [7:35 PM] 
я один не понял что в итоге вы сделали?)

jougene [7:35 PM] 
папку создали

[7:35] 
:smiley:

kirill.mokevnin [7:35 PM] 
“я ему причинял ноду и бабель"

jougene [7:36 PM] 
в папке струтура директорий

[7:36] 
usr/src/app

hunk13 [7:36 PM] 
joined #hexlet-workshops

jougene [7:36 PM] 
там test.js

[7:36] 
soluton.js

kirill.mokevnin [7:36 PM] 
она у вас не такая должна быть

jougene [7:36 PM] 
Makefile

kirill.mokevnin [7:36 PM] 
"/usr/src/app" это уже внутри контейнера

[7:36] 
прочитайте что такое volume у докера

jougene [7:36 PM] 
а как оно туда должно загружаться?

[7:37] 
о, хорошо

kirill.mokevnin [7:37 PM] 
я сегодня уже скидывал

[7:37] 
ответы на все вопросы тут https://github.com/Hexlet/hexlet-exercise-kit/blob/master/docker.mk

[7:37] 
упражнение собирается и прогоняется через тесты тремя командами

[7:37] 
make build, make start, make test

[7:39] 
https://github.com/Hexlet/example_challenge вот пример челенджа для sql

connacte [7:40 PM] 
Как я понял порядок действий такой: 1. Делаешь репозиторий с задачей. 2. На воркшопе решаешь задачу 3. Создаешь Dokerfile в новой репе, с ссылкой на репу с задачей. 4. Создаешь в новой репе Makefile как в example_challenge (edited)

kirill.mokevnin [7:40 PM] 
ох, там в экзампле устаревшие штуки есть, щас поправлю его

[7:40] 
не совсем

[7:41] 
порядок такой 1) делаешь репу и внутри правильную структуру соответствующую example 2) добиваешься того что отрабатывают make build, make start, make test 3) пишешь тесты, пишешь код, запускаешь make test (повторяется много раз, пары меняются) 4) заливается код на гитхаб

i_rastypain [7:42 PM] 
 Pinned a message. See all pinned items in this channel.
kirill.mokevnin
порядок такой 1) делаешь репу и внутри правильную структуру соответствующую example 2) добиваешься того что отрабатывают make build, make start, make test 3) пишешь тесты, пишешь код, запускаешь make test (повторяется много раз, пары меняются) 4) заливается код на гитхаб
Yesterday at 7:41 PM

kirill.mokevnin [7:42 PM] 
какие команды вам надо знать в докере: docker run, docker exec, так же что такое volume

connacte [7:42 PM] 
ох, а я с нуля писал test env

kirill.mokevnin [7:42 PM] 
и это хорошо)

[7:43] 
я уверен что многие уже прокачались достаточно чтобы не боятся новых технологий

connacte [7:44 PM] 
Если кому надо test env для js: `https://github.com/sergeyryabov/simple_js_tests_app` c нодой, `https://github.com/sergeyryabov/simple_rack_app` без ноды

kirill.mokevnin [7:46 PM] 
в случае хекслет образа ставить ничего не надо

[7:46] 
внутри уже все есть для тестов

capatillo [7:46 PM] 
volume это ? https://docs.docker.com/engine/userguide/containers/dockervolumes/#creating-and-mounting-a-data-volume-container

kirill.mokevnin [7:47 PM] 
эта статья с самого верха

[7:47] 
а вот data container как раз не пригодится

sheregeda [7:53 PM] 
@kirill.mokevnin: есть вопрос. как использовать git в связке с floobits? мы создали workspaces. файлы редактируем совместно. у каждого на локальной машине они синкаются. создал репозиторий на github. кто то один должен делать push в него? на github заливаем уже после того как все написано и оттестировано? не понимаю как использовать git в такой командной разработке. по сути синхронизацию файлов выполняет floobits. git нужен чтобы просто поделиться с остальными?

kirill.mokevnin [7:54 PM] 
вот тут я вам не подскажу, для меня floobits это такой же эксперимент как и для вас

[7:54] 
нужно придумать флоу

sashashakun [7:54 PM] 
https://floobits.com/help/github

anatol_s [8:01 PM] 
Ищу пару на JS, у меня все готово, напарник не сможет участвовать:simple_smile:

connacte [8:08 PM] 
left #hexlet-workshops

sashashakun [8:44 PM] 
@kirill.mokevnin: подскажи пожалуйста. Смотрю на практику на джаве, и не могу понять как происходит тестирование. По команде
```make test```
буде выполнено это:
```mkdir -p out
find . | grep java > sources.txt
javac @sources.txt -sourcepath src -d out -cp out
```
Но где здесь выполнение тестов, я не могу понять( (edited)

kirill.mokevnin [8:49 PM] 
Слава почему то их не делает

[8:49] 
вопрос к нему

sashashakun [8:50 PM] 
Ок, будем разбираться

kirill.mokevnin [8:53 PM] 
junit вроде есть в нашем образе

mifreal [9:03 PM] 
@anatol_s: ещё нужен напарник?

anatol_s [9:03 PM] 
@mifreal: нет, уже нашел.

sheregeda [9:13 PM] 
added a Plain Text snippet 
RUN { echo 'CREATE OR REPLACE FUNCTION solution() RETURNS table(name varchar(10)) AS $$'; \
      cat /root/solution.sql; \
      echo '$$ LANGUAGE SQL;'; } > /root/function.sql;
Add Comment
sheregeda [9:14 PM] 
разбираю https://github.com/Hexlet/example_challenge/ (edited)

[9:14] 
зачем создавать функцию?

kirill.mokevnin [9:15 PM] 
это хитрый ход, чтобы в тестах не писать проверок сложных

sheregeda [9:17 PM] 
added a JavaScript/JSON snippet 
const expectedQuery = db.query('select solution() AS name;');
Add Comment
sheregeda [9:17 PM] 
а, понял

arsenteva [9:18 PM] 
joined #hexlet-workshops. Also, @slavkluev joined.

sora [10:09 PM] 
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459517736002156

[10:09] 
Не причинял, а починял :simple_smile:
1  

[10:09] 
Причинял ноду :grin:

sheregeda [11:07 PM] 
для курса по SQL можно делать задачку которая содержит в ответе - case when then ? в курсе вроде не было этого, но это и не сложно..

kirill.mokevnin [11:11 PM] 
лучше не стоит потом будет еще курс где уже пойдут всякие фишки

[11:11] 
тем более задача в первую очередь отработать запросы

[11:11] 
join group distinct having

[11:11] 
i.kotlyar [6:41 PM] 
кстати, насчёт sql, у нас в универе были дополнительные упражнения к лабам по СУБД, они мне сильно помогли напрактиковаться в построении сложных запросов на выборку:
Вот сами упражнения: https://ciu.nstu.ru/kaf/persons/1914/study/baz_dannh/zadaniya_k_lr_po_bazam_dannh/uprazhneniya_dlya_samostoyatelnoiy_rabot
Вот структура БД, на которой их нужно выполнять: https://ciu.nstu.ru/kaf/persons/1914/study/baz_dannh/zadaniya_k_lr_po_bazam_dannh/_rekomendacii

[11:12] 
вот еще откуда можно потырить

brokoli [11:21 PM] 
привет. мне нужен напарник ..

mrtheyann [11:24 PM] 
@mifreal искал вроде

brokoli [11:28 PM] 
@mrtheyann cпс, отписал ему... жду

antonshwab [11:34 PM] 
Вопрос такой. Мы вот решил для ruby делать.  Скачан образ hexlet/hexlet-base, ruby образ тоже. Дальше нужно создать репу с правильной структурой из https://github.com/Hexlet/example_challenge/blob/master/Dockerfile. А что дальше?

kirill.mokevnin [11:41 PM] 
выше было hexlet-exercise-kit

[11:41] 
надо поместить в него и заставить работать make build, make start, make test

sora [11:47 PM] 
Подскажите, плиз по такому вопросу. Мы хотим делать задания на js вдвоем, у Жени версия ноды 5.10, у меня 5.8. При парном программировании папки синхронизируются. В директории проекта есть node_modules, они же могут быть не совместимы с разными версиями ноды?? Нам создать package.conf одинаковый и npm install?

antonshwab [11:47 PM] 
поместить наше приложение /usr/src/app в каталог, который создадим в hexlet-exercise-kit? @kirill.mokevnin

kirill.mokevnin [11:49 PM] 
где вы прочитали про /usr/src/app?

[11:49] 
нет такого в доках которые я дал читать

antonshwab [11:50 PM] 
это структура одной практики.

kirill.mokevnin [11:50 PM] 
в readme hexlet-exercise-kit написано в какой каталог класть

[11:50] 
это структура практики в контейнере, просто потому что так она туда монтируется

sora [11:50 PM] 
Бедный Кирилл уже наверное жалеет, что решил организовать воркшоп :simple_smile:

kirill.mokevnin [11:50 PM] 
но вы же видели репозиторий hexlet-exercise-kit и примеры которые показывают как выглядит практика

[11:50] 
тоже репозитории

[11:50] 
там нигде нет папки /usr/src/app

[11:51] 
kirill.mokevnin [5:37 PM] 
я сегодня уже скидывал

[5:37] 
ответы на все вопросы тут https://github.com/Hexlet/hexlet-exercise-kit/blob/master/docker.mk

[11:51] 
и еще разок для тех кто не читает  чат :wink:

[11:51] 
@sora у вас не должна быть разная нода
1  

antonshwab [11:52 PM] 
я спрашиваю не оттого что не читаю чат, а оттого что не понимаю

[11:52] 
ладно)

kirill.mokevnin [11:52 PM] 
вот собственно поэтому я и сказал что нужно разобраться

[11:52] 
я понимаю если бы вы сказали “я разобрался и все равно не понял"

[11:52] 
так вы же не пробуете даже разобраться и уже говорите “я не понял"

[11:52] 
в этом и суть воркшопа

[11:52] 
я направляю и говорю “вот тут надо разобраться для этого вам надо читать про это"

[11:53] 
сегодня много много раз я написал что надо разобраться с тем что происходит в docker.mk и вам для этого нужно понять make + docker volume  и еще привел несколько команд выше

[11:53] 
вот если у вас с этим возникнут вопросы, тогда другое дело

[11:54] 
там внутри три команды последовательно make build, make start, make test

[11:54] 
каждая из команд однозначно говорит что происходит

[11:54] 
как запускается докер, как собирается образ, как прогоняются тесты

[11:55] 
если туда внимательно посмотреть то там и можно увидеть эту папку `/usr/src/app` и если прочитать про docker volume то можно еще увидеть что эта папка существует только внутри контейнера

[11:55] 
снаружи нет такой папки

[11:55] 
о чем говорит документация hexlet-exercise-kit

[11:56] 
 ```2. Create Folders

cd hexlet-exercise-kit
mkdir courses
mkdir courses/course-<name>
mkdir courses/course-<name>/<lesson-name>_exercise
```

[11:56] 
если кто не верит, то вот эти команды и пути это правда

[11:56] 
именно так и надо

i_rastypain [11:56 PM] 
<lesson-name> мы же делаем не для каких-то конкретных уроков.

kirill.mokevnin [11:56 PM] 
о сорри, для челенджей это чуть по другому называется, но структура путей такая же

[11:57] 
courses/challenge-courseslug/courseslug-<challenge_name>_challenge

i_rastypain [11:57 PM] 
`/courses/php-basics/challenges/php_basics_compare_versions` как-то так?

kirill.mokevnin [11:57 PM] 
но система на это не завязана, у вас бы все равно заработало

[11:57] 
главное что структура папок такая же

[11:57] 
вложенность

[11:58] 
https://www.dropbox.com/s/6j6z2m10k8ab2m7/Screenshot%202016-04-01%2021.57.58.png?dl=0

[11:58] 
эх, там на скрине косяк есть, старые упражнения некоторые еще имеют такое окончание _practice, это устарело

[11:58] 
сейчас все окончания _challenge


----- Today April 2nd, 2016 -----
[12:01] 
надо чтобы хоть кто нибудь завел мейк команды, чтобы другим подсказывать

akasstalkalex [12:15 AM] 
вроде как завел

kirill.mokevnin [12:16 AM] 
кул!

[12:16] 
ты себе примерно так это представлял или по другому?

akasstalkalex [12:17 AM] 
по-другому, думал на базе бейз образа делать надо, но прям внутри него, оказалось все проще

kirill.mokevnin [12:18 AM] 
у этой системы куча разных возможностей

[12:18] 
как видишь мы можем соорудить почти все что угодно

[12:18] 
для практики

[12:19] 
но это не единственная имплементация, мы к текущему виду шли полгода где то (edited)

akasstalkalex [12:19 AM] 
получилось довольно удобно

dmitriy.nesvitaylo [12:52 AM] 
эм,. Кирилл, неужели человек без опыта может в этом разобраться?
```порядок такой 1) делаешь репу и внутри правильную структуру соответствующую example 2) добиваешься того что отрабатывают make build, make start, make test 3) пишешь тесты, пишешь код, запускаешь make test (повторяется много раз, пары меняются) 4) заливается код на гитхаб```
(edited)

[12:53] 
блин, ну это и выглядит просто..

sashashakun [12:53 AM] 
Для этого у тебя напарник же:simple_smile:

moofkit [12:56 AM] 
да когда еще babel бы попробовал)

[1:01] 
@kirill.mokevnin: а почему было принято решение использовать  es2015 стандарт для курса? сейчас получается не все однозначно с этим.

[1:02] 
или это уже промышленный стандарт?

kirill.mokevnin [1:02 AM] 
еще как может, сделать “такую же структуры репозитория” это скопировать папку и переназвать :wink:

[1:02] 
для какого курса?

[1:02] 
основы программирования?

moofkit [1:02 AM] 
да

kirill.mokevnin [1:03 AM] 
потому что это не курс по js

akosorotov [1:03 AM] 
ды

moofkit [1:03 AM] 
а понял

akosorotov [1:03 AM] 
ой

kirill.mokevnin [1:03 AM] 
но в js мы тоже будем делать es6

[1:04] 
потому что так устроены люди, им надо все самое свежее иначе они будут косо на это смотреть

[1:04] 
вот вышел php7 и сразу посыпались вопросы “а имеет ли смысл учить php5?"

[1:04] 
для тех кто в теме все очевидно, но армия новичков она такая

[1:04] 
так что ничего личного, просто бизнес

moofkit [1:04 AM] 
а вы используете на продакшене?

kirill.mokevnin [1:04 AM] 
да мы давным давно на es6

[1:04] 
и не только мы

[1:05] 
я недавно статью скидывал как ebay перешел на es6

[1:05] 
в целом если говорить про наше окружение, то все на es6

[1:06] 
а через полгода год, когда мы стек завершим, то проекты не использующие es6 будут странными

[1:06] 
сейчас уже если бабель не используешь то это подозрительно)

[1:06] 
кстати более того, мы уже на es7 :smile:

[1:06] 
у нас async/await во всю

moofkit [1:10 AM] 
а в рельсе разве все это поддерживается из коробки? или вы не применяете asset_pipeline?

kirill.mokevnin [1:11 AM] 
рельса тут сбоку

[1:11] 
в конце концов js инфраструктура генерирует ровно один файлик который цепляется в rails

[1:11] 
через asset pipline

[1:12] 
а так классика webpack/babel

sashashakun [1:12 AM] 
добро пожаловать в мир js, пара лет и уже классика

[1:12] 
если не меньше)

moofkit [1:12 AM] 
для меня все вновинку)

kirill.mokevnin [1:15 AM] 
у хекслета принципы такие “вышла альфа, обновляй продакшен” “деплой потом разберемся" (edited)

[1:15] 
:smile:

[1:16] 
поэтому для нас классика наступает чуть раньше чем для другого мира -) (edited)

[1:17] 
“спасибо докеру за это"

moofkit [1:18 AM] 
я так понял докер вы сначала взяли как решение проблемы с независимыми окружениями?

kirill.mokevnin [1:18 AM] 
да, а потом и перевезли на него все остальное

sashashakun [1:19 AM] 
>у хекслета принципы такие “вышла альфа, обновляй продакшен” “деплой потом разберемся»
а так сразу и не скажешь:simple_smile:

krigar1184 [1:19 AM] 
> у хекслета принципы такие “вышла альфа, обновляй продакшен”
И как, приходилось об этом жалеть?

moofkit [1:19 AM] 
стали бы делать новые проекты с докером?

kirill.mokevnin [1:19 AM] 
выкинули стейджинг, сделали имутабл базу

[1:19] 
и выдохнули

[1:20] 
только с самим докером жалеть приходилось, слишком тяжелая инфраструктура

[1:20] 
собрать с нуля тачку это много часов, пока туда 50 гигов закачается

[1:20] 
при этом это простой

[1:20] 
а каждый релиз докера это жесть

[1:20] 
поэтому всегда надо дожидаться версии x.x.3 (edited)

[1:22] 
а так у нас бутстрап альфа, бабель шестой была альфа, es6 async/await, последняя версия ноды, руби)

[1:22] 
5.9.1 в продакшене

[1:22] 
а она на днях вышла

[1:23] 
ansible двойку использовали долго еще до релиза

moofkit [1:26 AM] 
на острие прогресса) эх а я расстраиваюсь когда мажжорная версия выходит какой-нибудь библиотеки потому что это больно и как правило что-то ломается

kirill.mokevnin [1:27 AM] 
запустил тесты и в продакшен

sashashakun [1:28 AM] 
Здесь все неловко замолчали, потому что тестов то нет)

[1:28] 
У меня есть к слову, с тестами жизнь стало сильно проще

moofkit [1:28 AM] 
есть конечно) не так все плохо

kirill.mokevnin [1:29 AM] 
но это не значит что мы такие не ломаемся, вы сами часто видите когда деплой, то какая-нибудь херня происходит

[1:29] 
просто в этом отношении есть несколько важных правил. Знаете какое самое главное?

[1:29] 
это касается любого проекта

moofkit [1:29 AM] 
быстрый откат? (edited)

kirill.mokevnin [1:30 AM] 
откуда ты знаешь? :thinking_face:

sashashakun [1:30 AM] 
очевидно же

kirill.mokevnin [1:30 AM] 
вот нифига

[1:30] 
кажется вы пропитались энергией хекслета

sashashakun [1:30 AM] 
еще есть способ «костыляем и деплоим сверху»

kirill.mokevnin [1:30 AM] 
hot fix выдавать должен обычный мозг)

[1:30] 
а хекслет мозг должен выдавать откат

sashashakun [1:30 AM] 
Не, это плохая практика

kirill.mokevnin [1:31 AM] 
откат должен быть простой до безобразия, моментальный и однокнопочный

sashashakun [1:31 AM] 
Я как-то фиксил так в течении дня, очень горело, потом две недели разгребал

kirill.mokevnin [1:31 AM] 
однокомандный

[1:31] 
make rollback

greencode [1:31 AM] 
с флубитс и гитхабом разобрались? Кто пушить должен?

kirill.mokevnin [1:31 AM] 
и все

[1:32] 
теперь смотрите какая логика, раз один фиг надо уметь быстро откатываться, то зачем париться о качестве слишком сильно, когда можно двигаться чертовски быстро и в процессе доделывать.

moofkit [1:32 AM] 
@greencode любой из вас

[1:33] 
но один да

greencode [1:33 AM] 
>любой из вас
ок, значит кто-то один

kirill.mokevnin [1:33 AM] 
причем речь идет не о том что качество кода плохое, я думаю вы мне поверите если я скажу что у нас качества кода очень ок), а речь идет о всестороннем тестировании отладке и так далее

[1:33] 
поэтому мы любим деплоить в пятницу вечером

[1:33] 
или “задеплоили и пошли обедать” :smile:

[1:34] 
у @plugin73 фотки есть как он где то из уазика деплоит (был баг и надо было фигануть по быстрому)

moofkit [1:34 AM] 
а я про себя думаю работает - не трогай)

[1:38] 
а как вообще глобально решается этот вопрос? или это от проекта зависит? вот допустим достался легаси проект. обновлять/не обновлять

sashashakun [1:39 AM] 
Покрывать тестами

[1:39] 
Я так думаю

moofkit [1:40 AM] 
и типа если есть тесты то остальное не вопрос?

kirill.mokevnin [1:40 AM] 
это вопрос бизнеса в первую очередь

[1:41] 
очень часто действительно в легаси историях “работает не трогай"

[1:41] 
может произойти так что этот проект закроют через 2 месяца

[1:41] 
а вы вложили туда кучу сил (а бизнес потратил кучу денег)

[1:41] 
у меня было такое в жизни и это был очень ценный урок

[1:41] 
два месяца рефакторинга и проект был продан

[1:41] 
или в целом проект не нуждается в развитии

[1:41] 
только мелкие фиксы изредка

freepad [1:42 AM] 
@kirill.mokevnin: а репозитории для workshop мы завтра будем делать?

kirill.mokevnin [1:42 AM] 
можете сейчас

moofkit [1:43 AM] 
@freepad: советую сделать сейчас. и посмотреть что у других

[1:45] 
бизнесу как правило все равно какую версию ноды или руби ты используешь. но наверное это и есть задача для инженера

kirill.mokevnin [1:45 AM] 
да, его задача принимать решения на основе бизнес задач и бизнес целей (edited)

i_rastypain [1:53 AM] 
@sashashakun: всё настроил?

sashashakun [1:53 AM] 
nope

i_rastypain [1:54 AM] 
docker собирается?

sashashakun [1:55 AM] 
Какой там докер, куда собирается, тут бы джаву в паре с flootbits завести:simple_smile: (edited)

i_rastypain [1:55 AM] 
я вот пока не совсем догнал куда монтировать рабочий проект. к /tmp внутри контейнера?

kirill.mokevnin [1:55 AM] 
внутри рабочего проекта ты делаешь make build, make start, make test

[1:55] 
оно все само сделает

i_rastypain [1:56 AM] 
магия

[1:57] 
до этого не стартовало в рабочем проекте

[1:57] 
поэтому пошёл дальше

kirill.mokevnin [1:58 AM] 
заработало?

i_rastypain [1:58 AM] 
да, база ставится

kirill.mokevnin [1:58 AM] 
ну а теперь открывай docker.mk и читай команды баша

[1:58] 
там немного наворочено, но я думаю коллективно разберетесь

i_rastypain [1:59 AM] 
да, их я понял

kirill.mokevnin [1:59 AM] 
кстати все теперь понимают зачем мейк нужен?)

[1:59] 
я про него постоянно говорю

[1:59] 
что это универсальная документация

[1:59] 
и универсальный запускатор

i_rastypain [2:00 AM] 
да это вообще круть)

[2:01] 
а я изначально вручную запустил контейнер с примонтированием директории с заданием

akasstalkalex [2:02 AM] 
вот вот)

kirill.mokevnin [2:02 AM] 
кстати ребят, я вас попрошу после воркшопа отзывы собрать если вы не против

[2:02] 
такие про которые все говорят “да это они сами себе напридумывали” :smile:

[2:02] 
я думаю вам уже есть что сказать, а потом еще больше будет

akosorotov [2:02 AM] 
У меня тоже всё получилось. Только я пока осознал, что контейнер - это просто тестилка и не надо в него лазить, так часа полтора убил :simple_smile:

kirill.mokevnin [2:02 AM] 
не против?)

[2:03] 
вы можете в него залезть!

[2:03] 
угадайте как?)

[2:03] 
make ?

i_rastypain [2:03 AM] 
bash

kirill.mokevnin [2:03 AM] 
попробовал?

i_rastypain [2:03 AM] 
ещё нет

kirill.mokevnin [2:04 AM] 
make bash это не подключиться к тому что запущено, это просто стартанут контейнер от этого образа

[2:04] 
make attach на самом деле

[2:04] 
он подключается к тому что ты стартанул командой make start

i_rastypain [2:04 AM] 
а точно. `docker exec`

kirill.mokevnin [2:04 AM] 
соответственно там поднято все окружение и можно творить делов

[2:04] 
в docker.mk еще можно познать дзен обеспечения идемпотентности

i_rastypain [2:06 AM] 
`make all` = 3 шага. сборка, запуск и тест (edited)

[2:07] 
надо попробовать

akasstalkalex [2:07 AM] 
у меня вообще магия...докер создал новые папки в виртуалке, в папке которая проброшена в винду, в итоге они появились в винде)

i_rastypain [2:08 AM] 
получается, примонтирован каталог на винде

akasstalkalex [2:09 AM] 
вагрант

i_rastypain [2:09 AM] 
он же синхронизирует

akosorotov [2:10 AM] 
странно. make all тест не идёт, а последовстельно руками запускаю - проходит

i_rastypain [2:10 AM] 
кстати, пока я баловался с докером. с volume тот же эффект вагранта - изменяю на хост-машине в каталоге, меняется и в контейнере

akosorotov [2:11 AM] 
так понятно - он же туда смонтирован

freepad [2:12 AM] 
структура у репозитория должна быть как у этого?
https://github.com/Hexlet/example_challenge

i_rastypain [2:13 AM] 
кстати, теперь очень становится понятно, как работает практика на Хекслете)

std [2:15 AM] 
Установил докер, раньше с ним не работал. Выполнил `docker pull hexlet/hexlet-base`, что-то скачалось. Не знаю правда куда. Дальше что делать? Качать hexlet-exercise-kit?

i_rastypain [2:15 AM] 
@std к какому курсу будешь делать задачу?

std [2:16 AM] 
javascript

i_rastypain [2:16 AM] 
тебе нужно ещё выполнить `docker pull hexlet/hexlet-javascript`

akosorotov [2:17 AM] 
а интересно, докер его сам не притащит при первом обращении ?

akasstalkalex [2:17 AM] 
заранее пул делать необязательно, он в процессе может скачаться вроде (edited)

akosorotov [2:17 AM] 
о, вот и ответ :simple_smile:

i_rastypain [2:18 AM] 
ну да)

[2:18] 
что это я

std [2:19 AM] 
А kit нужно вытянуть?

akosorotov [2:19 AM] 
да

[2:19] 
и пример челенжда

std [2:20 AM] 
а пример откуда?

akosorotov [2:20 AM] 
https://github.com/Hexlet/example_challenge.git

[2:22] 
хоть тут и челендж про sql, но тест к нему на js (edited)

std [2:23 AM] 
спасибо

freepad [2:48 AM] 
Пишу
```make start
```
а мне консоль ошибка
```make: *** Нет правила для сборки цели `start'.  Останов.
```

[2:48] 
что делаю не так?

sashashakun [2:48 AM] 
Покажи makefile (edited)

freepad [2:49 AM] 
https://github.com/Hexlet/hexlet-exercise-kit/blob/master/docker.mk

sashashakun [2:49 AM] 
это не он

[2:49] 
вот он https://github.com/Hexlet/hexlet-exercise-kit/blob/master/Makefile

freepad [2:49 AM] 
да, понял что не туда смотрел, что это уже команды докеру...

freepad [2:58 AM] 
нам ведь docker.mk это типо make файла для docker. Ток как с ним работать?

rende11 [3:02 AM] 
Настроить make (только для тех у кого Windows https://www.gnu.org/software/make/). кто то может с этим помочь ?

denis.kozlov [3:13 AM] 
@freepad сделай в Makefile include docker.mk

bcegoqpehu [3:24 AM] 
joined #hexlet-workshops

freepad [3:28 AM] 
Все верно подготовил?
https://github.com/freepad/php-basics_palindrome_challenge

kirill.mokevnin [3:29 AM] 
ребят, я завтра буду появляться эпизодически и подсказывать что куда

[3:29] 
в принципе многие из вас уже ухватили суть и понимают что надо делать, просьба помочь остальным

[3:29] 
если завтра с утра сформируются пары, мы их тоже добавим, даже если я вас не добавил но вы сформировались, то делайте все вместе со всеми

[3:29] 
позже добавим

[3:29] 
так что в 10 по москве стартуйте

freepad [3:30 AM] 
 Pinned a message. See all pinned items in this channel.
kirill.mokevnin
ребят, я завтра буду появляться эпизодически и подсказывать что куда
Today at 3:29 AM

freepad [3:30 AM] 
 Pinned a message. See all pinned items in this channel.
kirill.mokevnin
в принципе многие из вас уже ухватили суть и понимают что надо делать, просьба помочь остальным
Today at 3:29 AM

freepad [3:30 AM] 
 Pinned a message. See all pinned items in this channel.
kirill.mokevnin
если завтра с утра сформируются пары, мы их тоже добавим, даже если я вас не добавил но вы сформировались, то делайте все вместе со всеми
Today at 3:29 AM

kirill.mokevnin [3:30 AM] 
если вы закончите свою задачу очень быстро (а многие уже близки к этому), то возьмите какой-нибудь другой курс и прокачайтесь через него (курс с другой технологией).

ortex [3:32 AM] 
@kirill.mokevnin:  добавь еще пару я и @bcegoqpehu;  почта diskbu@yandex.ru (edited)

brownmoose3q [3:57 AM] 
добавил

eye [4:04 AM] 
мейки кажется отработали О.о

ortex [4:04 AM] 
а у меня только build и start

eye [4:04 AM] 
повторно тест?

[4:05] 
у меня со второго раза тест прошел. ругался на запуск базы или что-то вроде

ortex [4:05 AM] 
потому что постгрес не запущен

eye [4:05 AM] 
если повторить make test спустя время - тоже не работает?

ortex [4:05 AM] 
неа

eye [4:06 AM] 
```  1) rows should be updated:
     error: the database system is starting up
      at Connection.parseE (/usr/local/lib/node_modules/pg-promise/node_modules/pg/lib/connection.js:539:11)
      at Connection.parseMessage (/usr/local/lib/node_modules/pg-promise/node_modules/pg/lib/connection.js:366:17)
      at Socket.<anonymous> (/usr/local/lib/node_modules/pg-promise/node_modules/pg/lib/connection.js:105:22)
      at readableAddChunk (_stream_readable.js:153:18)
      at Socket.Readable.push (_stream_readable.js:111:10)
      at Pipe.onread (net.js:531:20)
```
у меня так ругалось. я потаращился, потупил минут 5. Повторил make test - отработало

ortex [4:07 AM] 
added a Plain Text snippet 
     Error: connect ECONNREFUSED /var/run/postgresql/.s.PGSQL.5432
      at Object.exports._errnoException (util.js:890:11)
      at exports._exceptionWithHostPort (util.js:913:20)
      at PipeConnectWrap.afterConnect [as oncomplete] (net.js:1061:14)
Add Comment
eye [4:07 AM] 
о, да, это что-то более неприятное, на мой вкус.

[4:08] 
семь бед - один ресет...
если заново make build, make start?

ortex [4:08 AM] 
канечно делал)

eye [4:08 AM] 
пеечааль..

[4:11] 
sudo make bash ? 
дойти до пути, на который ругается

ortex [4:14 AM] 
added a Plain Text snippet 
bash-4.3$ psql
psql: could not connect to server: Connection refused
        Is the server running locally and accepting
        connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?
bash-4.3$ /etc/init.d/postgresql start
Add Comment Click to expand inline 8 lines
eye [4:17 AM] 
так.. мы стандартный пример запускаем? набор выполняемых команд тот же?
а какая операционка? может конфликтует что-то из-за особенностей

ortex [4:18 AM] 
стандартный

eye [4:18 AM] 
и мейки проводили с повышением привелегий?

ortex [4:18 AM] 
https://github.com/ortex/hexlet-workshop

[4:18] 
ага

[4:20] 
операционка mac  у меня, не думаю что это важно)

eye [4:23 AM] 
меня смущает, что изменена структура.
https://floobits.com/Eye/workshop-hexlet-1/file/hexlet-exercise-kit/Makefile:1
https://floobits.com/Eye/workshop-hexlet-1/file/hexlet-exercise-kit/courses/challenge-courseslug/courseslug-happy_numbers_challenge/Makefile:1
вот при такой конфигурации у меня сработало на убунте

ortex [4:24 AM] 
щас попробую поменять структуру

eye [4:25 AM] 
ну т.е. вот эти три вложенные папки

ortex [4:26 AM] 
да, я понял

eye [4:30 AM] 
видимо не очень помогло?..

ortex [4:36 AM] 
в процессе)

[4:36] 
постгрес не стартовал потому что я потерял services.conf

eye [4:36 AM] 
а.. теперь ок?

ortex [4:37 AM] 
нет

ortex [4:37 AM] 
added a Plain Text snippet 
MacBook-Air-andrew:workshop_challenge andrew$ make start
docker run -d -t \
                -v /Users/andrew/workspace/hexlet-workshop/courses/challenge-courseslug/workshop_challenge/services.conf:/etc/supervisor/conf.d/services.conf \
                -v /Users/andrew/workspace/hexlet-workshop/courses/challenge-courseslug/workshop_challenge/exercise/:/usr/src/app \
Add Comment Click to expand inline 11 lines
ortex [4:38 AM] 
теперь не стартует

ortex [4:50 AM] 
работает)

[4:50] 
спасибо за участие)

[4:51] 
надо было папки правильно именовать, Кирилл об этом вроде даже говорил...

eye [4:51 AM] 
грац..

[4:51] 
а.

[4:51] 
ясно, а об какую спотыкался получилось выяснить?

ortex [4:51 AM] 
структура папок:
courses/challenge-courseslug/courseslug-<challenge_name>_challenge

[4:52] 
courses/challenge-courseslug/workshop_challenge - у меня было

eye [4:54 AM] 
нда.. что-то я совсем ничего не понимаю ) воркшоп через 8 часов.. надо наверное поспать

brownmoose3q [5:14 AM] 
Он забилдился и запустился! :,)

bcegoqpehu [5:21 AM] 
дыа...

[5:24] 
под виндой это всё гораздо интереснее
1 1  

capatillo [7:05 AM] 
а где взять <challenge_name> для реакта ?

capatillo [8:11 AM] 
uploaded and commented on an image: react exercise 
1 Comment
это имена челленджей ?

kirill.mokevnin [10:27 AM] 
когда постгря говорит 'the database system is starting up' это означает что вы слишком резко набрали make test после make start. Постгрес просто не успел запуститься.

[10:28] 
а откуда скрин выше?

capatillo [10:43 AM] 
с вебинара 5 про тдд

kirill.mokevnin [10:44 AM] 
это устаревшие названия, правильные описаны в гисте

dmitriy.nesvitaylo [10:44 AM] 
доброе утро! можно таблицу участвующих, пож

kirill.mokevnin [10:45 AM] 
https://github.com/Hexlet/docs/blob/master/create-lesson.md это наша оф дока

[10:45] 
немного устарела, пулреквесты приветствуются

capatillo [10:46 AM] 
а зачем на английском ? :simple_smile: и можео ссылочку на гист с названиями ?

kirill.mokevnin [10:48 AM] 
зайдите на en.hexlet.io

[10:49] 
гист в описании этого канала

dmitriy.nesvitaylo [10:51 AM] 
может кто-то скинуть таблицу пар на воркшоп?

kirill.mokevnin [10:53 AM] 
https://docs.google.com/spreadsheets/d/1vV6wnFWjLITit2_XIl-qRMInp95KrtuIWEn3P_PGfPM/edit#gid=0

dmitriy.nesvitaylo [10:53 AM] 
спасибо

kirill.mokevnin [10:54 AM] 
@ortex: добавил

[10:55] 
из всех репозиториев правильно назван только https://github.com/moofkit/programming_basics_morse_challenge

[10:55] 
в начале слаг курса, в конце challenge

[10:55] 
нотация - нижние подчеркивания

capatillo [10:57 AM] 
последний раз попробую спросить - где взять названия челленджей для реакта ?

kirill.mokevnin [10:58 AM] 
'в начале слаг курса, в конце challenge

[8:55] 
нотация - нижние подчеркивания"

[10:58] 
по середине имя челенджа

[10:59] 
programming_basics_morse_challenge

capatillo [10:59 AM] 
то есть название свое придумать ?

kirill.mokevnin [10:59 AM] 
конечно, у меня нет в запазухе бесконечного количества названий для всех возможных задач)

[10:59] 
вы же задачу сами придумываете

capatillo [10:59 AM] 
ааа... ну я то думал что по названию и челендж будет скачиваться какой-нибудь

kirill.mokevnin [11:01 AM] 
Главные просьбы по процессу: Пишите код парно, выше мы обсуждали как это происходит, и вы всегда можете прочитать в википедии об этом или спросить в чате. Самое главное, пишите сначала тесты, и только после этого код. Если вы не понимаете как это делать, не надо забивать, спросите тут в чате.

[11:03] 
tdd не подразумевает что вы сначала пишите ВСЕ тесты, а потом ВСЮ реализаци. TDD подразумевает разработку через  РЕФАКТОРИНГ. То есть вы пишите самый примитивный тест, потом самую примитивную реализацию, дальше вы пишите следующий тест и необходимую реализацию. http://citforum.ru/SE/testing/mod_test/

[11:03] 
http://citforum.ru/SE/testing/mod_test/1.gif (5KB)
[11:03] 
то есть сначала пишется тест, потом вы его запускаете и он должен упасть, после этого вы пишите код и тест должен пройти, после этого вы рефакторите и снова пишите тест

[11:04] 
это не относится к курсу по reactjs, потому что писать через TDD интерфейсы крайне тяжело и не эффективно, поэтому тесты надо писать одновременно с кодом

ivanlemeshev [11:23 AM] 
кто еще без пары?

[11:23] 
и хочет участвовать?

ivanlemeshev [11:28 AM] 
я не смогу участвовать нужна пара для @i_rastypain

macoso [11:46 AM] 
@ivanlemeshev  какой язык?

ivanlemeshev [11:47 AM] 
sql + js для тестов

macoso [11:49 AM] 
Я знаю js на начальном, sql не знаю

[11:49] 
Я лучше буду наблюдателем

[11:50] 
Чем тормозить

ivanlemeshev [11:50 AM] 
плохой подход)

bedman [11:53 AM] 
лучше тормозить пробовать, и ничего не получится,  чем вообще не попробовать, так хотя бы опыт будет

macoso [11:53 AM] 
Я совсем новичок

[11:56] 
Если он согласен взять балласт, то я согласен

[11:56] 
:joy:

[11:56] 
Не хочу навязываться (edited)

ivanlemeshev [11:56 AM] 
его пока здесь нет, ждем, может кто еще захочет)

mifreal [11:56 AM] 
Я пока не пойму, есть у меня пара или нет. @brokoli кто-нибудь видел?

ivanlemeshev [11:57 AM] 
не видел

iandrew [12:08 PM] 
joined #hexlet-workshops

krigar1184 [12:12 PM] 
Ребят, кто юзает floobits с атомом, ни у кого не было ошибки Uncaught TypeError: string.indexOf is not a function при попытке присоединиться к воркспейсу?

ivanlemeshev [12:12 PM] 
не было вроде такого

i_rastypain [12:13 PM] 
@macoso ты тут? (edited)

macoso [12:13 PM] 
Здеся

bedman [12:13 PM] 
кто для ruby пишет у всех wrong видит? в dockerfile делаю RUN gem install wrong, в solution reguire wrong, и говорит нет такого

jllfsh [12:15 PM] 
Всем привет! Для того, чтобы стартануть нужно только настроить floobits и docker до момента `docker pull hexlet/hexlet-base`? Что-то еще сделать необходимо кроме этого? А то вижу что тут люди уже вовсю тесты пишут

bedman [12:15 PM] 
оох как много всего надо сделать

ivanlemeshev [12:16 PM] 
кто пишет, зачем пишут?)

[12:16] 
это же нужно во время воркшопа делть

[12:16] 
какой смысл заранее все это делать)

bedman [12:16 PM] 
а кто пишет?

jllfsh [12:16 PM] 
Т.е. моих действий достаточно?

ivanlemeshev [12:16 PM] 
по идее да

mifreal [12:16 PM] 
Нужно писать тесты для тестов? Или сразу для упражнений?

ivanlemeshev [12:17 PM] 
суть же в воркшопа в выполнении задания и парном программировании

[12:17] 
не нужно писать тесты для тестов

mrtheyann [12:17 PM] 
а что насчёт настройки хаба по всем правилам?

jllfsh [12:17 PM] 
Ну просто не хочется с самого начала делать не то что нужно)))

mrtheyann [12:18 PM] 
это разве не необходимое условие?

[12:18] 
а-ля https://github.com/moofkit/programming_basics_morse_challenge/blob/master/docker.mk

bedman [12:19 PM] 
я думаю необходимое

jllfsh [12:21 PM] 
Хм.. Где почитать как это делать?

[12:23] 
https://gist.github.com/mokevnin/1148dc09d4bcfa20fbc5177f09e8ca1f тут об этом ничего не написано, может было в чате и я пропустил?

goplon [12:25 PM] 
boot2docker уже есть в Docker toolbox?

ivanlemeshev [12:27 PM] 
должен быть

[12:27] 
там все из коробки

[12:28] 
ты на маке?

moofkit [12:28 PM] 
этот файл я скопировал из примера. он нужен чтобы работали команды типа  make test

goplon [12:28 PM] 
да на маке

ivanlemeshev [12:29 PM] 
uploaded and commented on an image: 2016-04-02_12-28-21.png 
1 Comment
@goplon: тогда просто ставишь докер тулбокс и запускаешь это и дальше уже работаешь с докером

twilingway [12:30 PM] 
Утро
1  

goplon [12:33 PM] 
hexlet-exercise-kit/courses/course-name/name_exercise

[12:33] 
не могу скачать

[12:33] 
прав нет говорит

ivanlemeshev [12:35 PM] 
а откуда ты это пытаешься скачать и где ты такое взял?

[12:35] 
вот же тут написано как нужно делать https://github.com/Hexlet/hexlet-exercise-kit

[12:36] 
вместо name должен быть название курса в первом случае, во втором название управжнения

openlibser [12:38 PM] 
Я правильно понимаю, что в базовый контейнер можно будет поставить свой софт используя Dockerfile?

goplon [12:39 PM] 
сделал первый урок, папку то есть (edited)

i_rastypain [12:39 PM] 
@openlibser: да, всё что угодно)

brownmoose3q [12:40 PM] 
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459533409002273

[12:40] 
немножко про названия

openlibser [12:41 PM] 
А доступа к интернету из контейнера не будет?

kirill.mokevnin [12:42 PM] 
на продакшене не будет. А зачем вам?

sora [12:42 PM] 
Переименовали репу.

eye [12:43 PM] 
courses/challenge-courseslug/courseslug-taskname_challenge
вот вроде валидная комбинация для пути
courseslug заменяется на имя курса
taskname на имя задачи. 
Кирилл, только напомни, длинные имена курсов и задач разделяются дефисами или подчеркиваниями?

kirill.mokevnin [12:44 PM] 
подчеркивания

sora [12:44 PM] 
https://github.com/jougene/programming_basics_bricks_count_challenge (edited)
3  

brownmoose3q [12:48 PM] 
https://github.com/BrownMoose3Q/php_functional_up_your_eyes_challenge ? (edited)

iandrew [12:48 PM] 
добрый день! как добавиться в табличку пар?

alen [12:50 PM] 
Добрый день!
Чекни пожалуйста, правильно все сделал?
https://github.com/Aviciii/php_basics

brownmoose3q [12:50 PM] 
имейл кинь

sora [12:51 PM] 
@alen: Нет

[12:51] 
Вот правильное название

[12:51] 
https://github.com/jougene/programming_basics_bricks_count_challenge

[12:51] 
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459573108002576
1  

brownmoose3q [12:51 PM] 
@iandrew:  you're in

versusbassz [12:54 PM] 
@kirill.mokevnin: можно реализовывать задачи из codebattle? (edited)

kirill.mokevnin [12:54 PM] 
@channel Начинаем! гоу гоу. Выше я описал как работать через тесты.

[12:54] 
можно все, главное чтобы задача не требовала знаний больше чем в курсе
8 5 1  

moofkit [1:05 PM] 
так а бриф то будет?)

lexus [1:05 PM] 
joined #hexlet-workshops

kirill.mokevnin [1:05 PM] 
а вчера уже все проговорили)

moofkit [1:05 PM] 
а то есть начинаем?)

kirill.mokevnin [1:05 PM] 
но напишу чуть позже

[1:06] 
да!

ricpic [1:06 PM] 
joined #hexlet-workshops

krigar1184 [1:11 PM] 
https://docs.google.com/spreadsheets/d/1vV6wnFWjLITit2_XIl-qRMInp95KrtuIWEn3P_PGfPM/edit#gid=0 мы работаем с agaspher, поправьте

sora [1:12 PM] 
Я правильно понял что корневая директория должна быть hexlet-exercise-kit

[1:12] 
?

alexandr056 [1:12 PM] 
joined #hexlet-workshops

sora [1:12 PM] 
И потом courses/challenge-courseslug/courseslug-<challenge_name>_challenge\

alexandr056 [1:13 PM] 
новичкам тут тяжко будет?

alexander37137 [1:14 PM] 
joined #hexlet-workshops. Also, @dzhakhar joined, @jokius joined.

kirill.mokevnin [1:16 PM] 
@alexandr056: не важно как будет главное участие!

[1:16] 
кто еще пару ищет?

kny [1:16 PM] 
joined #hexlet-workshops

sora [1:17 PM] 
uploaded an image: Снимок экрана 2016-04-02 в 10.17.12.png 
Add Comment
sora [1:17 PM] 
Правильная структура директорий проекта?

alexandr056 [1:18 PM] 
блин с настройками орпаздал(((( не прочит

[1:18] 
ал че сделать надо(

[1:18] 
ребят а будет запись типа вебинара?

kirill.mokevnin [1:18 PM] 
вы себе пару найдите и вперед

[1:18] 
запись чего? прямо сейчас уже все работают

[1:18] 
@sora на самом деле важна только вложенность и имя репозитория (edited)

[1:19] 
промежуточные папки не участвуют в процессах

[1:19] 
это больше для организации локальной

[1:19] 
у меня сотни упражнений

amorroma [1:21 PM] 
left #hexlet-workshops

alexandr056 [1:22 PM] 
первый раз тут ниче не пойму? есть инструкции для таких как я?)

[1:22] 
профукал  я мероприятие похоже

kirill.mokevnin [1:24 PM] 
в описании инструкция

[1:24] 
прочитайте

[1:24] 
и спрашивайте по ходу действа

[1:25] 
в описании канала (edited)

strelov1 [1:28 PM] 
А где описание?

sashashakun [1:28 PM] 
в шапке канала

kirill.mokevnin [1:31 PM] 
https://docs.google.com/spreadsheets/d/1vV6wnFWjLITit2_XIl-qRMInp95KrtuIWEn3P_PGfPM/edit?pref=2&pli=1#gid=0

[1:31] 
добавил еще одно поле в конце

[1:31] 
отметьте плюсиком (не забудьте его там экранировать) те у кого мейк отработал

[1:32] 
поймем кто дошел до точки “работает” кто нет

rende11 [1:33 PM] 
https://gyazo.com/c6c86ab5602fa58a730edbf0ae1604e3  вот моя стадия make

https://gyazo.com/4e04bfffc4d61a39601fadebe21107b1 (edited)

kirill.mokevnin [1:33 PM] 
сначала надо убедиться что docker работает сам по себе

[1:33] 
тут видно что он не работает

obojdi [1:35 PM] 
есть кто без пары? :slowpoke:

kirill.mokevnin [1:35 PM] 
https://docs.docker.com/engine/installation/windows/ вот инструкция

rende11 [1:35 PM] 
https://gyazo.com/4e04bfffc4d61a39601fadebe21107b1

jougene [1:35 PM] 
uploaded an image: Снимок экрана от 2016-04-02 10:33:19.png 
Add Comment
rgordeev [1:35 PM] 
joined #hexlet-workshops

kirill.mokevnin [1:36 PM] 
@rende11: проверь так как оно просит, реальным запуском

[1:36] 
docker run -it ubuntu bash

vktrtz [1:36 PM] 
joined #hexlet-workshops

kirill.mokevnin [1:36 PM] 
а еще лучше docker run -it hexlet/hexlet-base /bin/bash

[1:36] 
@obojdi: + @alexandr056 ?

jougene [1:36 PM] 
а как все в докере то запускать?

obojdi [1:37 PM] 
докер встал, пулл отработал, floobits и пулл челленджа из гитхаба в процессе

mrtheyann [1:37 PM] 
uploaded an image: у нас тут тоже небольшой трабл с руби 
Add Comment
jougene [1:37 PM] 
правильно ли что у нас первая строчка в докерфайле FROM hexlet/hexlet-javascript

mrtheyann [1:37 PM] 
не можем импортнуть ассерты

obojdi [1:37 PM] 
@kirill.mokevnin: оке

kirill.mokevnin [1:37 PM] 
кто не в курсе, в гугло таблицах экранирование это одиночная кавычка

[1:38] 
как вы подключаете wrong?

fox [1:38 PM] 
require 'wrong/assert'
include Wrong::Assert

kirill.mokevnin [1:38 PM] 
а от чего наследуетесь?

rende11 [1:39 PM] 
@kirill.mokevnin:  https://gyazo.com/baac287a1927054bfcc970d40eb7dbc8 - не пойму это правильное поведение или нет

kirill.mokevnin [1:39 PM] 
ruby окружение в образе hexlet/hexlet-ruby

fox [1:39 PM] 
я его запулил

kirill.mokevnin [1:39 PM] 
@rende11: да, ты оказался внутри докер контенейра

capatillo [1:39 PM] 
забавно наблюдать как люди код пишут :simple_smile: особенно когда сразу видишь ошибки, которые пишущий в упор не видит и мучается

mrtheyann [1:39 PM] 
@kirill.mokevnin: а запускать-то что? из образа

kirill.mokevnin [1:39 PM] 
@rende11: попробуй руками запусти ту команду которая внутри make build руками

[1:40] 
тааак)

[1:40] 
а вы как запускаете?

fox [1:40 PM] 
make test

kirill.mokevnin [1:40 PM] 
есть три магических команды: make build, make start, make test

[1:40] 
разберитесь что они делают посмотрев исходники docker.mk

[1:40] 
это важно и это обязательно

dmitriy.nesvitaylo [1:40 PM] 
можно ещё раз ссылку на ф-и javascript'a для тестирования (edited)

kirill.mokevnin [1:41 PM] 
какие функции?

jougene [1:42 PM] 
uploaded an image: Снимок экрана от 2016-04-02 10:41:54.png 
  Add Comment
eye [1:42 PM] 
мы просто смотрим на js урок, в нем  тестирование и решение в одном файле идут.
В такой форме ок?

kirill.mokevnin [1:42 PM] 
это вы какой урок смотрите?

[1:43] 
правильно смотреть уроки из “основы программирования"

[1:43] 
там актуальный подход

eye [1:44 PM] 
т.е. тесты отдельно, солюшн отдельно?

kirill.mokevnin [1:44 PM] 
ребят я возможно скоро выключусь часа на два, давайте вопросы все сюда

i_rastypain [1:44 PM] 
а что надо в гитхаб запушить? готовую папку `exercise`?

kirill.mokevnin [1:44 PM] 
@eye да, так как в тех уроках

capatillo [1:44 PM] 
кто-то вручную набирает массив с азбукой морзе :stuck_out_tongue_closed_eyes:

kirill.mokevnin [1:45 PM] 
https://github.com/Hexlet/example_challenge ваш репозиторий должен полностью соответствовать вот этой структуре

[1:45] 
это и есть задание и это и есть конечный результат

[1:45] 
содержимое папки exercise зависит от того что за практику вы делаете

jougene [1:45 PM] 
uploaded an image: Снимок экрана от 2016-04-02 10:45:15.png 
Add Comment
jougene [1:45 PM] 
правильно ли все?

kirill.mokevnin [1:45 PM] 
да

jougene [1:46 PM] 
то есть содержимое мейфайла уже в докер контейнере запускаются?

[1:47] 
и у вас глобально установлено babel-node

[1:47] 
она тестирует

kirill.mokevnin [1:47 PM] 
да внутри

[1:47] 
в этом и смысл докера

jougene [1:47 PM] 
а что теперь

kirill.mokevnin [1:48 PM] 
реализовать саму задачу

[1:48] 
используя tdd и парный кодинг

[1:48] 
и все

[1:48] 
ридми не забудьте

jougene [1:49 PM] 
аа, а тогда мы еще одну придумаем

koktut [1:49 PM] 
set the channel topic: https://gist.github.com/mokevnin/1148dc09d4bcfa20fbc5177f09e8ca1f

kirill.mokevnin [1:50 PM] 
покажите результат

[1:50] 
щас ревью сделаем

mrtheyann [1:50 PM] 
у нас make test так и падает, из корня не стартует совсем, из exercise падает с ошибкой импорта

[1:51] 
делаем make all, переходим в exercise, делаем make test и падаем с ошибкой выше

sora [1:51 PM] 
uploaded an image: Снимок экрана 2016-04-02 в 10.49.44.png 
Add Comment
sora [1:51 PM] 
Такая ерунда.

kirill.mokevnin [1:51 PM] 
вам не надо переходить в exercise

sora [1:51 PM] 
У Жени все работает. (edited)

kirill.mokevnin [1:51 PM] 
не надо внутри него запускать make test

[1:51] 
я нигде про это не говорил

[1:51] 
make test внутри exercise запускается уже внутри докера!

[1:52] 
не вами

[1:52] 
практика на хекслете это содержимое папки exercise

freepad [1:52 PM] 
Кто использует atom phpcs
что делать с этим warning
```A file should declare new symbols (classes, functions, constants, etc.) and cause no other side effects, or it should execute logic with side effects, but should not do both. The first symbol is defined on line 9 and the first side effect is on line 5.at line 1 col 1
```

kirill.mokevnin [1:53 PM] 
надо его прочитать и выполнить описанные рекомендации

[1:53] 
вы же поставили phpcs чтобы следовать стандартам), вот и следуйте

[1:53] 
@sora ну там тебе явно пишут что у тебя нет таски make test

[1:54] 
попробуй вникни в команду и проанализируй ее

[1:54] 
и пойми что откуда запускается

sora [1:54 PM] 
Просто у Жени все работает, файлы одинаковые….

kirill.mokevnin [1:54 PM] 
я тебя уверяю что там никакой магии

[1:54] 
ох уж эта вера в высшие силы)

sora [1:54 PM] 
:simple_smile:

kirill.mokevnin [1:54 PM] 
попробуй руками выполнить все что там делается

[1:54] 
без make test

[1:54] 
и на каждом этапе сам ручками посмотри что все есть

[1:55] 
в том случае тебе надо тупо зайти в докер контейнер так же как это делает команда

[1:55] 
и по указанному пути сделать cat Makefile

[1:55] 
и убедиться что там есть таки команда test

[1:55] 
тривиально же

[1:55] 
это и называется отладка

sora [1:55 PM] 
Т.е. войти в контейнер и руками пробовать?

kirill.mokevnin [1:55 PM] 
ну а как ты еще представляешь себе отладку?

[1:56] 
просто смотреть на экран?

[1:56] 
отладка это “делаем все шаги руками, на каждом шаге проверяем что все работает"

rende11 [1:57 PM] 
https://gyazo.com/f973c7a54846297d3e162427d93d7cce - вроде завелось

kirill.mokevnin [1:57 PM] 
https://github.com/jougene/programming_basics_bricks_count_challenge структура репозитория не правильная, на верхнем уровне нет кучи нужных файлов

sora [1:58 PM] 
Мы его еще не обновляли...

kirill.mokevnin [1:58 PM] 
ок

[1:58] 
assert.equal(18, solution(0.195, 0.5, 0.5));

[1:58] 
еще читайте документацию, что в equal передается первым параметром, а что вторым

[1:58] 
это имеет значение

[1:58] 
@rende11: что было не так?

[1:58] 
еще вопросы?)

freepad [1:58 PM] 
https://github.com/freepad/php_basics_palindrome_challenge
все верно?

kirill.mokevnin [1:59 PM] 
нет, там не должно быть docker.mk

[1:59] 
посмотрите примеры правильного челенджа который я скидывал выше

[1:59] 
и посмотрите документацию в hexlet-exercise-kit

[2:00] 
еще я во многих упражнениях накосячил (а вы за мной повторили ;)) назвав файл тестов TestSolution, правильно называть SolutionTest

[2:00] 
оно работает обоими способами, но есть соглашение

jougene [2:01 PM] 
я еще в репу не успел все закинуть

[2:01] 
после того как структуру пересоздавали

kirill.mokevnin [2:01 PM] 
@freepad: в остальном красавцы, все отлично

[2:02] 
https://github.com/freepad/php_basics_palindrome_challenge/blob/master/Makefile сравните это с https://github.com/Hexlet/example_challenge/blob/master/Makefile

rende11 [2:02 PM] 
@kirill.mokevnin:   - docker build -t $(IMAGE_ID)  - в ручную я не сообразил как собрать Image id .
просто закрыл Docker Quickstart Terminal.
И из Babun повторно запустил make

sora [2:03 PM] 
В докер вошел так docker run -it programming_basics_bricks-count_challenge_image /bin/bash

kirill.mokevnin [2:03 PM] 
docker build -t <любое слово> .

mrtheyann [2:03 PM] 
uploaded and commented on an image: buffer.png 
1 Comment
запустились!

sora [2:03 PM] 
директория root@c28e60c5b79f:/usr/src/app#

[2:03] 
Пустая.

[2:03] 
Это норм?

kirill.mokevnin [2:03 PM] 
ты конечно вошел, но наверное надо это делать так как это делает make test?

sora [2:05 PM] 
-c 'sudo -E PATH=$$PATH HOME=$(HOME)

[2:05] 
Вот это еще?

[2:05] 
Установить переменные окружения?

kirill.mokevnin [2:05 PM] 
надо сделать все в точности так же

[2:05] 
мне кажется это просто

[2:05] 
скажи, какая там запускается команда?

sora [2:06 PM] 
docker exec -it $(CONTAINER_ID) /bin/bash -c 'sudo -E PATH=$$PATH HOME=$(HOME) -u nobody make test -C /usr/src/app'

kirill.mokevnin [2:06 PM] 
ты видишь что тут даже не run запускается?

[2:06] 
ты читал что значит exec и как оно работает?

[2:06] 
как это связано с make start?

sora [2:06 PM] 
exec выполнение файла

kirill.mokevnin [2:07 PM] 
нет

[2:07] 
прочитай документацию

sora [2:07 PM] 
Команды

kirill.mokevnin [2:07 PM] 
опять же нет, это не просто выполнение команды

[2:07] 
выполнение команды это docker run

sora [2:08 PM] 
Читаю. Я с linux exec перепутал...

kirill.mokevnin [2:08 PM] 
это надо было делать после моей первой просьбы :wink: (edited)

hrom [2:09 PM] 
joined #hexlet-workshops

pgavrilov [2:09 PM] 
@kirill.mokevnin: дико извиняюсь, выкачали вообщем контейнеры hexlet base и контейнер для языка js теперь нужно зайти в контейнер и проверить команды make

openlibser [2:09 PM] 
Слушайте, а Solution на контейнер надо в докерфайле копировать или оно само в контейнер попадает?

kirill.mokevnin [2:10 PM] 
работа с докером происходит для вас прозрачно через make build make start make test

[2:10] 
все что вам надо сделать это сложить правильные файлы в правильные места

[2:10] 
вам не надо ничего руками (кроме случая отладки) запускать в докере

[2:10] 
и запускать сам контейнер

[2:11] 
чтобы понять что hexlet-exercise-kit делает с докером, открывайте файл docker.mk и читайте изучайте что делают команды build start test

jougene [2:11 PM] 
https://github.com/jougene/programming_basics_bricks_count_challenge

[2:11] 
щас правильно?

kirill.mokevnin [2:11 PM] 
я вот что понял, первое что вам надо было сделать, это скачать существующий челендж на гитхабе и запустить его
1  

[2:11] 
и потом уже свой делать

[2:12] 
иначе вы будете тупить несчадно

[2:12] 
сделайте плс это

[2:12] 
не правильно

[2:12] 
зачем ты туда docker.mk положил?

jougene [2:12 PM] 
а

kirill.mokevnin [2:12 PM] 
12:02] 
https://github.com/freepad/php_basics_palindrome_challenge/blob/master/Makefile сравните это с https://github.com/Hexlet/example_challenge/blob/master/Makefile

jougene [2:12 PM] 
он в контейнере есть?

kirill.mokevnin [2:12 PM] 
я уже писал

[2:12] 
нет его в контейнере, надо следовать ридми из hexlet-exercise-kit

[2:13] 
вы сами подумайте, к чему приведет то что вы в репозиторий docker.mk складываете? а если у меня поменяется способ работы с докером, мне все тысячи заданий переделывать? (edited)

strelov1 [2:13 PM] 
del (edited)

kirill.mokevnin [2:13 PM] 
ладно если вы не хотите читать я вам скопирую сюда

[2:14] 
hexlet-exercise-kit
This is a complete kit for teachers who want to create exercises on the Hexlet platform.

1. Get hexlet-exercise-kit

git clone https://github.com/Hexlet/hexlet-exercise-kit.git
2. Create Folders

cd hexlet-exercise-kit
mkdir courses
mkdir courses/course-<name>
mkdir courses/course-<name>/<lesson-name>_exercise

[2:15] 
mkdir  hexlet-exercise-kit/courses/course-<name>/<challenge>

jougene [2:15 PM] 
мы создали струтуру папок

kirill.mokevnin [2:15 PM] 
вы видите что тут как раз docker.mk на три уровня выше?

freepad [2:15 PM] 
Все лишнии файлы удалил
https://github.com/freepad/php_basics_palindrome_challenge (edited)

kirill.mokevnin [2:15 PM] 
поэтому внутри Makefile: include ../../../docker.mk

jougene [2:15 PM] 
он общий для всех
1  

kirill.mokevnin [2:15 PM] 
да

dmitriy.nesvitaylo [2:17 PM] 
подскажите, как правильно в js прописать импорт solution в test файл (edited)

openlibser [2:17 PM] 
Т.е по этому пути: hexlet-exercise-kit/courses/course-<name>/<challenge> положить ту структуру которая в example_challendge?

kirill.mokevnin [2:18 PM] 
git clone туда сделать

[2:19] 
https://www.dropbox.com/s/n74pxrco460qj4m/Screenshot%202016-04-02%2012.19.02.png?dl=0

[2:19] 
так понятнее?

sora [2:19 PM] 
```ip110:programming_basics_bricks-count_challenge timur$ docker exec -it fa70daac0bb9 /bin/bash -c 'sudo -E PATH=$$PATH HOME=$(HOME) -u nobody make test -C /usr/src/app'
/bin/bash: HOME: command not found```

jougene [2:19 PM] 
Кирилл прости нас за нервотрепку ))

jougene [2:20 PM] 
uploaded an image: Снимок экрана от 2016-04-02 11:19:45.png 
Add Comment
kirill.mokevnin [2:20 PM] 
прощу когда сделаете три задания

[2:20] 
:wink:

ihorbryk [2:20 PM] 
joined #hexlet-workshops

eye [2:21 PM] 
не получается разнести по файлам solution и test в js... какой-то аналог import/require существует? и где можно почитать.. (edited)

kirill.mokevnin [2:22 PM] 
так ты посмотрел практику?

dmitriy.nesvitaylo [2:22 PM] 
основы программирования php?

eye [2:22 PM] 
для js в одном файле реализовано

[2:23] 
на php разбито на два

kirill.mokevnin [2:23 PM] 
сек

[2:23] 
https://ru.hexlet.io/courses/programming-basics/lessons/expressions/exercise_unit

[2:23] 
вы может куда то не туда смотрели?

dmitriy.nesvitaylo [2:24 PM] 
ну да...невидел этот  курс по js

eye [2:24 PM] 
может не туда смотрели. :simple_smile:

kirill.mokevnin [2:25 PM] 
как это не видел? я же вас туда отправляю второй день подряд

kirill.mokevnin [2:25 PM] 
пошел за валерьянкой
1  

fatwebdev [2:25 PM] 
"специальная олимпиада на hexlet"

dmitriy.nesvitaylo [2:26 PM] 
сори, зациклился на введении в js..

[2:26] 
не внимательны

bedman [2:28 PM] 
нужен курс по докеру)
2  

kirill.mokevnin [2:28 PM] 
этот воркшоп и есть курс по докеру

[2:28] 
просто вы в таком формате еще не никогда не работали

sora [2:28 PM] 
docker exec -it programming_basics_bricks-count_challenge_container /bin/bash

ryspek [2:29 PM] 
@jougene: для воркшопа по js что ещё устанавливал на компьтер? я так понимаю eslint. Или я что-то пропустил? (edited)

kirill.mokevnin [2:29 PM] 
где вы сами разбираетесь, а я вас веду по затыкам

sora [2:29 PM] 
Вот так подключаюсь

kirill.mokevnin [2:29 PM] 
и что там внутри?

sora [2:30 PM] 
пусто в /usr/src/app

kirill.mokevnin [2:30 PM] 
вооот

[2:30] 
как видишь все логично

sora [2:30 PM] 
Угу

kirill.mokevnin [2:30 PM] 
внутри пытается запуститься make test

[2:30] 
а его там нет

sora [2:30 PM] 
да

[2:30] 
Это я понял

kirill.mokevnin [2:30 PM] 
как там оказывается папка?

[2:30] 
ты заметил что твой docker exec этого вообще не делает

[2:30] 
не подключает во внутрь volume

dmitriy.nesvitaylo [2:30 PM] 
супер, новый бесплатный курс по js

kirill.mokevnin [2:30 PM] 
ЭТО НЕ КУРС ПО JS!!ПЫЩ!!11ОДИНАДИН (edited)
1  

[2:31] 
:smile:

dmitriy.nesvitaylo [2:31 PM] 
ааа :simple_smile:

kirill.mokevnin [2:31 PM] 
каждый день про это говорю

[2:31] 
это курс “основы программирования"

[2:31] 
про программирование

dmitriy.nesvitaylo [2:31 PM] 
хорошо, прости Кирилл ..

[2:31] 
:simple_smile:

kirill.mokevnin [2:31 PM] 
да не, я ж шучу)

dmitriy.nesvitaylo [2:32 PM] 
я просто радовался что новый курс бесплатный появился.

chook [2:33 PM] 
joined #hexlet-workshops

dmitriy.nesvitaylo [2:33 PM] 
ругается на import

kirill.mokevnin [2:33 PM] 
ты попробовал сначала разобраться?

[2:33] 
или поругалось и сразу пишешь?

dmitriy.nesvitaylo [2:34 PM] 
сразу пишу, коллега разбираться пытается

kirill.mokevnin [2:34 PM] 
так не делается

dmitriy.nesvitaylo [2:34 PM] 
он запускает через виртуалку

kirill.mokevnin [2:34 PM] 
правильно делать “вот это не работает, я попытался сделать так как указано тут и еще тут, но все равно ошибка, не знаю что дальше делать"

[2:34] 
главное показать то что вы уже пытались сделать

dmitriy.nesvitaylo [2:34 PM] 
ок..

kirill.mokevnin [2:35 PM] 
это вообще по жизни

[2:35] 
помощь и “сделай за меня” это две большие разницы

dmitriy.nesvitaylo [2:35 PM] 
я понимаю.. просто пытается @eye и у него нет времени сюда писать

kirill.mokevnin [2:35 PM] 
а ты почему не пытаешься разобраться вместе с ним?

eye [2:35 PM] 
он пытается

dmitriy.nesvitaylo [2:35 PM] 
думал кто может подскажет из за чего могут быть проблмы.. лално

kirill.mokevnin [2:35 PM] 
окей0

[2:36] 
я еще раз повторю это не правильный подход

[2:36] 
это называется “сделай за меня"

alen [2:40 PM] 
uploaded an image: у меня на этапе make start ошибку выдает 
Add Comment
kirill.mokevnin [2:41 PM] 
покажите где тут ошибка?

sora [2:41 PM] 
У меня не создается exercise_internal и services.conf

[2:41] 
Это может быть проблемой?

alen [2:41 PM] 
uploaded an image: Screen Shot 2016-04-02 at 2.41.30 PM.jpg 
Add Comment
kirill.mokevnin [2:42 PM] 
@alen вам надо прочитать очень внимательно всю мою переписку с @sora

[2:42] 
у вас абсолютно та же история

[2:42] 
@sora они и не должны сами создаваться

[2:42] 
проблемой быть не должно

sora [2:44 PM] 
Тогда ниче не понимаю…..

fatwebdev [2:44 PM] 
make test должен докер запускать?

kirill.mokevnin [2:44 PM] 
@fatwebdev: изучайте исходники docker.mk

[2:44] 
@sora а что у тебя случилось?

obojdi [2:44 PM] 
@kirill.mokevnin: снова ищу пару. `make test` на example_exercise проходит

sora [2:44 PM] 
Пустая папка /usr/src/app (edited)

capatillo [2:45 PM] 
@fatwebdev: а на реакт забили ? что-то там ничего не шевелится давно

eye [2:46 PM] 
запуск теста через babel какой-то менее информативный... видно косяки, невидно прошедших тестов, и нет красоты в виде цветов.. )

fatwebdev [2:46 PM] 
@capatillo: а смысл? если мы с докером не разобрались )

kirill.mokevnin [2:48 PM] 
бабель не причем, там просто не используется тестовый фреймворк

jougene [2:49 PM] 
а на какой стадии в докер.мк коипруются файлы в наш докер контейнер

kirill.mokevnin [2:49 PM] 
make start

[2:50] 
они не копируются

[2:50] 
читай про волюмы

jougene [2:51 PM] 
монтируется

kirill.mokevnin [2:52 PM] 
да

jougene [2:52 PM] 
то есть правильно предположить, что у @sora проблема в работе с docker volume

eye [2:55 PM] 
угу.. mocha - тестовый фреймворк?

kirill.mokevnin [3:03 PM] 
ага

sora [3:04 PM] 
Может есть какая хитрость с докером на маке? С этими волумами?

moofkit [3:04 PM] 
вопросик в основах программирования используем циклы или можно map?

godod [3:04 PM] 
А если на винде при make start просит папку /usr/src/app, которой по сути нет? :simple_smile:

jougene [3:05 PM] 
она в контейнере ж

godod [3:06 PM] 
@jougene:

```docker run -d -t \
        -v C:/Users/Denis/reactjs_photo_challenge/services.conf:/etc/supervisor/conf.d/services.conf \
        -v C:/Users/Denis/reactjs_photo_challenge/exercise/:/usr/src/app \
        -v C:/Users/Denis/reactjs_photo_challenge/exercise_internal:/exercise_internal \
        -p 8000:8000 -p 8080:8080 --name reactjs_photo_challenge_container reactjs_photo_challenge_image
docker: Error response from daemon: Invalid bind mount spec "C:/Users/Denis/reactjs_photo_challenge/exercise/:/usr/src/app": volumeinvalidmode: invalid mode: "/usr/src/app".
```

jougene [3:09 PM] 
а структура директорий правильная?

aleks [3:09 PM] 
floobits нормально работает? У нас перестали вдруг папки создаваться (edited)

[3:09] 
Никто не сталкивался? (edited)

strelov1 [3:10 PM] 
после make test что должно произойти?

jougene [3:12 PM] 
запуск инсрукций из docker.mk

ortex [3:15 PM] 
а почему может внутри контейнера к psql не подключаться, а в тестах ходим в базу и все окей?

kirill.mokevnin [3:17 PM] 
а как вы туда заходите?

ortex [3:17 PM] 
make bash

akasstalkalex [3:18 PM] 
у всех флубитс нормально работает?

sora [3:18 PM] 
Блин. 2 часа не можем докер сделать :disappointed: (edited)

openlibser [3:18 PM] 
Нет...

aleks [3:18 PM] 
@akasstalkalex: у нас нет

akasstalkalex [3:18 PM] 
код невозможно редактировать

sora [3:18 PM] 
У Жени работает у меня нет.

[3:18] 
В чем проблема не понятно.

ortex [3:19 PM] 
может тебе права не дали на редактирование?

[3:19] 
поэтому не работает)

kirill.mokevnin [3:19 PM] 
ты сделал все что я просил?

[3:19] 
разобрался с make start?

sora [3:19 PM] 
Подключился, папка пустая

kirill.mokevnin [3:19 PM] 
как?

sora [3:20 PM] 
make test не запустится без файлов

i_rastypain [3:20 PM] 
@kirill.mokevnin: для sql dql курса сложным будет задание, включающее идею связи "многие-ко-многим"?

sora [3:20 PM] 
docker exec -it programming_basics_bricks-count_challenge_container /bin/bash

kirill.mokevnin [3:20 PM] 
нормальным

aleks [3:20 PM] 
у нас файлы несколько раз уже терялись во флубитсе

[3:20] 
одни эмоции

twilingway [3:21 PM] 
потому что вы их у дру друга перезаписывали без синхронизации

kirill.mokevnin [3:21 PM] 
@sora: какое это имеет отношение к make start?

pgavrilov [3:21 PM] 
make test

[3:21] 
make: Entering directory `/usr/src/app'
make: Nothing to be done for `test'.
make: Leaving directory `/usr/src/app'

[3:21] 
че так

aleks [3:21 PM] 
@twilingway: а почему ошибка может возникать при добавлении папки в воркспейс?

sora [3:21 PM] 
Так make start работает, ошибок нет

kirill.mokevnin [3:22 PM] 
и?

sora [3:22 PM] 
```ip110:programming_basics_bricks-count_challenge timur$ make start

docker run -d -t \
        -v /Volumes/HOME/timur/vagrant/hexlet-workshop/courses/challenge-programming-basics/programming_basics_bricks-count_challenge/services.conf:/etc/supervisor/conf.d/services.conf \
        -v /Volumes/HOME/timur/vagrant/hexlet-workshop/courses/challenge-programming-basics/programming_basics_bricks-count_challenge/exercise/:/usr/src/app \
        -v /Volumes/HOME/timur/vagrant/hexlet-workshop/courses/challenge-programming-basics/programming_basics_bricks-count_challenge/exercise_internal:/exercise_internal \
        -p 8000:8000 -p 8080:8080 --name programming_basics_bricks-count_challenge_container programming_basics_bricks-count_challenge_image
379acb0912d5e4403e578231a93f0432f9533646deadea7cc6c3af63ff248937```

kirill.mokevnin [3:22 PM] 
если внутри пустая папка то значит не все работает

[3:22] 
именно make start подключает файлы

sheregeda [3:23 PM] 
@kirill.mokevnin:  с напарником сделали простое задание по примеру
https://github.com/sheregeda/workshop-hexlet-1

Подскажи, эта заготовка норм? Достаточно ли чтобы make build make start make test проходили успешно? (edited)

kirill.mokevnin [3:23 PM] 
разбирайся в этой команде и делай руками

twilingway [3:23 PM] 
@aleks какая ошибка какой редактор?

aleks [3:23 PM] 
Atom, ошибка EISDIR cannot read

twilingway [3:23 PM] 
убунту?

aleks [3:24 PM] 
aga

twilingway [3:24 PM] 
sudo chown -R your_user:your_user /var/www/html

aleks [3:24 PM] 
фишка в том, что это внезапно перестало работать

twilingway [3:24 PM] 
у самого вчера тоже самое было (edited)

[3:24] 
дай доступ на правку каталога и файлов указав свой путь

aleks [3:25 PM] 
я сделал chmod -R 777 folder_name

[3:25] 
все файлы улетели

twilingway [3:25 PM] 
я другую команду дал :smiley:

aleks [3:26 PM] 
я видел, сейчас попробуем

[3:26] 
всё равно та же ошибка

twilingway [3:26 PM] 
атом перезапусти

[3:27] 
и удали рабучий каталог

[3:27] 
и подключи заново

sora [3:27 PM] 
```ip110:programming_basics_bricks-count_challenge timur$ docker run -d -t -v /Volumes/HOME/timur/vagrant/hexlet-workshop/courses/challenge-programming-basics/programming_basics_bricks-count_challenge/exercise/:/usr/src/app --name programming_basics_bricks-count_challenge_container programming_basics_bricks-count_challenge_image```

[3:27] 
Сделал так руками, папка пустаяя

versusbassz [3:27 PM] 
ориентировать на этот репозиторий? https://github.com/Hexlet/example_exercise (edited)

aleks [3:30 PM] 
@twilingway: такая же ошибка

akasstalkalex [3:31 PM] 
кто сможет подсказать, у меня наверху файла есть
```require 'wrong/assert'
include Wrong::Assert```
но, когда запускаю `ruby solution.rb` он ругается
```in `require': cannot load such file -- wrong/assert (LoadError)```
(edited)

twilingway [3:31 PM] 
@kirill.mokevnin: с напарником сделали простое задание по примеру
https://github.com/sheregeda/workshop-hexlet-1

Подскажи, эта заготовка норм? Достаточно ли чтобы make build make start make test проходили успешно?

v.kolesnikov [3:32 PM] 
как правильно travis подключить?

[3:32] 
нужно запускать там докер или напрямую запускать mocha?

std [3:36 PM] 
В docker.mk `-v $(CURDIR)/exercise/:/usr/src/app`. Где должна находиться папка exercise? Внутри courses/challenge-courseslug/courseslug-<challenge_name>_challenge или снаружи, в корне проекта?

[3:37] 
Я так понял, что эта папка exercise будет внутри докер контейнера как `/usr/srs/app`.

[3:39] 
Вроде понял, лишнюю вложенность папок сделали. Проект и так называется courseslug-<challenge_name>_challenge, а внутри еще папки создали.

bedman [3:46 PM] 
@akasstalkalex а ты в Dockerfile сделал RUN gem install wrong ?

moofkit [3:48 PM] 
мы закончили наше задание https://github.com/moofkit/programming_basics_morse_challenge

kirill.mokevnin [3:48 PM] 
такс у меня заработал интернет, давайте помогу у кого затыки

[3:48] 
@sora ты разобрался?

twilingway [3:49 PM] 
кирилл насс поверь=)

kirill.mokevnin [3:49 PM] 
самое главное понятно ли как работает docker run -it -v <path outside>:<path inside> … ?

twilingway [3:49 PM] 
@kirill.mokevnin: с напарником сделали простое задание по примеру
https://github.com/sheregeda/workshop-hexlet-1

Подскажи, эта заготовка норм? Достаточно ли чтобы make build make start make test проходили успешно?

sora [3:49 PM] 
Увы нет. Точно понял что проблема с правами видимо, когда подключаешь другие директории все ок, видны только папки а файлы нет

kirill.mokevnin [3:49 PM] 
это отправная точка для того чтобы разобраться что не работает

[3:49] 
@twilingway: ну во первых репозиторий назван не правильно

akasstalkalex [3:49 PM] 
@bedman:  не сделал, спасибо

kirill.mokevnin [3:50 PM] 
во вторых у вас Readme почему то не в том регистре

jougene [3:50 PM] 
насчет docker run -v это монтирование файлов их хост машины в докер?

kirill.mokevnin [3:50 PM] 
в программировании точность важная штука, это не русский язык где можно слова в любом порядке ставить

[3:50] 
@jougene: да, вы точно доку прочитали?

twilingway [3:51 PM] 
а все тесты проходим нормально?

kirill.mokevnin [3:51 PM] 
https://docs.docker.com/engine/userguide/containers/dockervolumes/

twilingway [3:51 PM] 
и не поняли куда писать бегин и энд

jougene [3:51 PM] 
https://github.com/jougene/programming_basics_bricks_count_challenge

[3:51] 
правильно оформлено?

kirill.mokevnin [3:52 PM] 
@twilingway: все почти правильно, но не понял зачем тут const actualQuery = db.query(solution);
   const expectedQuery = db.query('select solution() AS name;');

   Promise.all([expectedQuery, actualQuery]).then(([expected, actual]) => {

[3:52] 
Pormise.all

[3:52] 
хотя может я уже подзабыл как мы оформляли

[3:52] 
в целом ок

[3:53] 
@twilingway: ну а как ты думаешь куда надо поставить?

[3:53] 
задача то для пользователя какая?

[3:53] 
написать запрос?

twilingway [3:53 PM] 
не смогли достичь роботоспособности теста ок если запрос возращает больше 1 строки (edited)

kirill.mokevnin [3:53 PM] 
ну вот и надо чтобы на продакшене этот запрос был вырезан и пользователю не показывался

twilingway [3:53 PM] 
Вывести названия департаментов в которых нет ни одного сотрудника.

std [3:53 PM] 
Для js нужно в Makefile упражнения писать что-то типа: `babel-node --presets=es2015 test.js` ? Что-за babel-node, он сам найдется? (edited)

kirill.mokevnin [3:54 PM] 
// BEGIN (write your solution here)

[3:54] 
не надо после бегина ничего добавлять, оно автоматически вставляется

[3:54] 
вы каждый раз думайте о целесообразности, целая куча репозиториев (edited)

[3:54] 
мы же не будем дублировать в каждом репозитории эту надпись

[3:54] 
а если ее надо будет поменять?

[3:55] 
assert.equal(18, solution(0.195, 0.5, 0.5)); - еще я просил прочитать про порядок аргументов

[3:56] 
https://github.com/jougene/programming_basics_bricks_count_challenge/blob/master/Dockerfile

[3:56] 
зачем тут копирование?

[3:56] 
в остальном ок

[3:56] 
@std внутрь javascript image установлено уже куча софта, щас покажу

[3:57] 
https://www.dropbox.com/s/3w761fgnfo6zz23/Screenshot%202016-04-02%2013.56.56.png?dl=0

kirill.mokevnin [3:57 PM] 
 shared an image: Screenshot 2016-04-02 13.56.56.png 
Add Comment
kirill.mokevnin [3:57 PM] 
это все глобально стоит

[3:58] 
Поехали дальше, у кого что еще болит?

sheregeda [3:59 PM] 
@kirill.mokevnin: все равно не поняли про // BEGIN //END
нужно наше решение  вставлять между этими маркерами, которое в файле solution.sql? в нашем проекте ничего не вырезается  и не вставляется между ними.

kirill.mokevnin [3:59 PM] 
естественно у вас ничего не вырезается, потому что это вырезается на продакшене

twilingway [3:59 PM] 
аааа

kirill.mokevnin [3:59 PM] 
в предусловиях к сегодняшнему мероприятию была задача пройти практику на хекслете

[3:59] 
вы это сделали?

sheregeda [3:59 PM] 
конечно

kirill.mokevnin [3:59 PM] 
вы видели что между BEGIN и END пустота и именно туда надо решение писать?

[4:00] 
значит BEGIN и END ставится вокруг того кода, который пользователю не надо показывать

twilingway [4:00 PM] 
тогда как изменить тест если запрос возвращает значения больше 1 строки? если 1 стркоа етст ок если 2 и более то тест фейл (edited)

kirill.mokevnin [4:00 PM] 
именно тот код который пользователь должен написать

sheregeda [4:00 PM] 
отлично, теперь понятно.

kirill.mokevnin [4:00 PM] 
@twilingway: читайте доку по той либе которую вы используете

twilingway [4:00 PM] 
ок

kirill.mokevnin [4:00 PM] 
https://github.com/brianc/node-postgres

[4:00] 
тут все есть

[4:01] 
о, хотя лучше тут https://github.com/vitaly-t/pg-promise

[4:01] 
там же обертка эта используется

sheregeda [4:02 PM] 
такое наименование репы соответствует вашим стандартам?  sql-dql_select_challenge

kirill.mokevnin [4:02 PM] 
все в нижнем регистре

[4:02] 
sql_dql_….

[4:03] 
только имя select плохое, оно ничего не говорит о вашей задаче

[4:03] 
там все задачи на select

[4:04] 
@sora давай с тобой отладим

[4:04] 
я тебе покажу как постепенно двигаясь понять в чем проблема

[4:04] 
следуя простому совету “разберись с make start"

sora [4:04 PM] 
Да, я попробовал поочереди делать команды

[4:04] 
Они отрабатывают

kirill.mokevnin [4:04 PM] 
папка оказывается внутри?

sora [4:04 PM] 
Я взял попробовал примонтировать другую папку

[4:05] 
Выше уровнем

[4:05] 
Она подключилась

kirill.mokevnin [4:05 PM] 
покажи команду которой ты монтируешь туда папку

[4:05] 
ту самую где exercise

sora [4:05 PM] 
docker run -d -t -v /Volumes/HOME/timur/vagrant/hexlet-workshop/:/usr/src/app --name programming_basics_bricks-count_challenge_container programming_basics_bricks-count_challenge_image

kirill.mokevnin [4:05 PM] 
прямо запусти у себя локально и вывод покажи

sora [4:05 PM] 
Это выше уровнем директория

kirill.mokevnin [4:05 PM] 
зачем ты делаешь -d?

[4:06] 
тебе не нужна демонизация

[4:06] 
тебе же внутрь надо попасть

[4:06] 
а это docker run -it -v path:path <imagename> bash

[4:06] 
имя контейнера это опциональная штука, для отладки только лишняя

freepad [4:06 PM] 
Сделали 2 
https://github.com/freepad/php_basics_clock_challenge

kirill.mokevnin [4:07 PM] 
а где Makefile внутри exercise? 0_o

[4:07] 
как у вас все работает?

maximtop [4:08 PM] 
Кирилл а мы вообще правильно сделали, что выбрали Java?

kirill.mokevnin [4:08 PM] 
у нас свобода выбора)

[4:08] 
java задачу тут очень просто сделать

[4:08] 
это обычные чистые функции

maximtop [4:09 PM] 
Ага, очень просто

[4:09] 
cannot resolve symbol pascal

sora [4:09 PM] 
```ip110:programming_basics_bricks-count_challenge timur$ docker run -it -v /Volumes/HOME/timur/projects/hexlet-workshop/courses/challenge-programming-basics/programming_basics_bricks-count_challenge/exercise/:/usr/src/app hexlet/hexlet-javascript bash```

maximtop [4:09 PM] 
в чем может быть проблема?

sora [4:09 PM] 
Директория пуста

kirill.mokevnin [4:10 PM] 
а ls /Volumes/HOME/timur/projects/hexlet-workshop/courses/challenge-programming-basics/programming_basics_bricks-count_challenge/exercise/ ?

[4:10] 
из той же папки

sora [4:10 PM] 
```ip110:programming_basics_bricks-count_challenge timur$ ls /Volumes/HOME/timur/projects/hexlet-workshop/courses/challenge-programming-basics/programming_basics_bricks-count_challenge/exercise/
Makefile    solution.js    test.js```

kirill.mokevnin [4:10 PM] 
docker -v ?

[4:10] 
точнее docker —version?

sora [4:11 PM] 
```ip110:programming_basics_bricks-count_challenge timur$ docker --version
Docker version 1.10.3, build 20f81dd```

[4:11] 
Вчера с сайта ставил

kirill.mokevnin [4:11 PM] 
посмотри что в логах докера

mrtheyann [4:14 PM] 
а как в тестах в руби подключить файл решения?

fox [4:14 PM] 
делаем так require 'exercise/solution.rb'

sheregeda [4:14 PM] 
https://github.com/Hexlet/example_challenge/blob/master/exercise/solution.sql

маркеры для .sql файлов другие? --BEGIN --END ?

sora [4:14 PM] 
Не понимаю, надо его запустить, чтобы логи смотреть, получается?

kirill.mokevnin [4:14 PM] 
маркеры везде начинаются с символов комментария конкретного расширения файла

[4:15] 
он и так запущен

[4:15] 
а как ты вообще логи смотришь любые?

[4:15] 
например у тебя система сбоит, как ты изучаешь ее поведение?

[4:15] 
мы только вчера разговаривали про системы инициализации и централизованное логгирование

sora [4:15 PM] 
```ip110:programming_basics_bricks-count_challenge timur$ docker logs -f hexlet/hexlet-javascript
Error: No such container: hexlet/hexlet-javascript
ip110:programming_basics_bricks-count_challenge timur$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES```

kirill.mokevnin [4:15 PM] 
это никак не связано с логами (edited)

[4:15] 
тебе видимо надо прочитать в вики что такое логгирование

sora [4:16 PM] 
на линуксах все в /var/logs

twilingway [4:16 PM] 
@kirill.mokevnin: Проверь еще раз все ли мы сделали правильно и отпускай нас=)

kirill.mokevnin [4:16 PM] 
тогда я не понял твоего вопроса

[4:16] 
моя просьба была “посмотри логи докера"

[4:16] 
и ты сам отвечаешь “на линуксе все в /var/logs"

[4:16] 
ну да, там и смотри)

openlibser [4:16 PM] 
А если нам в контенере нужны дополнительные файлы, то прописывать копирование в Dockerfile?

sora [4:16 PM] 
В маке не вижу :simple_smile:

kirill.mokevnin [4:16 PM] 
так ты же в вагранте?

sora [4:16 PM] 
Нет, на маке

kirill.mokevnin [4:17 PM] 
но докер у тебя не в маке

[4:17] 
он в виртуалке

[4:17] 
ты через docker-machine запустил?

sora [4:17 PM] 
Да

kirill.mokevnin [4:17 PM] 
значит смотри как подключиться к машине

[4:17] 
через команды docker-machine

[4:17] 
и изучай внутри логи докера

twilingway [4:17 PM] 
https://github.com/sheregeda/sql_dql_select_not_in_challenge

kirill.mokevnin [4:17 PM] 
@openlibser: да

[4:17] 
сек

[4:18] 
все ок не считая того что ваше ридми это как вообще без ридми :wink:

[4:18] 
оформите его красиво, как в текущих наших челенджах

twilingway [4:18 PM] 
Требуется в одной таблице, назовем ее исходной, найти значения, ко!
торых нет в другой таблице, назовем ее целевой. Например, необходи!
мо выяснить, каких отделов (если таковые имеются), представленных
в таблице DEPT, нет в таблице EMP. В примере базы данных в таблице
DEPT есть DEPTNO 40, которого нет в EMP; таким образом, результи!
рующее множество должно быть следующим:

sheregeda [4:19 PM] 
сейчас допишу

fatwebdev [4:19 PM] 
короче не знаю как у вас

twilingway [4:19 PM] 
типа так?

kirill.mokevnin [4:19 PM] 
@sora напоминаю что докер стартует через апстарт, и тебе нужно смотреть куда апстарт кладет логи докера

fatwebdev [4:19 PM] 
но у меня докер не хотел монтировать папку которая была не в user

kirill.mokevnin [4:19 PM] 
кстати да, docker-machine требует определенного размещения папок чтобы работало монтирование

fatwebdev [4:19 PM] 
спустя 3 часа я сделал это

kirill.mokevnin [4:20 PM] 
"/Volumes/HOME/timur/projects/hexlet-workshop/courses/challenge-programming-basics/programming_basics_bricks-count_challenge/exercise/"

fatwebdev [4:20 PM] 
докер увидил мои файлы

kirill.mokevnin [4:20 PM] 
на маке домашняя директория в другом месте находится

[4:20] 
 ``` ~$ pwd
/Users/mokevnin
```
@sora

[4:20] 
вот где на маке домашняя директория

mrtheyann [4:21 PM] 
у нас проблема:
сделали тесты через assert в том же файле, что и решение - solution.rb

пытаемся вынести тесты в отдельный файл test_solution.rb

ловим ошибку при require 'solution.rb'

```root@dda72b4c026a:/usr/src/app# make test
/usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require': cannot load such file -- solution.rb (LoadError)
    from /usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require'
    from test.rb:1:in `<main>'
make: *** [test] Error 1
root@dda72b4c026a:/usr/src/app# make test
/usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require': cannot load such file -- exercise/solution.rb (LoadError)
    from /usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require'
    from test.rb:1:in `<main>'
make: *** [test] Error 1
root@dda72b4c026a:/usr/src/app# make test
/usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require': cannot load such file -- ./exercise/solution.rb (LoadError)
    from /usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require'
    from test.rb:1:in `<main>'
make: *** [test] Error 1
root@dda72b4c026a:/usr/src/app# make test
/usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require': cannot load such file -- exercise/solution.rb (LoadError)
    from /usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require'
    from test.rb:1:in `<main>'
make: *** [test] Error 1
 ```

sora [4:21 PM] 
У меня на другом диске папка домашняя

[4:21] 
Диск HOME

mrtheyann [4:21 PM] 
не подгружает решение

kirill.mokevnin [4:21 PM] 
@mrtheyann: он пишет ` cannot load such file -- exercise/solution.rb `

[4:21] 
вы зашли туда ручками? убедились что есть такой файл в такой папке?

[4:21] 
make attach?

sora [4:22 PM] 
```ip110:~ timur$ pwd
/Volumes/HOME/timur
ip110:~ timur$```
(edited)

kirill.mokevnin [4:22 PM] 
на самом деле ваш вопрос с руби вообще не связан, он связан с тем что вы так и не разобрались с папками и путями

mrtheyann [4:22 PM] 
мы пробовали и так и так, solution.rb лежит

kirill.mokevnin [4:22 PM] 
вам надо просто поизучать полазить

[4:22] 
solution.rb где лежит относительно test.rb?

fox [4:22 PM] 
рядом

kirill.mokevnin [4:23 PM] 
ребят ну вы чо, это ведь просто знание операционки

[4:23] 
ну а вы пытаетесь подгрузить `exercise/solutioin`

fox [4:23 PM] 
так я ввожу ls

kirill.mokevnin [4:23 PM] 
он лежит рядом

fox [4:23 PM] 
рядом лежит

kirill.mokevnin [4:23 PM] 
у вас нет там такой папки

mrtheyann [4:23 PM] 
это просто не тот лог

[4:23] 
я переслал

[4:23] 
мы пробовали и с exercise и без

kirill.mokevnin [4:23 PM] 
да дело не в логе

[4:23] 
вы перестаньте в магию верить

[4:23] 
у вас файлы рядом лежать

fox [4:24 PM] 
root@dda72b4c026a:/usr/src/app# ls
Makefile  solution.rb  test.rb

kirill.mokevnin [4:24 PM] 
это однозначно говорит о том что такой способ включения require ‘exercise/solution.rb’  не может заработать физически

[4:24] 
никогда ни в одном языке

fox [4:24 PM] 
root@dda72b4c026a:/usr/src/app# make test
/usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require': cannot load such file -- solution.rb (LoadError)
    from /usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require'
    from test.rb:1:in `<main>'

kirill.mokevnin [4:24 PM] 
ну потому что это в другом совершенно проблема

[4:24] 
в том “как работает require"

[4:25] 
а не в том что вы указываете не тот путь

[4:25] 
вы знаете как работают require в любом языке программирования?

[4:25] 
на что они опираются?

[4:25] 
вы смотрели наш вебинар “экосистемы языков программирования” ?

fox [4:25 PM] 
я не смотрел

sora [4:25 PM] 
Епа папа… Все заработало :disappointed:

[4:26] 
Переместил в /Users

fatwebdev [4:26 PM] 
@sora: на шаг ближе !

fox [4:26 PM] 
ну require вроде из текуще й папки включает?

jougene [4:26 PM] 
ппц

[4:26] 
3 часа

[4:26] 
на перемещение папки

kirill.mokevnin [4:26 PM] 
а нужно было просто читать документацию

jougene [4:26 PM] 
ага ...

[4:26] 
там про это есть

kirill.mokevnin [4:26 PM] 
и это то что последние три дня я вам говорю

[4:27] 
понимаете теперь что значит junior?

jougene [4:27 PM] 
какой то барьер между нвичками и документацией у нас

kirill.mokevnin [4:27 PM] 
junior верит в магию и не читает/слушает

[4:27] 
это всегда так и это главная проблема

[4:27] 
@fox: нет, с чего ты решил что это так должно быть?) (edited)

[4:28] 
включение файлов в ЛЮБОМ языке программирование основано на специальной переменной которая называется что-то PATH

[4:28] 
еще ее называют “class path, require path” и как только не называют

fox [4:28 PM] 
читаем документацию)

kirill.mokevnin [4:28 PM] 
и если она не включает текущего пути туда, то у вас не будет происходит загрузки из текущей папки

[4:29] 
повторюсь что так работают все языки

ortex [4:29 PM] 
сделали: https://github.com/ortex/hexlet-workshop/tree/master/courses/challenge-courseslug/courseslug-ngtu_first_challenge

kirill.mokevnin [4:29 PM] 
надеюсь после сегодняшнего воркшопа вы лучше понимаете разницу между быть разработчиком и быть <язык>-разработчиком :wink:

[4:29] 
посмотрите вебинары плс

mrtheyann [4:29 PM] 
решили, спасибо

kirill.mokevnin [4:30 PM] 
и как оно заработало?

mrtheyann [4:30 PM] 
надо просто было чтобы пнули

fox [4:30 PM] 
require_relative

kirill.mokevnin [4:30 PM] 
ура!

[4:30] 
кто ее тупит? давайте направлю

fatwebdev [4:31 PM] 
ага разница в том что разработчик умеет в докер а язык-разработчик не умеет?

ortex [4:31 PM] 
@kirill.mokevnin: посмотришь результат?)

kirill.mokevnin [4:31 PM] 
разработчик понимает как принципиально включаются файлы в языках программирования

dmitriy.nesvitaylo [4:31 PM] 
работу закончили, когда будем ревью проводить?

kirill.mokevnin [4:32 PM] 
показывай

ortex [4:32 PM] 
https://github.com/ortex/hexlet-workshop/tree/master/courses/challenge-courseslug/courseslug-ngtu_first_challenge

kirill.mokevnin [4:32 PM] 
courseslug-ngtu_first_challenge

[4:32] 
courseslug это не название такое) это означает что там должен быть слаг курса

eye [4:32 PM] 
https://github.com/maoeye18/programming_basics_happy_numbers_challenge (edited)

kirill.mokevnin [4:32 PM] 
ребят, просьба друг друга тоже по ревьювить кто уже сделал

[4:33] 
не успеваю за всем следить

jougene [4:33 PM] 
начинаем парное программирование

[4:33] 
вначале тест простенький пишется

kirill.mokevnin [4:33 PM] 
кто честно пробовал делать по тдд и через парное?

sashashakun [4:33 PM] 
мы

kirill.mokevnin [4:33 PM] 
и прочувствовал?

sashashakun [4:33 PM] 
правда надо сказать что мы ошиблись в другом, сначала пошли код писать, а с докером не разобрались( (edited)
1  

mifreal [4:34 PM] 
@kirill.mokevnin Мы сейчас в самом процессе. Правда, докер не пошёл, так что floobits и скайп наше всё.

sashashakun [4:35 PM] 
А так сделали так:
1. простой тест
2.просто код
3.тест задачки
4.решение задачки

kirill.mokevnin [4:35 PM] 
https://github.com/ortex/hexlet-workshop/blob/master/courses/challenge-courseslug/courseslug-ngtu_first_challenge/exercise/test.js

`const fs = require('fs');` это не импорты

[4:35] 
https://github.com/ortex/hexlet-workshop я вообще не понял что тут за структура папок, посмотрите на те репозитории которые сделаны правильно

sashashakun [4:36 PM] 
По поводу прочувствования я думаю надо все таки сидеть рядом чтобы такое чувствовать, и иметь схожий уровень, меня все время тянуло подсказывать чего куда и как

kirill.mokevnin [4:36 PM] 
https://github.com/sheregeda/sql_dql_select_not_in_challenge/blob/master/exercise/test.js тоже самое, нет импортов

[4:37] 
@mifreal: а как вы тогда тесты запускаете если докер не пошел?

sheregeda [4:37 PM] 
@kirill.mokevnin: можешь примерно описать что мы должны были почувствовать в парном программировании? )

[4:37] 
ну ошибки находились быстрее.

[4:37] 
синтаксические

kirill.mokevnin [4:37 PM] 
1) концентрация 2) скорость дебага 3) шаринг знаний 4) скорость разработки 5) качество кода (edited)

mifreal [4:37 PM] 
@kirill.mokevnin babel-node --presets=es2015 test.js

sheregeda [4:37 PM] 
только 2, наверное

kirill.mokevnin [4:38 PM] 
это в идеале, а так конечно я не знаю что вы делали на самом деле и соблюдали ли процесс

maximtop [4:38 PM] 
У нас шаринг получился только в направлении sashashakun -> maximtop)))

kirill.mokevnin [4:38 PM] 
плюс все удаленно, поэтому да, у каждого что то свое, возможно кто-то вообще ничего не поучствовал

[4:38] 
сегодняшний воркшоп это дикий эксперимент

[4:38] 
@maximtop: ну это уже круто

sashashakun [4:38 PM] 
да, еще я хотел вообще голосом общаться, но к сожалению нет возможности

kirill.mokevnin [4:38 PM] 
кхм

maximtop [4:39 PM] 
да, за это саше большое спасибо)

kirill.mokevnin [4:39 PM] 
то есть парно программировали без созвона? :smile:

sashashakun [4:39 PM] 
¯\_(ツ)_/¯

[4:39] 
я быстро печатаю)

kirill.mokevnin [4:39 PM] 
ну тогда вы этого н еделали

[4:39] 
не, совсем другая история

[4:39] 
окей, в следующий раз я напишу инструкцию о том как парно писать код

sashashakun [4:40 PM] 
здорово

kirill.mokevnin [4:40 PM] 
@mifreal: зря, самая главная идея воркшопа была как раз с докером разобраться

[4:40] 
а само задание это уже в дополнение

mrtheyann [4:40 PM] 
мы вроде парно работали, но чёткого разделения времени не было

versusbassz [4:40 PM] 
мы teamviewer всё делаем огонь тема

mrtheyann [4:40 PM] 
то есть вот такого чтобы 30 МИНУТ ПРОШЛО, ТВОЯ ОЧЕРЕДЬ

versusbassz [4:40 PM] 
сидите там в своём floobits :simple_smile:

kirill.mokevnin [4:41 PM] 
а что с tdd? кто нибудь ощутил пользу? или снял барьер, что не страшно это

sashashakun [4:41 PM] 
я и так пишу через tdd

versusbassz [4:41 PM] 
tdd над одной функцией php :simple_smile:

kirill.mokevnin [4:41 PM] 
а то всегда есть психологический барьер начать: “я не понимаю как писать тесты до кода"

godod [4:41 PM] 
Это не страшно, но иногда бесполезно)

sashashakun [4:41 PM] 
вебинаров насмотрелся)

eye [4:41 PM] 
тимвьювер да, неплох для этого :simple_smile: флубитс единственное чем удобнее - можно другим пошарить.

kirill.mokevnin [4:41 PM] 
а это не важно над сколькими, проблема в том что у людей просто мозг отказывается думать в таком направлении

sashashakun [4:42 PM] 
Я тоже так думал, но это супер удобно, особенно если лезут баги, пишешь тест и вопрос закрыт

[4:42] 
Раньше был страх деплоить, как бы чего не вышло теперь могу хоть по 5 раз на дню (edited)

fox [4:43 PM] 
закончили https://github.com/ctrl-break/ruby_basics_postman_challenge

kirill.mokevnin [4:43 PM] 
просьба левые файлы убрать

mrtheyann [4:43 PM] 
так, сейчас readme подправлю

kirill.mokevnin [4:44 PM] 
форматирование не правильное в https://github.com/ctrl-break/ruby_basics_postman_challenge/blob/master/exercise/solution.rb

[4:44] 
вы рубокоп натравливали на ваши файлы?

[4:44] 
https://github.com/ctrl-break/ruby_basics_postman_challenge/blob/master/exercise/test.rb нужно использовать wrong

[4:44] 
https://github.com/sconover/wrong

fox [4:44 PM] 
у нас так сначала было) мы решили minitest сделать

mrtheyann [4:45 PM] 
:laughing:

kirill.mokevnin [4:45 PM] 
они друг другу не противоречат

[4:45] 
minitest это фреймворк wrong то ассерты

[4:45] 
в js тоже самое

[4:45] 
chai ассерты, mocha фреймворк

bcegoqpehu [4:45 PM] 
что нужно сделать, чтобы import fs from 'fs'; заработал? ) (edited)

sheregeda [4:45 PM] 
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459593385003391

const assert = require('assert');
заменить на  
import assert from 'assert';
?

eye [4:45 PM] 
ребят, есть кто свободен? нас с dmitriy.nesvitaylo поревьювить? )

kirill.mokevnin [4:45 PM] 
@bcegoqpehu: запустить ту практику которую я всем говорю брать как пример по js и посмотреть как там устроено?

[4:46] 
в основах программирования

sheregeda [4:46 PM] 
знаю как импорты работают в питоне. но тут каша какая то..

mrtheyann [4:47 PM] 
@kirill.mokevnin:  то есть убрать test_solution и вернуть ассерты в solution с wrong?

kirill.mokevnin [4:47 PM] 
просто убрать assert_equal и вставить туда wrong assert

[4:47] 
не надо minitest убирать

bedman [4:47 PM] 
чето мне кажется все не так https://github.com/Nuzhdov/ruby_task_challenge

mrtheyann [4:47 PM] 
ясно

openlibser [4:47 PM] 
Если я делаю make start, то контейнер должен запускаться и висеть в процессах докера? (edited)

kirill.mokevnin [4:48 PM] 
да

sheregeda [4:48 PM] 
открыл первый урок по sql-dpl там тоже в test.js
const fs = require('fs');
const assert = require('assert');
const pgp = require('pg-promise')(/*options*/);

об этом замечание?

kirill.mokevnin [4:48 PM] 
да, там тоже

goplon [4:48 PM] 
@kirill.mokevnin: пишем задачу все нормально?

kirill.mokevnin [4:48 PM] 
https://github.com/Nuzhdov/ruby_task_challenge тут все не так, вы знаете где эталон

openlibser [4:48 PM] 
А если он не запускается, ну точнее в активных не висит...

kirill.mokevnin [4:49 PM] 
ваша структура должна ПОЛНОСТЬЮ повторять эталонную структуру

[4:49] 
https://github.com/Hexlet/example_challenge

[4:49] 
@openlibser: смотри docker ps -a

[4:49] 
и там будет этот процесс

[4:49] 
смотри с какой ошибкой он завершился

[4:49] 
делай docker log <container id>

[4:49] 
и читай почему он упал

[4:50] 
кто нибудь делал top внутри контейнера?

[4:50] 
видели что он живет в своем собственном мире?

godod [4:51 PM] 
У меня как была проблема с /usr/src/app так и осталась. У напарника все запускается

kritik94 [4:51 PM] 
а во сколько окончание всего мероприятия?

kirill.mokevnin [4:51 PM] 
при этом если вы снаружи сделаете  ps auxf

[4:51] 
то увидите этот топ внутри

godod [4:51 PM] 
на винде

bcegoqpehu [4:53 PM] 
а для sql-dql тоже нужно babel-node юзать и в тесте импорты использовать?

kirill.mokevnin [4:53 PM] 
дело не в том какой курс

[4:53] 
а в том что есть правило: только es6 (edited)

bcegoqpehu [4:53 PM] 
а) ок)

kirill.mokevnin [4:53 PM] 
@godod выше долго и упорно разбирались с @sora и выяснилось что он не туда положил репозиторий

[4:54] 
docker-machine монтирует волюмы только если репозиторий лежит где то внутри домашней директории пользователя

capatillo [4:54 PM] 
воркшоп по настройке докера прошел сегодня с переменным успехом :simple_smile:

freepad [4:54 PM] 
Крутой воршоп, пощупал руками докер (как настроить под себя пока не понял), попробывал TDD и парное программирование. Теперь начну использовать TDD, немного понял как это делается)
Спасибо!

kritik94 [4:55 PM] 
@kirill.mokevnin: когда на кодревью можно сдаваться?:grinning:

godod [4:55 PM] 
@kirill.mokevnin: В том то и дело, что папка лежит в корне юзера

kirill.mokevnin [4:55 PM] 
прямо сейчас и тут

[4:55] 
@godod тогда давай попробуем разобраться

versusbassz [4:55 PM] 
@kirill.mokevnin: напиши структуру пути до упражнения пожалуйста

[4:55] 
или в gist добавь

greencode [4:56 PM] 
ревью тут останется или будет пул реквестом? Хочется потом ревью у всех просмотреть

versusbassz [4:56 PM] 
я не могу найти в этой горе текста уже ничео :disappointed:

borisk [4:56 PM] 
joined #hexlet-workshops

kirill.mokevnin [4:56 PM] 
https://www.dropbox.com/s/f3aqwabbdbojhu6/Screenshot%202016-04-02%2014.56.27.png?dl=0

godod [4:56 PM] 
@kirill.mokevnin: При попытке сделать make start (build отрабатывает) он ругается на монтирование (voluminvalidmode: invalid mode "<разные_пути>")

kirill.mokevnin [4:57 PM] 
покажи как конкретно ругается

[4:57] 
щас будем вместе гуглить

[4:57] 
кто хотел показать репу? давайте сюда

godod [4:57 PM] 
@kirill.mokevnin:

```docker run -d -t \
        -v C:/Users/Denis/reactjs_photo_challenge/courses/challenge-reactjs/example_challenge/services.conf:/etc/supervisor/conf.d/services.conf \
        -v C:/Users/Denis/reactjs_photo_challenge/courses/challenge-reactjs/example_challenge/exercise/:/usr/src/app \
        -v C:/Users/Denis/reactjs_photo_challenge/courses/challenge-reactjs/example_challenge/exercise_internal:/exercise_internal \
        -p 8000:8000 -p 8080:8080 --name example_challenge_container example_challenge_image
docker: Error response from daemon: Invalid bind mount spec "C:/Users/Denis/reactjs_photo_challenge/courses/challenge-reactjs/example_challenge/services.conf:/etc/supervisor/conf.d/services.conf": volumeinvalidmode: invalid mode: "/etc/supervisor/conf.d/services.conf".
See 'docker run --help'.
../../../docker.mk:38: recipe for target 'start' failed
make: *** [start] Error 125
```

kirill.mokevnin [4:57 PM] 
Invalid bind mount spec "C:/Users/Denis/reactjs_photo_challenge/courses/challenge-reactjs/example_challenge/services.conf:/etc/supervisor/conf.d/services.conf": volumeinvalidmode: invalid mode: "/etc/supervisor/conf.d/services.conf".

bedman [4:57 PM] 
https://github.com/Nuzhdov/ruby_task_challenge

kirill.mokevnin [4:58 PM] 
идешь в гугл и вбиваешь: "Invalid bind mount spec  volumeinvalidmode: invalid mode: "

greencode [4:58 PM] 
:warning: народ, залейте потом в свои репы ревью, чтобы пробежаться по ним

kirill.mokevnin [4:58 PM] 
ну а в целом если внимательно посмотреть, то видно что у тебя этого файлика нет

[4:58] 
а он есть в том самом эталонном репозитории структуру которого надо повторить

[4:59] 
C:/Users/Denis/reactjs_photo_challenge/courses/challenge-

[4:59] 
вот это тоже крайне странно

godod [4:59 PM] 
```On Windows, mount directories using:

docker run -v /c/Users/[path]:/[container path] ...`
```

kirill.mokevnin [5:00 PM] 
путь должен быть таким Denis/hexlet-exercise-kit/courses/….

[5:00] 
во видишь, загуглил и нашел

[5:00] 
у тебя проблема в том что make разворачивает currdir в c://

[5:00] 
вероятно тебе надо через бабун запускать все это

[5:00] 
кто на винде работает, подскажите человеку

godod [5:01 PM] 
Кто подскажет про "бабун"?

kirill.mokevnin [5:01 PM] 
http://babun.github.io/ документация :wink:

ryspek [5:01 PM] 
added a PHP snippet 
dev@dev-X501A1:~/hexlet/workshop-js/hexlet-exercise-kit/courses/programming-basics/hexlet-workshop-js$ sudo make test
[sudo] password for dev: 
docker exec -it hexlet-workshop-js_container /bin/bash -c 'sudo -E PATH=$PATH HOME='/tmp' -u nobody make test -C /usr/src/app'
make: Entering directory `/usr/src/app'
make: Nothing to be done for `test'.
Add Comment Click to expand inline 7 lines
kirill.mokevnin [5:02 PM] 
ага, учимся гуглить: "make: Nothing to be done for "

ryspek [5:02 PM] 
с путями ошиблись?

kirill.mokevnin [5:02 PM] 
хотя можно просто перевести

ryspek [5:02 PM] 
он не видит фаилы

kirill.mokevnin [5:02 PM] 
он все прекрасно видит

[5:02] 
загугли пожалуйста

[5:02] 
а то щас опять предрассудки будут тормозить процесс

eye [5:03 PM] 
вот среди всей этой мешанины новых слов очень сложно увидеть те, которые отвечают за сабж проблемы. )
1  

[5:04] 
и в этом вся сложность чтения ошибок и прочих помогающих сообщений

kirill.mokevnin [5:04 PM] 
этому и учимся да

ryspek [5:04 PM] 
проблема в стандартах написания кода вроде табы вместо пробелов и наоборот

kirill.mokevnin [5:04 PM] 
главное не то что вы  с первого раза понимаете куда смотреть, а то что правильно реагируете на мои мессаджи

[5:05] 
в мейке только таб в начале да

[5:05] 
по идее редактор должен сразу ругаться если не так

godod [5:06 PM] 
Все запустилось.

[5:07] 
Вот код для запуска:

```docker run -d -t -v /c/Users/Denis/reactjs_photo_challenge/courses/challenge-reactjs/example_challenge/services.conf:
/etc/supervisor/conf.d/services.conf -v /c/Users/Denis/reactjs_photo_challenge/courses/challenge-reactjs/example_challe
nge/exercise/:/usr/src/app  -v /c/Users/Denis/reactjs_photo_challenge/courses/challenge-reactjs/example_challenge/exerc
ise_internal:/exercise_internal -p 8000:8000 -p 8080:8080 --name example_challenge_container example_challenge_image
```

[5:07] 
Т.е. не C:/Users, надо писать /c/Users

sashashakun [5:07 PM] 
выглядит довольно очевидно:thinking_face:

[5:07] 
шутка, если что

openlibser [5:08 PM] 
У меня после игрищ с вашим мейком вообще все контейнеры пропали из докера, это нормально?) (edited)

eye [5:08 PM] 
похоже мы тут все подустали ) бедный Кирилл

kirill.mokevnin [5:08 PM] 
на следующей неделе ваши решения в прод пойдут

kritik94 [5:12 PM] 
наш с @jllfsh челендж заводится и даже летает, но по самому коду явно есть недочёты (edited)

abbath [5:15 PM] 
joined #hexlet-workshops

kirill.mokevnin [5:17 PM] 
все закончили?

sashashakun [5:17 PM] 
Нет

kirill.mokevnin [5:18 PM] 
не забудьте в таблице обновить и добавить репозитории

kritik94 [5:18 PM] 
да

versusbassz [5:18 PM] 
@kirill.mokevnin: 
courses/challenge-php-basics/php_basics_the_big_divide_challenge
так верно?

std [5:19 PM] 
Немного не успели, сегодня завтра планируем доделать.

kirill.mokevnin [5:19 PM] 
верно

i_rastypain [5:20 PM] 
мы с @macoso вроде запилили https://github.com/irastypain/sql_dql_best_student_challenge

anatol_s [5:20 PM] 
Я с @verde запилили 2 задачки. https://github.com/anatol-s/javascript_pells_equasion_challenge

kirill.mokevnin [5:21 PM] 
macoso как поучаствовал?

i_rastypain [5:21 PM] 
с базами разбирался с самой задачей. я крутил с докерами. теперь я ему всё объясню подробно, как и что. и он тоже сам всё проделает

[5:21] 
ибо мы потратили кучу времени на настройку.

kritik94 [5:22 PM] 
@kirill.mokevnin: а можно права на редактирования гугл дока получить? email: niktyper13@gmail.com

strelov1 [5:22 PM] 
А что такое * Kind ?

kirill.mokevnin [5:22 PM] 
да, настройка незнакомого окружения это лакмусовая бумажка)

i_rastypain [5:23 PM] 
если бы мы вчера настроились, то думаю всё вместе опробовать сумели

macoso [5:23 PM] 
Я только седня в 9 по МСК узнал что смогу учавствовать

[5:23] 
ибо урок один отменили

kirill.mokevnin [5:24 PM] 
да это круто что получилось

sora [5:24 PM] 
Мы еще пишем чутка.

i_rastypain [5:24 PM] 
ещё нам подфортило, мы тесты не писали. были уже готовые (edited)

kirill.mokevnin [5:24 PM] 
@kritik94: дал права

[5:24] 
@strelov1: не понял вопрос

strelov1 [5:25 PM] 
https://gyazo.com/1c1cd46cb143befa524a2b472c846315

[5:25] 
Или я не то делаю?

kirill.mokevnin [5:25 PM] 
туда их добавлять не надо

[5:25] 
это я уже сам буду

[5:25] 
kind вычисляется на основе окончания имени репозитория

[5:25] 
_exercise

[5:25] 
_challenge

[5:28] 
Поделитесь еще своими открытиями/впечатлениями

[5:28] 
многое происходило за кулисами, не понятно что вы там еще раскопали

[5:29] 
может кто руби полюбил :smile:

[5:29] 
и возненавидел js

moofkit [5:29 PM] 
для моего новичка все было в новинку) впечатлился он тестами особенно

[5:29] 
сказал крутая штука

macoso [5:29 PM] 
я так и не понял зачем docker

kirill.mokevnin [5:30 PM] 
“не настраивал докер, жизни не видел”

[5:30] 
можно теперь так говорить

[5:30] 
и наколку сделать

i_rastypain [5:30 PM] 
@macoso сейчас всё поймёшь :wink:

macoso [5:30 PM] 
)

moofkit [5:30 PM] 
а еще мы сначала сделали реализацию с императивным подходом. а потом отрефакторили в функциональном и он согласился что так намного лучше

kirill.mokevnin [5:31 PM] 
о тут пролетал вопрос насчет можно ли в основах программирования использовать map

moofkit [5:31 PM] 
это я был

kirill.mokevnin [5:31 PM] 
для продакшена нельзя

[5:31] 
там не будет это проходится

[5:31] 
функциональное решение можно (через рекурсию), но без функций высшего порядка

moofkit [5:31 PM] 
я к середине где -то понял что задачу взял немного труднее, чем курс (edited)

sashashakun [5:32 PM] 
Ну, честно говоря, у нас ничего не получилось. Задача есть, алгоритм реализован(правда учитывая мои познания джавы, на это страшно смотреть), тест есть (ну это очень условно можно назвать тестом, такой самописный ассерт), докер вообще не трогали, видимо я не тем местом читал описание и начал решать работу не с той стороны. Какой то смысл из быстро бежавшего чатика и длинных печатавшихся сюда выводов консоли я не уловил.  И как уж все это связано с изначальной инструкцией https://github.com/Hexlet/docs/blob/master/create-lesson.md я не понимаю. Рассказал чуть maximtop про тесты и джаву, гитхаб, что то еще по мелочи в меру своих сил. Как-то так, надо чуть выдохнуть и доделать все таки. (edited)

sheregeda [5:33 PM] 
тяжело дался docker.mk. не все понял из него.

krigar1184 [5:33 PM] 
Мы четыре часа возились с докером, кодить начали в 13.50)

kirill.mokevnin [5:34 PM] 
@sashashakun: не трогали потому что make сразу завелся или вы в обход решили?

sashashakun [5:34 PM] 
Да, и еще floobits произвел неоднозначное впечатление. По-моему проще просто каждые полчаса пушить
2 1  

kirill.mokevnin [5:34 PM] 
ага, значит просто шаринг экрана был бы лучше

[5:34] 
да уж, куча выводов конечно

i_rastypain [5:34 PM] 
да, шаринг в этом случае лучше

moofkit [5:34 PM] 
ну мне понравлось через флубитс. мы прям как будто за одним компом сидели (edited)

akasstalkalex [5:35 PM] 
когда флубитс перестал гнать, все стало хорошо (edited)

i_rastypain [5:35 PM] 
ха, у меня был косяк "шеф, всё пропало". а в гит ничего не коммитил :smiley:

openlibser [5:38 PM] 
Флубитс - фигня какая-то. Я так и не понял его систему синхронизации. То локальные файлы не обновляются, хотя в веб интерефейсе показывает что они изменены, то не добвляются директории и сыплет ошибками.

v.kolesnikov [5:38 PM] 
мы через tmate работали c @nitive https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459596855003619

openlibser [5:38 PM] 
Ей богу проще како-нить тим вьювер запустить.

jougene [5:38 PM] 
в курсе основы программирования будет прохождение циклов?

kirill.mokevnin [5:38 PM] 
да

[5:38] 
но не будет объектов

jougene [5:38 PM] 
https://github.com/jougene/programming_basics_fibonacci_challenge

kirill.mokevnin [5:39 PM] 
только числа строки

jougene [5:39 PM] 
перенесли с php

kirill.mokevnin [5:39 PM] 
фибоначи у нас там прямо в уроках :wink:

jougene [5:39 PM] 
парно попрограммировали

[5:39] 
да это просто для примера

kirill.mokevnin [5:39 PM] 
а ок

[5:39] 
и как?

jougene [5:39 PM] 
30 минут

[5:39] 
со всем настроенным

[5:39] 
вначале простой тест

sashashakun [5:39 PM] 
@kirill.mokevnin: прости, я не очень понимаю о чем ты. У меня есть pascalTriangle.java и pascalTriangleTest.java, я могу сделать
```javac pascalTriangleTest.java
java pascalTriangleTest
```
и получить вывод об успешном или не успешном прохождении теста.
Я рассуждал так что центральным местом мероприятия является решение задачи, а не докер, и шел от этого. Так как в докере я не бум бум, я планировал сделать задачку и тест, получить команды для запуска оных, а потом связать это с докером и Makefile. Скажем make build это javac trianglePascalTest.java, а make test это java trianglePascalTest, вроде того.

jougene [5:40 PM] 
я не знаю точно как делать все через тесты

[5:40] 
но вначале получается так что ты пишешь тест

[5:40] 
и программу под этот тест подгоняешь

[5:40] 
чтобы проверить а работают ли вообще тесты

sashashakun [5:40 PM] 
@v.kolesnikov:
>мы через tmate работали c
Расскажи мне как это подключить к продуктам jetbrains?

v.kolesnikov [5:41 PM] 
проще простого!

bedman [5:41 PM] 
intellij + floobits plugin отлично работают

sheregeda [5:41 PM] 
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459596164003573
можешь раскрыть эту тему?)
это если человек ведет себя с рабочим окружение как обезьяна с гранатой, то на нем можно ставить крест?
не вопрос ли это опыта и набитых шишок? ну уничтожит окружение пару раз, научится  как не надо делать.

kirill.mokevnin [5:41 PM] 
лакмусовая бумажка по текущему уровню

[5:41] 
способность ориентироваться в незнакомой среде обнажает ваши реальные скилы

v.kolesnikov [5:41 PM] 
`sudo rm -rf /opt/jetbrains && sudo apt-get install tmux vim tmate` :wink:

kritik94 [5:41 PM] 
тоже двоякое чувство, с одной стороны всё понравилось и парное программирование, и решение задачи через тесты (хотя кажись тесты не так часто писали), и с гитом экстренно познакомился на практике. Но в чате были видны проблемы в основном с докером, а именно его трогали очень мало. Может из-за хитрости, что в Dokerfile просто написали "FROM hexlet/hexlet-php", а не работали с базовым, где скорее всего пришлось ещё и в образе копошиться. В общем положительные впечатления. :smiley:

ryspek [5:41 PM] 
не могу понять в чём причина. в директориях ошибся здесь? make: Nothing to be done for `test'.

sashashakun [5:42 PM] 
@v.kolesnikov: :sweat_smile:

kirill.mokevnin [5:42 PM] 
где уже не сработают наработанные схемы

[5:42] 
поэтому оно очень хорошо показывает где вы сейчас находитесь в иерархии “мой левел как разработчика"

jougene [5:42 PM] 
и какой вывод можно сделать то?

kirill.mokevnin [5:42 PM] 
выводы вы сами можете сделать

jougene [5:42 PM] 
кстати в качестве отзыва - все очень понравилось

sashashakun [5:43 PM] 
@nitive: ты вимер или тебя перетянули?)

kirill.mokevnin [5:43 PM] 
где у вас косяки, почему эти косяки

[5:43] 
из за чего косяки

jougene [5:43 PM] 
из-за того что мы не слушаем

sheregeda [5:43 PM] 
но все таки это опыт который можно заработать, повысить свой левел)

jougene [5:43 PM] 
и не следуем советам почитать документацию

sashashakun [5:43 PM] 
Да, выводе неутешительные

kirill.mokevnin [5:43 PM] 
ну как минимум вы не пытаетесь разобраться в сути

jougene [5:43 PM] 
из-за этого тратим 3 часа

kirill.mokevnin [5:43 PM] 
“у меня не работает” вот примерно что я слышал все время

jougene [5:43 PM] 
вместо получаса чтения оф. документации

mifreal [5:43 PM] 
Видно? https://floobits.com/Hexlet_Workshop/Challenge/file/solution.js

kirill.mokevnin [5:43 PM] 
это так говорят пользователи у которых винда слетает

jougene [5:44 PM] 
если не пашет, пытаться наверное делать вручную, и разбивая на как можно меньшие и наиболее очевидные шаги

sheregeda [5:44 PM] 
ок, я понял.

jougene [5:44 PM] 
и сужать проблему до ее корня

kirill.mokevnin [5:44 PM] 
вам надо учиться отладке

[5:45] 
учиться быстро понимать как локализовать виноватого

[5:45] 
выискивать суть среди массива информации

[5:45] 
главное что если у вас сейчас это плохо получается это не означает что на вас крест), просто говорит о текущем уровне

[5:45] 
что еще есть много чего подкачать

sora [5:45 PM] 
Самое интересное, я видел в гугле, что нужна папка Users, но я был уверен, что суть в том, чтобы было в домашней папке, а оказывается нажна была именно в /Users/timur, а у меня она перенесена на другой диск, вот и проблема….

kirill.mokevnin [5:46 PM] 
1)  новички верят в магию 2) опираются на предрасудки вместо фактов 3) считают что есть неоспоримые вещи 4) не читают документацию и ошибки которые дает им система 5) не понимают как гуглить ошибки (edited)

v.kolesnikov [5:47 PM] 
чат читать нереально весь, я не понял как оно вообще в целом прошло? мы просто фигачили с самого утра в удвольствие, общались. пока 1 членндж простой сделали - разобрались что как, теперь второй делаем не спеша. а как у вас?

sashashakun [5:47 PM] 
Ну так у вас была единственная пара опытных)

kirill.mokevnin [5:47 PM] 
еще я надеюсь что все поняли смысл мейков

agaspher [5:47 PM] 
в общем было очень интересно, много чего прочитано и еще много чего надо прочитать))

kirill.mokevnin [5:48 PM] 
вы поняли общий принцип работы практики на хекслете? что бы там ни было, какой язык, какие инструменты, интерфейсом к любой практике является make test внутри exercise

[5:48] 
в языках программирования это называется паттерн адаптер

jougene [5:48 PM] 
он и запускается при нажатии на кнопку

kirill.mokevnin [5:48 PM] 
именно

[5:48] 
вы в терминале всегда можете набрать make test

[5:48] 
в любом курсе в любой практике

[5:48] 
и все работает только так

jougene [5:48 PM] 
ну ты это говорил

[5:48] 
в каком то начальном курсе про отладку

kirill.mokevnin [5:50 PM] 
еще у вас нет важного рефлекса у многих

[5:50] 
“ в любой непонятной ситуации смотри логи"

sheregeda [5:51 PM] 
абстрактно разобрались почти сразу. саму реализацию не всю понял (файл docker.mk). но это надо почитать доки и наверное догоню.
в целом спасибо за воркшоп. мы мало во что вникли глубоко, но понравилось. хочу еще)

openlibser [5:51 PM] 
Я только сейчас понял, что make тупо монтирует папку exercise в докер контейнер...

jougene [5:52 PM] 
это не make делает же

[5:52] 
это же команда docker -v

kirill.mokevnin [5:52 PM] 
make start

openlibser [5:52 PM] 
Ну make start

[5:52] 
Мы вручную в докерфаиле прописывали копирование всех файлов...

kirill.mokevnin [5:52 PM] 
еще make start не указывает команду запуска для докера, поэтому стартует та команда которая прописана внутри образа

[5:52] 
а это старт supervisord

jougene [5:52 PM] 
а я решил поменять файл на хост машине

[5:52] 
подключился к контейнеру

[5:53] 
и увидел что тоже поменялось

[5:53] 
и сделал вывод - монтирование

macoso [5:54 PM] 
мне уже начинает нравится docker)

[5:54] 
то что он могет звучит круто

[5:55] 
но он лешает настоящего красноглазия

nitive [5:55 PM] 
@kirill.mokevnin: А какой пароль рута в контейнере?

macoso [5:55 PM] 
настройки в одной системе под каждую прогу свою версию инструментария

openlibser [5:55 PM] 
Толкьо у меня после этих ваших мейков реально пропали все контейнеры...
```docker ps -a```
теперь выдает пустой список. Их можно как-нить восстановить?

kirill.mokevnin [5:59 PM] 
зачем их восстанавливать?

[5:59] 
они стейтлес

[5:59] 
от рута нет пароля

[5:59] 
кто нибудь понял мега хак в docker.mk с $$PATH ?

[5:59] 
это офигенная фишка

openlibser [6:00 PM] 
Ну, у меня там в контейнерах кое-что сохранено было... Но ничего критичного. (edited)

kirill.mokevnin [6:01 PM] 
кхм, не надо там сохранять)

[6:01] 
только снаружи

versusbassz [6:01 PM] 
@kirill.mokevnin: https://github.com/Vitaliiy/php_basics_the_big_divide_challenge
сделали, дай, пожалуйста, фидбек, если есть время (edited)

kirill.mokevnin [6:01 PM] 
я с телефона теперь до вечера

nitive [6:01 PM] 
Там есть пользователь nobody, пароль нигде не задается

versusbassz [6:02 PM] 
ок, ничего страшного

kirill.mokevnin [6:02 PM] 
поэтому если можно сами

nitive [6:02 PM] 
Пустой пароль ввести не получается

akasstalkalex [6:05 PM] 
мы тоже закончили) https://github.com/akaSStalkALEX/ruby_basics_card_validator_challenge

v.kolesnikov [6:08 PM] 
https://gist.github.com/justCxx/93d644f43415d7c96fff https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459598757003746

v.kolesnikov [6:08 PM] 
shared a Ruby snippet: luhn.rb 
def solution(s)
  if s.length.even?
    s.split('').map(&:to_i).each_with_index.map { |e, i| i.even? ? 2*e > 9 ? 2*e - 9 : 2*e : e }.reduce(:+) % 10 == 0
  else
    s.split('').map(&:to_i).each_with_index.map { |e, i| i.odd? ? 2*e > 9 ? 2*e - 9 : 2*e : e }.reduce(:+) % 10 == 0
Add Comment Click to expand inline 7 lines
akasstalkalex [6:08 PM] 
да спасибо)

[6:08] 
руби первый опыт для меня

mrtheyann [6:10 PM] 
у вас тоже через assert_equal тесты?

akasstalkalex [6:10 PM] 
да

mrtheyann [6:10 PM] 
а с Wrong::Assert подружить не получилось?

[6:10] 
мы тут сидим уже плывём

akasstalkalex [6:10 PM] 
не пробовал, что-то сразу в это пришли

[6:10] 
только я не знаю как вынести тест наружу из решения

[6:11] 
в отдельный файл

[6:11] 
require 'solution'

mifreal [6:11 PM] 
@kirill.mokevnin Можно в табличку добавиться?

akasstalkalex [6:11 PM] 
не работает,  тест файл сразу говорит не знаю функцию assert_equal

mifreal [6:12 PM] 
Киньте ссылкой на правила оформления репозитория, пожалуйста.

jougene [6:12 PM] 
https://github.com/Hexlet/example_challenge

mrtheyann [6:12 PM] 
@akasstalkalex: https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459594046003459

[6:13] 
мы пытались, но напоролись, в сущности, на два вида ошибок

[6:14] 
в первом случае мы используем мост,
```require 'wrong/adapters/minitest'
require 'wrong/assert'
include Wrong::Assert
 ```

[6:15] 
получаем очень странную ошибку
```uninitialized constant Wrong::Date (NameError)```

[6:16] 
во втором случае не используем, получаем:
```ArgumentError: wrong number of arguments (0 for 1..2)```

akasstalkalex [6:16 PM] 
видимо require не сработал

mrtheyann [6:16 PM] 
и тут у нас немного разные предположения насчёт ошибки

akasstalkalex [6:19 PM] 
@v.kolesnikov:  не подскажешь что тут не так? https://github.com/akaSStalkALEX/ruby_basics_card_validator_challenge/blob/master/exercise/test.rb

[6:20] 
вроде по логике должно работать, но когда делаешь require 'solution' он ругается на функцию assert_equal, как будто ее нет

obojdi [6:22 PM] 
у кого есть доступ к таблице, откройте плиз для веб (файл - опубликовать в интернете)

v.kolesnikov [6:22 PM] 
@akasstalkalex: точный вывод скинь

akasstalkalex [6:23 PM] 
не вопрос, секунду

i_rastypain [6:23 PM] 
@kirill.mokevnin: это получается, что у вас создаётся и потом хранится для каждой задачи для каждого пользователя по контейнеру? (edited)

kirill.mokevnin [6:23 PM] 
да, но не хранится

[6:23] 
контейнеры убиваются

[6:23] 
код снаружи

i_rastypain [6:23 PM] 
а как же, если я вновь зайду в практику?

kirill.mokevnin [6:24 PM] 
создастся новый

[6:24] 
стейтлес

i_rastypain [6:24 PM] 
поэтому иногда так долго приходится ждать)

kirill.mokevnin [6:24 PM] 
нет, контейнер стартует быстро

[6:24] 
а вот скачать образ это долго

[6:25] 
они не все предзагружены

akasstalkalex [6:25 PM] 
``` vagrant@vagrant-ubuntu-trusty-64:/vagrant/ruby_basics_card_validator_challenge$ make -f docker.mk test
docker exec -it ruby_basics_card_validator_challenge_container /bin/bash -c 'sudo -E PATH=$PATH HOME='/tmp' -u nobody make test -C /usr/src/app'
make: Entering directory `/usr/src/app'
/usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require': cannot load such file -- solution (LoadError)
        from /usr/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in `require'
        from test.rb:2:in `<main>'
make: *** [test] Error 1
make: Leaving directory `/usr/src/app'
make: *** [test] Error 2
```

i_rastypain [6:25 PM] 
а изменения, которые в `solution.sql`(например) они как раз хранятся на хост машине? (edited)

kirill.mokevnin [6:25 PM] 
все что внутри exercise хранится снаружи

akasstalkalex [6:25 PM] 
о поправил О_о

[6:25] 
`require './solution' ` (edited)

kirill.mokevnin [6:26 PM] 
в руби текущая директория не входит в пути поиска

akasstalkalex [6:28 PM] 
ага, вообще конечно больше заняла реализация задачи, т.к. сегодня я руби первый раз открыл,  решение потом посмотрел в нете в руби стайл как должно быть и еще @v.kolesnikov  скинул. Зато старались следовать тдд и парному (edited)

eye [6:29 PM] 
Кто может нас отревьювить? eye и dmitriy.nesvitaylo 
https://github.com/maoeye18/programming_basics_happy_numbers_challenge
сходу два фактора отмечу, мы не осилили линтеры/проверку стиля. И не осилили тестовый фреймворк (edited)

akasstalkalex [6:36 PM] 
ну онлайн линтером может можно прогнать, у вас же js (edited)

[6:36] 
я вот что-то для руби найти не могу

kirill.mokevnin [6:40 PM] 
rubocop

akasstalkalex [6:42 PM] 
вообще перед началом я плагин для атома поставил, но т.к. не знаю как выглядит корректный код на руби, не знаю сработал ли он) он автоматом вроде делает все

kritik94 [6:45 PM] 
@akasstalkalex: если просто напишешь лишний 'end', то рубокоп уже заругается.

akasstalkalex [6:46 PM] 
тут и программа может заругаться если его не там где надо поставил

[6:49] 
 ``` ERROR:  Error installing rubocop:
        rubocop requires unicode-display_width (>= 1.0.1, ~> 1.0)```

[6:49] 
 ```  gem install unicode-display_width```

[6:49] 
Отработал без ошибок

kritik94 [6:51 PM] 
@akasstalkalex: а просто в консоли можешь рубокопом проверить файл? rubocop ./*path_to_file* ?

i_rastypain [6:51 PM] 
Что я могу сказать по поводу сегодняшнего мероприятия.
1. Немного не подфортило с напарником. Пришлось в экстренном случае искать замену.
2. Много было потрачено времени (в сложившейся ситуации) на настройку workspace.
3. Но не смотря на это, задачу выполнили. Да, может не так, как было задумано изначально.
В частности для себя я получил некоторые скиллы. Я опробовал работу с `git` (в реальных боевых, со сбоями), понял смысл докера и особенно важность автоматизации работы с ним через `make`. Это реально упрощение и сокращение времени до минимума. Повспоминал, как надо строить запросы к базе данных (@macoso - красавчик, всё разрулил). С `js` поработать не удалось и узнать толком, что такое `eslint`. Но в целом это потраченное сегодня время на воркшоп для меня открыло много нового. И некторые вещи теперь я могу делать без боязни и со смыслом.
Резюмирую. Workshop - крутая вещь. И спасибо за возможность поучаствовать. Буду ещё :smiley: (edited)
4  

akasstalkalex [6:51 PM] 
он как-то ставится?

[6:52] 
в апт-гет не нашел его (edited)

[6:52] 
@kritik94

kritik94 [6:52 PM] 
gem install rubocop

akasstalkalex [6:53 PM] 
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459601342003812

[6:53] 
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459601358003813

[6:53] 
https://hexlet-ru.slack.com/archives/hexlet-workshops/p1459601366003814

kritik94 [7:00 PM] 
а какой версии гем unicode-display_width? можно увидеть написав gem list | grep unicode

akasstalkalex [7:05 PM] 
``` gem list | grep unicode
Invalid gemspec in [/var/lib/gems/1.9.1/specifications/unicode-display_width-1.0.3.gemspec]: Illformed requirement ["< 3.0.0, >= 1.9.3"]
Invalid gemspec in [/var/lib/gems/1.9.1/specifications/unicode-display_width-1.0.3.gemspec]: Illformed requirement ["< 3.0.0, >= 1.9.3"]
```

mifreal [7:06 PM] 
Можно получить доступ к табличке в гуглодоке?

sumyuga [7:06 PM] 
joined #hexlet-workshops

kritik94 [7:13 PM] 
@akasstalkalex: а руби какой версии? ruby -v

akasstalkalex [7:18 PM] 
ruby 1.9.3p484 (2013-11-22 revision 43786) [x86_64-linux]

[7:18] 
похоже старый

[7:19] 
такой стоял по-умолчанию

[7:19] 
я не ставил ничего

[7:19] 
@kritik94:

kritik94 [7:21 PM] 
@akasstalkalex: у меня на таком завёлся рубокоп, сейчас вот проверил. Но вот 'Invalid gemspec' смущает

[7:22] 
@akasstalkalex: я думаю по такой проблеме вам кто-нибудь поможет из #ruby

akasstalkalex [7:23 PM] 
ага, ладно, спасибо что помог

mifreal [8:02 PM] 
У кого получилось поставить докер на 32-битную систему?

antonshwab [8:03 PM] 
Поделюсь своими ощущениями. Больше всего доставило два момента. Первое это ощущение командной работы. 4 часа слушать в голове чужой голос, такого со мной еще не было. Второе это чувство когда ты начинаешь выбираться из хаоса, выходишь из болота на твердую землю, чувство контроля. Короче, мне понравилось. Флубитс конечно потрепал нервы, но завелся, может он сырой еще, но штука крутая.  С напарником повезло: терпиливый и адекватный. Круто. Давайте еще) Спасибо @akasstalkalex (edited)

[8:03] 
Помоголо настроится на нужную волну парного программирование вот это видео, вчера перед сном хорошо зашло https://www.youtube.com/watch?v=1sklY800ous (edited)

[8:05] 
@mifreal: Docker currently only supports 64bit platforms.
2  

mifreal [8:09 PM] 
Это я видел, когда выяснилось, что у напарника не получается поставить докер ни под виндой, ни под линуксом.

[8:10] 
А я опять забыл, с помощью каких плясок с бубнами в прошлый раз запускал машину.

bedman [8:22 PM] 
ну наконец то все как надо)

[8:24] 
правда все в одном репозитории, или принципиально каждая задача должна быть в отдельном репо? (edited)

bedman [8:50 PM] 
это было круто
4 6  

densom [9:13 PM] 
Спасибо ребята. Прочитал посты за эти сутки. Сделал выписки. 
Еще интересно видеть - как кто думает. Перенимать best practice. Можно учиться и  в процессе и во вне.

Ядерная идея. Желаю ей жизни.

mifreal [9:19 PM] 
Кстати, а какой угол между стрелками в 6:30? :wink:

jougene [9:21 PM] 
15 по идее

versusbassz [9:21 PM] 
а почему не 0?

mifreal [9:21 PM] 
:face_with_rolling_eyes:

abbath [9:22 PM] 
наркоманы

versusbassz [9:22 PM] 
аааа

[9:22] 
понял подвох

[9:22] 
блин

[9:22] 
ну и задача

mifreal [9:28 PM] 
@jougene Можешь добавить в табличку меня с @brokoli ?

brownmoose3q [9:42 PM] 
Когда мероприятие повторится ?)

[9:43] 
Дабы Кирилла на антидепрессанты на постоянной основе посадить :smile:

kirill.mokevnin [9:56 PM] 
пока будем анализировать выводы)

versusbassz [9:57 PM] 
@kirill.mokevnin: ты же просил фидбек от участников по окончании мероприятия? что-то помню такое... но не помню точную формулировку

kirill.mokevnin [9:58 PM] 
ага

[9:58] 
вы кстати свои фидбек сохраните куда нибудь, я позже еще форму пришлю

versusbassz [9:58 PM] 
ок :simple_smile:

jougene [11:43 PM] 
@mifreal: это не я добавляю уже.

mifreal [11:47 PM] 
@jougene А ты доступ не получал?

jougene [11:47 PM] 
не, напарник мой )