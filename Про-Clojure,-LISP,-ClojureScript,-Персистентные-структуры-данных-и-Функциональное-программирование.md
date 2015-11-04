\#computer_science, #fp, #lisp, #clojurescript, #data_sctructures

**shoxel [9:03 AM]**
clojure - в чем его фишка?

**shoxel [9:03 AM]**
где его применяют

**shoxel [9:03 AM]**
в чем он лучший?

**ivanlemeshev [9:53 AM]**
@shoxel:  я думаю это видео должно дать ответы на эти вопросы https://www.youtube.com/watch?v=6nA1OozPcbI
YouTube
Elena Mogilnikova
Николай Рыжиков. Clojure, начало.
  
(edited)

**endurance [10:13 AM]** 
местами  перестаю понимать большую часть слов :joy:

**kirill.mokevnin [10:15 AM]** 
clojure это lisp

**kirill.mokevnin [10:15 AM]**
lisp это семейство языков, а не конкретный язык

**kirill.mokevnin [10:16 AM]**
лиспы по своей природе являются особенными языками, совсем не похожими на то как вы обычно работаете с программой, воспринимаете ее

**kirill.mokevnin [10:17 AM]**
в лиспах код это данные а данные это код :wink: это свойство называется гомоиконностью

**kirill.mokevnin [10:17 AM]**
а вся программа на любом лиспе это s-expressions

**kirill.mokevnin [10:18 AM]**
по факту вся программа пишется сразу в AST дереве

**kirill.mokevnin [10:19 AM]**
внезапно любая программа после парсинга интерпретатором/компилятором превращается в AST дерево и внутри каждого компилятора/интерпретатора есть интерпретатор лиспа :wink:

**kirill.mokevnin [10:20 AM]**
ну и с CS точки зрения лиспы это имплементация лямбда исчисления

**kirill.mokevnin [10:20 AM]**
эти свойства открывают совершенно удивительные возможности для разработки программ

**kirill.mokevnin [10:21 AM]**
мощнейший из них это макросы, в лиспах макросы пишутся на самом же лиспе (потому что код и данные одно и тоже)

**kirill.mokevnin [10:21 AM]**
мы иногда обсуждаем тут это, вот как выглядит на лиспе сумма трех чисел (+ 4 5 3)

**kirill.mokevnin [10:21 AM]**
с одной стороны это сумма, с другой это просто список из четырех элементов

**kirill.mokevnin [10:21 AM]**
+, 1, 2, 4

**kirill.mokevnin [10:22 AM]**
на лиспах можно писать так же все что угодно, применяют их где угодно

**kirill.mokevnin [10:22 AM]**
особенно в обработке данных, работе с естественными языками, при пострении новых языков

**kirill.mokevnin [10:23 AM]**
но за счет своей мощности (а они рвут всех по этому показателю) их используют везде

**kirill.mokevnin [10:23 AM]**
хоть веб

**kirill.mokevnin [10:23 AM]**
хоть что

**kirill.mokevnin [10:23 AM]**
еще из особенностей в том что ядро любого лиспа очень маленькое по сравнению с другими языками

**kirill.mokevnin [10:23 AM]**
какой нибудь scheme учится за пару часов

**kirill.mokevnin [10:24 AM]**
но за счет гомоиконности на лиспах можно почти любую штуку, для которой в обычных языках нужна синтаксическая поддержка, запилить в виде библиотеки

**kirill.mokevnin [10:24 AM]**
хороший пример тому clojure

**kirill.mokevnin [10:25 AM]**
есть язык пролог для логического программирования, для кложи есть либа которая делает из него пролог

**kirill.mokevnin [10:25 AM]**
для go есть горутины и это часть языка (за которую его все и используют), в кложе это реализовано библиотекой clojure.async

**kirill.mokevnin [10:25 AM]**
и так далее

**kirill.mokevnin [10:25 AM]**
@shoxel: ответил на вопрос?)

**kirill.mokevnin [10:26 AM]**
есть еще взгляд с другого угла

**kirill.mokevnin [10:26 AM]**
умение готовить лисп (любой) дает вам +1000 к профессионализму

**kirill.mokevnin [10:27 AM]**
и выучить его очень просто

**nop [10:29 AM]** 
А как у них с производительностью дела? Напрмер, у нас есть приличный список и нам нужно в нем отфильтровать значения по определенному критерию и сделать трансформацию, то есть filter + map. При функциональном подходе нам придется, как минимум, два раза пройтись по списку. При императивном подходе, можно всю полезную работу сделать за один проход.

**kirill.mokevnin [10:29 AM]** 
так это к лиспу не имеет отношение

**kirill.mokevnin [10:29 AM]**
это вопрос в принципе “медленные ли фп языки?"

