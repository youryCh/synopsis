`caret-color` - css свойство позволяет раскрасить курсор ввода текста.
___

## Rem

`1rem` - root element; по дефолту 16px.
___

Добавить отступ слева каждому соседнему элементу, кроме первого:

```
& + & {
 margin-left: 10px;
}
```
___

## user-select

Определяет поведение при выделении юзером; значения:  
- `none` - нельзя выделить
- `auto` - default; обычное вычисляемое выделение
- `text` - можно выделить текст
- `all` - выделить весь текст
- `contain` - выделить внутри границ элемента
___

## Container CSS

`container-type:`  
- `size`
- `inline-size`
- `normal`

```
<div class="container"></div>

// css
.container {
  container-type: inline-size;
}

// здесь контейнер работает как медиа запрос
@container (min-width: 400px) {  // условие применения стилей
  .card {
    display: grid;
  }
}
```

`container-name` - для именования нескольких контейнеров.

```
.container {
  container-type: inline-size;
  container-name: sidebar;
}

@container sidebar (min-width: 700px) {
  ...
}
```

### Новые единицы измерения

Работает как %, но от указанного контейнера.

- `cqw` - container query width
- `cqh` - cq height
- `cqi` - cq inline-size
- `cqb` - cq block-size
- `cqmin/cqmax` - min/max cqi or cqb

cqi можно использовать для font-size, чтобы размер текста изменялся относительно указанного контейнера (например  
для таблиц).
___

## Auto
Margin (flex items too):
 - `margin: auto;` - позиционерует элемент по центру
 - `margin: 0 auto;` - горизонтальное центрирование
 - `margin: auto 0;` - вертикальное центрирование
 - `margin-left: auto;` - максимально сместит в противоположную сторону; также для всех направлений

Absolute positioning:
```
.wrapper {
    position: relative;
}

.item {
    position: absolute;
    left: 0;
    top: 0;
    right: 0;
    bottom: 0;
    margin: auto;
}
```
`left: auto;` - сбросит left до изначального

Width:
В отличии от 100%, auto ширина займёт всё доступное пространство родителя С УЧЁТОМ MARGIN + BORDER

Flex:
`flex: auto;` - тоже что `flex: 1 1 auto;` - элемент занимает доступное пространство
```
.wrapper {
    display: flex;
    flex-wrap: wrap;
}

.item {
    width: 120px;
    height: 500px;
}

.item-1 {
    flex: auto;
}
```

`overflow-y: auto;` - выводит скролл, если высота контента привышает высоту элемента
___

## Display
`display: block;` - занимает всю доступную ширину родителя
`display: inline`
`display: inline-block` - ширина в зависимости от контента, но для `inline-block` можно определить width/height
___

## Специфичность
0.0.0 - id | class, attribute, :pseudo-class | tag, ::pseudo-element

Комбинаторы > ~ +, псевдокласс where(), универсальный селектор * - не имеют веса.

HTML-атрибут style самый специфичный. Затем тег <style>, потом подключенные css файлы.

`!important` перебивает любую специфичность; его может перебить только !important у более специфичного стиля (при равной специфичности - по порядку в коде).
___

## Управление каскадом
- `initial` - вернёт исходное значение (до вмешательства разраба)
- `inherit` - взять свойство родителя
- `unset` - сброс до родительского значения (если свойство наследуемое) или до начального (если ненаследуемое)
- `revert` - умный сброс (например initial сбросит display для <div> до display: inline)
- `revert-layer` - откатывает стили к предыдущему каскадному слою

`all` - свойство для работы с каскадом сразу для всех стилей; принимает описанные выше значения.
___

## currentColor
`currentColor` - это значение свойства color (т.е. цвет текста) текущего элемента.
___

## Display
- `inline` - элемент позиционируется в строке, среди других элеметов; размеры определяются контентом (через css не сработает), нельзя задать вертикальные margin и padding.
- `inline-block` - элемент распологается в потоке строк, но ему можна задать размеры и отступы; дефолтный тип для <button>, <textarea>.
- `inline-flex`/`inline flex` - запись свойства через `-` или новая двухкомпонентная понимать так: слева это как элемент ведёт себя снаружи, справа - внутри для дочерних элементов.
- `block` - элемент занимает всю строку.
___
