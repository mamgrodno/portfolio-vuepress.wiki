# МАМануал
---
### Галереи картинок
```
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(20rem, 1fr));"> 
<!-- ссылки на картинки формата HTML вставить под этой надписью --> 
<a href="https://i.imgur.com/AG2Bexp.jpg" target="_blank"><img src="https://i.imgur.com/AG2Bexp.jpg" title="source: imgur.com" /></a>
</div>
```
`https://i.imgur.com/AG2Bexp.jpg` прямая ссылка на саму картинку, ее можно найти в imgur нажав на картинку, ссылка которая Direct Link

`target="_blank"` означает что откроется в новой вкладке

`minmax(20rem, 1fr)` тут 20 можно поменять на другую цифру, она определяет как много картинок вместятся в одну линию, 10 - много картинок в линии, 50 - примерно две

---
### Видео с ютуба
```
<div><iframe class="youtube" src="https://www.youtube.com/embed/XFUlfu8WMt4"></div>
```
Тут нужно только поменять ID`XFUlfu8WMt4` видео на тот что надо

---

### Некст левел работа с текстом
`<span style="color: red;"> Текст красного цвета </span>`
Оберните любой текст в этот тег span, и он станет красного цвета, поменяйте `red` на любой другой, например `#537EFF` 

[Очень классный сайт с цветами](https://color.adobe.com/explore)

Если не хватает стандартных размеров и жирности текста от маркдауна - то можно использовать следущее

Для размера можно использовать `font-size: 1rem;` 1rem это обычный размер шрифта, дробные значения как 1.2rem тоже работают `<span style="color: red; font-size: 3rem">Большой текст красного цвета </span>`

Для жирноты используйте `font-weight: 500;` где 100 самый тонкий и 900 самый жирный

`<span style="color: red; font-size: 3rem; font-weight: 900">Большой мегажирный текст красного цвета </span>`

---

### Панорамы
1. Создаете новую панораму
2. В тексте страницы вставить этот код
```
<div>
<h2>
    <!-- пишите описание тут -->
    описание
</h2>
<iframe src="https://hi360v.com/other/painters/jagminas/" frameborder="0" scrolling="no" style="height: 80vh; width: 80%; margin: 0 10vw" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"></iframe>
</div>
```
3. Зайти на этот линк `http://hi360v.com/other/painters/` и нажать на нужного художника
4. Скопировать и вставить линк в `iframe` как в примере кода
5. Поменять в ссылке `http` на `https`