**kirill.mokevnin [10:30 AM]**
короткий ответ нет

**kirill.mokevnin [10:30 AM]**
хаскель чертовски быстр

**kirill.mokevnin [10:30 AM]**
есть такое понятие lazy collection

**kirill.mokevnin [10:30 AM]**
реализовано даже в java

**kirill.mokevnin [10:30 AM]**
когда вы строите цепочку то просто идет накопление

**kirill.mokevnin [10:30 AM]**
а потом, при попытке использовать коллекцию, происходит вычисление

**kirill.mokevnin [10:30 AM]**
в ruby внезапно это тоже есть

**kirill.mokevnin [10:30 AM]**
в питоне подозреваю тоже

**kirill.mokevnin [10:32 AM]**
там вообще очень много интересного

**kirill.mokevnin [10:32 AM]**
перситентные структуры данных (щас их все раскопировали, а впервые их в кложе использовали по максимуму)

**kirill.mokevnin [10:32 AM]**
это гениальная штука

azmesmparser [10:40 AM] 
а что такое персистентные структуры данных? если по простому

azmesmparser [10:40 AM]
это цепочки эти?

kirill.mokevnin [10:40 AM] 
нет

kirill.mokevnin [10:40 AM]
вот представьте вы в фп языке

kirill.mokevnin [10:40 AM]
изменять структуры нельзя

kirill.mokevnin [10:40 AM]
только новая

kirill.mokevnin [10:41 AM]
(append list value) - это код на псевдолиспе

kirill.mokevnin [10:41 AM]
добавить в список значение

kirill.mokevnin [10:41 AM]
он создаст новый список

kirill.mokevnin [10:41 AM]
что будет если у вас список здоровый?

azmesmparser [10:41 AM] 
разрастется

shoxel [10:42 AM] 
lazy и в пхп есть

azmesmparser [10:42 AM] 
там короче шаринг происходит да? я смотрел то видео про кложу

andrey_ash [10:42 AM] 
много ресурсов на создания копии нового списка?

kirill.mokevnin [10:42 AM] 
если реализовывать язык в лоб то у вас каждый раз будет копироваться вся структура

kirill.mokevnin [10:43 AM]
это был бы абсолютно неюзабельный язык

kirill.mokevnin [10:43 AM]
так вот существуют персистентные структуры данных

kirill.mokevnin [10:43 AM]
это один в один гит

kirill.mokevnin [10:43 AM]
любая структура это дерево

kirill.mokevnin [10:43 AM]
любое изменение добавляет новый узел

kirill.mokevnin [10:43 AM]
считайте что это гит

kirill.mokevnin [10:44 AM]
и у вас одновременно доступны все версии этой структуры

kirill.mokevnin [10:44 AM]
и каждый кусок кода может работать с собственной версией

andrey_ash [10:44 AM] 
а если вставить элемент в середину?)

kirill.mokevnin [10:44 AM] 
ну отпочковывается ветка

kirill.mokevnin [10:44 AM]
вы с гитом не работали?)

kirill.mokevnin [10:45 AM]
http://habrahabr.ru/post/113585/

Персистентные структуры, часть 1: персистентный стек
Я заметил, что на хабре было достаточно много постов о таких классических структурах данных, как стек, очередь, хип; рассматривались так же дерево отрезков и...

kirill.mokevnin [10:45 AM]
с картинками

shoxel [10:45 AM] 
=)))

shoxel [10:45 AM]
с картинками - ключевой аргумент. в избранное

kirill.mokevnin [10:45 AM] 
это надо один раз понять

netxor [10:45 AM] 
добавлю в архив эту беседу

kirill.mokevnin [10:46 AM] 
естественно эти структуры данных добавляют немного сложности

kirill.mokevnin [10:46 AM]
вставка становится логарифмической

kirill.mokevnin [10:46 AM]
в остальном они столь же эффективны

kirill.mokevnin [10:47 AM]
хотя тут я больше жертва чтения блогов

kirill.mokevnin [10:47 AM]
не могу прямо гарантировать цифры

kirill.mokevnin [10:47 AM]
просто у меня много друзей кложуристов

kirill.mokevnin [10:47 AM]
и тот же коля рыжиков )

kirill.mokevnin [10:47 AM]
видео которого выше скинули

shoxel [10:47 AM] 
Хочу понять графы,  есть хорошие ресурсы или лит-ра?

kirill.mokevnin [10:47 AM] 
но опять же с чем сравнивать, кложа работает на jvm

kirill.mokevnin [10:47 AM]
что явно быстрее чем любой интепретируемый язык

kirill.mokevnin [10:48 AM]
@rakhim: про графы подскажешь?

kirill.mokevnin [10:48 AM]
тут кто нибудь пишет на js?

