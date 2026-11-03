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
Позволяет переиспользовать пачку свойств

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
