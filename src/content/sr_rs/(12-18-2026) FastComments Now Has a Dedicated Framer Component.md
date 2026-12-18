[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments сада има посвећен Framer компонент[/postlink]

{{#unless isPost}}
FastComments је сада бесплатна компонента на Framer Marketplace-у. Поставите је на страницу или CMS шаблон, подесите ваш Tenant ID у панелу својстава и објавите. Компонента се прилагођава величини нити, и нема кода за копирање.
{{/unless}}

{{#isPost}}

### Шта је ново

FastComments сада има изворну Framer код компоненту за додавање коментара на Framer сајт. Зове се `FastComments`, и налази се као бесплатна компонента на <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Додајете је у ваш пројекат, поставите је на страницу и конфигуришете је из панела својстава. Није потребан код.

Претходно, инсталирање FastComments на Framer сајт значило је уметање HTML кода у Embed блок. Framer-ов Embed блок има фиксну висину и не мења се аутоматски, због чега је наш стари водич препоручио Streaming Chat виџет, јер је и он фиксне висине. Компонента се уместо тога прилагођава величини нити коментара.

### Како започети

1. Отворите <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments на Framer Marketplace-у</a> и додајте га у ваш пројекат. Такође можете копирати URL компоненте и налепити га на платно.
2. Поставите компоненту на страницу, или на шаблон CMS колекције странице тако да сваки чланак или CMS ставка добије сопствену нити аутоматски.
3. Подесите **Tenant ID** у панелу својстава. Свој можете пронаћи <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">овде</a>.
4. Додајте домен вашег сајта у ваш налог <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">овде</a>.
5. Објавите.

Платно у Framer уређивачу приказује статички резервни елемент. Живи виџет се извршава у Preview-у и на објављеном сајту, тако да тамо проверите ваш рад.

### Панел својстава

Све се подешава из панела својстава:

- **Tenant ID**: ваш FastComments tenant ID.
- **Widget**: Comments или Streaming Chat.
- **Thread**: Per Page, који користи путању странице, или Custom ID, који додаје поље **Thread ID**.
- **Region**: US или EU. EU чува ваше податке у EU.
- **Dark BG**: пребацује виџет на светли текст, за тамне секције.
- **Locale**: на пример `de_de`.

### Шта добијате

Коментари се ажурирају уживо, без освежавања странице. AI прва модерација задржава спам и злоупотребу у краткој реду за преглед. Нема реклама, и не продајемо податке о публици. Планови почињу од $0.99/месечно.

### Документација

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Framer водич за инсталацију</a> обухвата подешавање. Извор кода компоненте је отворен под MIT лиценцом на <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Пробајте

Постоји <a href="https://sociable-yucca-405238.framer.app/" target="_blank">живи пример</a> на објављеном Framer сајту, ако желите да видите како ради пре него што инсталирате било шта.

### У закључку

Ако је ваш сајт изграђен у Framer-у, додајте компоненту из Marketplace-а, подесите ваш Tenant ID и објавите. Као и увек, јавите нам у коментару ако наиђете на било шта.

Поздрав!

{{/isPost}}