kirill.mokevnin [10:48 AM]
вы слышали какую производительность можно получить используя персистентные структуры с реактом?

kirill.mokevnin [10:48 AM]
за счет того что при сравнении структур достаточно сравнивать их id

kirill.mokevnin [10:49 AM]
не надо проверять идентичность фактическую

kirill.mokevnin [10:49 AM]
https://facebook.github.io/immutable-js/ в хекслете весь js построен на персистентных структурах данных

ivanlemeshev [10:50 AM] 
вчера прошел на хекслете курс по реакту, теперь хочу разобраться с flux и попробовать что-то простое написать, посмотреть как это все равботает

kirill.mokevnin [10:50 AM] 
а еще есть вот такая фантастика https://github.com/clojure/clojurescript

GitHub
clojure/clojurescript
clojurescript - Clojure to JS compiler

kirill.mokevnin [10:50 AM]
о, как он, понятен?

kirill.mokevnin [10:50 AM]
мы немного писали на кложескрипте в хекслете фронтенд

nop [10:50 AM] 
У immutable-js есть проблемы с производительностью, судя по issue на GitHub-е.

ivanlemeshev [10:50 AM] 
понятен, но очень базовый)

kirill.mokevnin [10:51 AM] 
ну как я уже говорил да они медленнее

kirill.mokevnin [10:51 AM]
чем обычные

kirill.mokevnin [10:51 AM]
но в целом они решают глобально проблему копирования при функциональных подходах

kirill.mokevnin [10:51 AM]
и в определенных случаях дают очень мощные плюси

kirill.mokevnin [10:51 AM]
как в том же реакте

kirill.mokevnin [10:52 AM]
https://github.com/facebook/immutable-js/issues/656 )

GitHub
Why immutable.js has so magic power？ · Issue #656 · facebook/immutable-js · GitHub
What is the reason we introduce immutable.js？ Where the immutable's power from？

nop [10:52 AM] 
То есть, от clojurescript отказались на данный момент?

kirill.mokevnin [10:53 AM] 
да

kirill.mokevnin [10:53 AM]
Immutable.Range(1, Infinity)
 .skip(1000)
 .map(n => -n)
 .filter(n => n % 2 === 0)
 .take(2)
 .reduce((r, n) => r * n, 1);
// 1006008

kirill.mokevnin [10:53 AM]
@ivanlemeshev: ты оценишь красоту)

kirill.mokevnin [10:53 AM]
еще заметьте что они позволяют работать с бесконечными коллекциями

ivanlemeshev [10:53 AM] 
да, это круто)

kirill.mokevnin [10:53 AM] 
немного хаскеля

andrey_ash [10:54 AM] 
а для чего хаскель в проекте?

kirill.mokevnin [10:54 AM] 
это я про бесконечные коллекции говорил “немного хаскеля"

kirill.mokevnin [10:54 AM]
у нас нет хаскеля в проекте к сожалению

kirill.mokevnin [10:54 AM]
так да, сравнение персистентных структур данных между собой это всегда O(1)

kirill.mokevnin [10:55 AM]
обычные это проход полностью по структуре чтобы узнать идентичность

kirill.mokevnin [10:55 AM]
@ivanlemeshev: не забудь вот это https://facebook.github.io/flux/docs/flux-utils.html
Flux | Application Architecture for Building User Interfaces
Application Architecture for Building User Interfaces

kirill.mokevnin [10:55 AM]
обязательно с флюксом

nop [10:56 AM] 
А почему clojurescript у вас не зашел?

kirill.mokevnin [10:57 AM] 
там много причин на самом деле

ivanlemeshev [10:57 AM] 
@kirill.mokevnin: спасибо, добавил в закладки, прочитаю)

rakhim [10:57 AM] 
@shoxel
>Хочу понять графы,  есть хорошие ресурсы или лит-ра?
Короткое интро есть у нас в курсе по алгоритмам https://ru.hexlet.io/courses/introduction_to_algorithms/lessons/graphs/theory_unit

Вот хорошая книга, я по похожей занимался в универе http://www.maths.lse.ac.uk/Personal/jozef/LTCC/Graph_Theory_Bondy_Murty.pdf
Есть более свежее издание, но это старое доступно бесплатно

+ можно найти хорошие университетские курсы, графы обычно прячутся в курсах по дискретным структурам, алгоритмам, структурам данных, иногда в курсах по дискретной математике в целом (edited)

kirill.mokevnin [10:57 AM] 
я могу сразу сказать, что многие (и я конечно же) испытывают нереальное удовольствие пиша (писа?) код на любом лиспе

kirill.mokevnin [10:57 AM]
и на кложе в том числе

kirill.mokevnin [10:58 AM]
никакой другой язык так не будоражит и не приносит мега удовольствия

