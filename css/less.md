## Variables
Может содержать значения свойств, наименование селектора, URL.
Могут использоваться до декларации (lazy evaluation).

```
// variable
@width: 16px;
@height: @width + 10px;

.header {
    width: @width;
}

// string interpolation
@my-selector: header;
@image: '../img';

.@{my-selector} {
    background: url('@{image}/header.svg');
}

// imports
@themes: '../../themes';

@import '@{themes}';

// property
@prop: color;

.header {
    @{prop}: red;
}
```

Переменную можно переопределить, актуальное значение будет самое нижнее по каскаду в скопе, даже если использовать переменную раньше последнего определения:
```
.header {
  --color: white;
  color: var(--color);  // black
  --color: black;
}
```

## Nesting
Можно использовать вложенность вместо каскадов:
```
.header {
    ...
    .logo {
        ...
    }
}
```

## Parent selector

`&` - родительский селектор.

```
.parent {
    ...
    &:after {
        ...
    }
}

// можно использовать для повторяющихся селекторов
.button {
    &-ok {
        ...
    }

    &-cancel {
        ...
    }
}

// для повторения селектора
.link {
    & & {  // будет .link .link
        ...
    }
}
```

`&` represents all parent selector, not just nearest:
```
.button {
    .ok {
        &:hover {  // will be '.button .ok:hover' 
            ...
        }
    }
}
```

## Mixins
Позволяет переиспользовать пачку свойств, избежать дублирования кода.
Скобки не обязательны пока, в будущих релизах обяжут.
Миксин, определённый со скобками, не появится в итоговом CSS, если миксин не использован.

```
.bordered {
    ...
}

.button {
    color: red;
    .bordered();
}

// использование части сложного миксина
#outer() {
  .inner {
    color: red;
  }
}

.c {
  #outer.inner();
}
```
`!important` миксина применится ко всем свойствам внутри.

Миксин может принимать параметры (с дефолтным значением опционально):
```
.border-radius(@radius: 5px) {
  -webkit-border-radius: @radius;
     -moz-border-radius: @radius;
          border-radius: @radius;
}
```

`@arguments` - все параметры внутри миксина (как в функции).

`@rest` - для переменного числа аргументов: `.mixin(@a, @rest...) {}`.

Использование типа перегрузки у функции; в зависимости от количества аргументов сработает один из миксинов:
```
.mixin(@a) {
  color: @a;
}
.mixin(@a, @b) {
  color: fade(@a, @b);
}
```

Использование миксина как функции:
```
.average(@x, @y) {
  @result: ((@x + @y) / 2);
}

div {
  // call a mixin and look up its "@result" value
  padding: .average(16px, 50px)[@result]; // or just [] - takes final evaluation value
}
```

Mixin Guards - условная работа миксина. `when` - ключевое слово для работы условия.
Операторы сравнения: `>, >=, =, =<, <, true`
```
.mixin(@a) when (lightness(@a) >= 50%) {
  background-color: black;
}
.mixin(@a) when (lightness(@a) < 50%) {
  background-color: white;
}
.mixin(@a) {
  color: @a;
}
```

## Escaping
Типа строковой переменной
```
@min768: ~"(min-width: 768px)";
.element {
  @media @min768 {
    font-size: 1.2rem;
  }
}
```

## Functions
Есть целая куча встроенных функций:
- if
- boolean
- .etc там много

## Разное

`:extend()` - псевдокласс Less для расширения селектора
```
nav ul {
  &:extend(.inline);
}
```

## Merge

`+` или `+_` после свойства для объединения правил, плюс - через запятую, плюс с андерскором - через пробел.

```
.mixin() {
  box-shadow+: inset 0 0 10px #555;
}
.myclass {
  .mixin();
  box-shadow+: 0 0 20px black;
}

// output
  box-shadow: inset 0 0 10px #555, 0 0 20px black;
```

## Detached Rulesets

По сути та же переменная, но содержит набор правил.

```
// declare detached ruleset
@detached-ruleset: {
  background: red;
}; // semi-colon is optional in 3.5.0+

// use detached ruleset
.top {
  @detached-ruleset(); 
}
```

Rulesets можно передать в миксин как параметр:
```
.mixin(@rules) {
  @media screen and (min-width: 1200px) { @rules(); }
  html.lt-ie9 &                         { @rules(); }
}

header {
  background-color: blue;

  .mixin({
    background-color: red;
  });
}
```

## Plugins

Less позволяет использовать js-код в .less файлах через директиву @plugin.
Как работает:
1. создаем js файл (в той же папке)
```
// my-plugin.js
registerPlugin({
  install: function(less, pluginManager, functions) {
    // Добавляем новую функцию 'pi'
    functions.add('pi', function() { // function.add() может быть сколько угодно 
      return Math.PI;
    });
  }
});
```
2. используем в файле стиля:
```
@plugin "my-plugin";

.circle {
  width: pi() * 10px; // 31.41592653589793px
}

// или импортировать в отдельный класс
.shape {
  @plugin "my-plugin";
  width: pi() * 10px;
}
```

Если нужна грязная функция - после операции `return false`
