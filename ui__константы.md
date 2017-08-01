Константа — некоторая величина, не изменяющая своё значение в рамках рассматриваемого процесса.
Базовые значения (размеры шрифтов, отступы, слои, цвета) используемые для построения различных элементов интерфейса. 

Для удобства управления вынесены в отдельный файл [variables.less](https://github.com/EVERYDAYHERO2000/rtui/blob/master/src/components/variables.less).

### Микромодуль
Микромодуль – прямоугольник, минимальная, неделимая размерная единица. В сочетании с сеткой формирует принципы композиции дизайна. 
Размеры модулей строятся в геометрической прогрессии, в которой каждое последующее число, начиная со второго, получается из предыдущего умножением его на 2. `@modul-xs: 5px` * 2 = `@modul-s: 10px`

На примере переменных в [variables.less](https://github.com/EVERYDAYHERO2000/rtui/blob/master/src/components/variables.less) предлагается использовать следующие модули: 

`@modul-xs: 5px`

`@modul-s: 10px`

`@modul-m: 20px`

`@modul-l: 40px`

`@modul-xl: 80px`

### Цвет
Удобно определить цвета в качестве неизменяемы постоянных. 

Переменные из [variables.less](https://github.com/EVERYDAYHERO2000/rtui/blob/master/src/components/variables.less):

`@color-main: #019fe8;` – основной цвет, голубой

`@color-second: #F4864E;` – дополнительный, оранжевый

`@color-ui: #019fe8;` – используется в контролах, равен `@color-main`, но вынесен в отдельную константу

`@color-text: #353535;` – цвет основного текста

`@color-body: #F8F8F8;` – цвет фона страницы

`@color-dark: #1f1f1f;` – тональный контраст, темный цвет

`@color-white: #FFFFFF;` – белый, самый светлый

`@color-alert: #E04F31;` – цвет ошибки

`@color-success: #2ecc71;` – цвет,  демонстрирующий корректность выполнения действия

~~Цветовое кодирование [услуг](home#Услуга)~~

~~`@color-product-internet:#48BBAF;` – интернет~~

~~`@color-product-tv:#F96753;` – интерактивное тв~~ 

~~`@color-product-phone:#F4864E;` – домашний телефон~~

~~`@color-product-mobile:#9478D1;` – мобильная связь~~

### Прозрачность
Шаг прозрачности для текста и разделительных линий. 

`@opacity-xs: 0.7;`

`@opacity-s: 0.5;`

`@opacity-m: 0.3;`

`@opacity-l: 0.1;`

### Слой
Оформлены в виде миксинов в [mixins.less](https://github.com/EVERYDAYHERO2000/rtui/blob/master/src/components/mixins.less)

`.layer_underground()` – самый глубокий уровень

`.layer_ground()` – фон приложения

`.layer_paper()` – бумага, рабочая область

`.layer_card()` – карточка

`.layer_fly()` – всплывающий слой