kirill.mokevnin [10:58 AM]
даже объяснить это сложно

kirill.mokevnin [10:58 AM]
и тот же clojurescript это правильный javascript как язык все круто

kirill.mokevnin [10:58 AM]
проблемы там в другом

kirill.mokevnin [10:58 AM]
знаете что такое интероп?

ivanlemeshev [10:59 AM] 
нет

rakhim [11:00 AM] 
чудесный язык, работающий поверх “чудесной” явы :simple_smile:

kirill.mokevnin [11:00 AM] 
interoperability

kirill.mokevnin [11:00 AM]
Рахим, эт ты щас бы нарвался от явистов)

kirill.mokevnin [11:00 AM]
поверх явы там никто не работает

kirill.mokevnin [11:00 AM]
поверх jvm

kirill.mokevnin [11:00 AM]
которая крутая

ivanlemeshev [11:01 AM] 
Интероперабельность (англ. interoperability — способность к взаимодействию) — это способность продукта или системы, интерфейсы которых полностью открыты, взаимодействовать и функционировать с другими продуктами или системами без каких-либо ограничений доступа и реализации.

kirill.mokevnin [11:01 AM] 
интероп в случае языков построенных поверх существующих платформ

kirill.mokevnin [11:01 AM]
это способность ходить в эти языки из вашего языка

kirill.mokevnin [11:01 AM]
делать вызовы ява кода из кложи

kirill.mokevnin [11:01 AM]
и кложаскрипта делать вызов javascript

kirill.mokevnin [11:01 AM]
так вот все либы понаписаны на javascript

kirill.mokevnin [11:02 AM]
у вас два варианта либо бесконечный интероп

kirill.mokevnin [11:02 AM]
а он еще осложняется тем что в clojurescript персистентные структуры данных и вам надо постянно их руг в друга перегонять
:+1:1  

kirill.mokevnin [11:02 AM]
если пользуетесь интеропом

kirill.mokevnin [11:02 AM]
персистентная структура на js довольно навороченная штука (как и везде), там объект с кучей вложнностей

kirill.mokevnin [11:03 AM]
изучать его наживую невозможно

kirill.mokevnin [11:03 AM]
типа через console.log

kirill.mokevnin [11:03 AM]
это приводит к такому эффекту, что react dev tools для clojurescript не работают

kirill.mokevnin [11:03 AM]
точнее работают, но мега медленно (они пытаются отрисовать персистентную структуру)

kirill.mokevnin [11:03 AM]
а во вторых вы ее все равно не посмотрите толком

kirill.mokevnin [11:04 AM]
то есть это раз

kirill.mokevnin [11:04 AM]
половина тулз становится бесполезной

kirill.mokevnin [11:04 AM]
второе постоянный интероп с преобразованиями

kirill.mokevnin [11:04 AM]
js->cljs cljs->js

kirill.mokevnin [11:04 AM]
это прямо функция

kirill.mokevnin [11:04 AM]
(js->cljs <тут например дергаем jquery>)

kirill.mokevnin [11:05 AM]
по идее это решается тем что а) на кложескрипте пишут свои либы

kirill.mokevnin [11:05 AM]
б) делают обертки

kirill.mokevnin [11:05 AM]
но

kirill.mokevnin [11:05 AM]
либы свои не пишут или пишут мало, потому что все уже есть на js и в это вложено человеко года и десятилетия

kirill.mokevnin [11:05 AM]
придется полностью повторять всю экосистему

kirill.mokevnin [11:05 AM]
а обертки устаревают и содержат баги

kirill.mokevnin [11:05 AM]
в общем получается много слоев

kirill.mokevnin [11:06 AM]
выходит новый реакт а ты сидишь и локти кусаешь

kirill.mokevnin [11:06 AM]
важно понимать что (кроме персистентных структур данных) эти проблемы не clojurescript/clojure специфичны

kirill.mokevnin [11:06 AM]
они в принципе специфичны для “язык поверх чужой платформы"

kirill.mokevnin [11:06 AM]
если бы изначально в браузере был clojurescript, то все было бы отлично

kirill.mokevnin [11:07 AM]
ну и еще там было множество проблем по мелочи

kirill.mokevnin [11:07 AM]
сам язык молодой, с отладкой не все хорошо

kirill.mokevnin [11:07 AM]
макросы вообще отлаживать было невозможно

kirill.mokevnin [11:07 AM]
тебе просто пишет “ошибка тут"

nop [11:08 AM] 
Спасибо, за разъяснения!

kirill.mokevnin [11:08 AM] 
показывает на начало макроса (edited)

kirill.mokevnin [11:08 AM]
а там 10 строк в нем

kirill.mokevnin [11:08 AM]
и ищи