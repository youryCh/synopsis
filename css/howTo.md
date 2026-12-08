## Hide scrollbar
```
// скроет скролл но сохранит прокрутку
.example::-webkit-scrollbar {
  display: none;
}
```
___

## Увеличить специфичность на ровном месте
Просто прописать этот класс два раза и специфичность увеличится:
```
.tomato.tomato {
  color: tomato;
}
```
___

## Сбросить все наследуемые стили
```
.widget {
  all: revert;
}
```
Сбросит для .widget и всех вложенных элементов.
___

## Про селекторы
`.class1.class2 {}` - селектор найдёт элемент вида `<div class="class1 class2">`
`.class1 .class2 {}` - .class2 вложен в .class1 `<div class="class1"><span class="class2" /></div>; уровень вложенности может быть любой`
`.class1 > .class2 {}` - class2 должен быть непосредствееным потомком class1
___
