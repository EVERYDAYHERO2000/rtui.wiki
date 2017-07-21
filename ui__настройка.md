[https://everydayhero2000.github.io/rtui/styleguide/index.html](https://everydayhero2000.github.io/rtui/styleguide/index.html) – демо сборка

## Как завести

1. Установить [node.js](https://nodejs.org/en/)
2. Забрать (clone/download) [rtui](https://github.com/EVERYDAYHERO2000/rtui)
3. `cd {dir}` – в терминале перейти в локальную директорию rtui 
4. `npm instal` – установить, тянет необходимые для сборки пакеты
5. `less-watch-compiler` – компилирует src/components/components.less в src/components/components.css. Пока необходимо собирать каждый раз перед сборкой `npm run styleguide`
6. `npm run styleguide` - запускает стайлгайд сервер dev, `npm run styleguide:build` – build
7. в браузере открыть [http://0.0.0.0:6060/](http://0.0.0.0:6060/)

`npm run build` – сборка проекта

## Структура директорий

```
doc/
    img/
build/
    ...
public/
    ...
src/
    components/
        components.js
        components.less
        variabless.less
        mixins.less
        normolize.less
        prefixer.less
        comp/
            comp.less
            comp.js
            readme.md
        ...				
    ...
styleguide/
    index.html
    ...
package.json
less-watch-compiler.config.json
readme.md
styleguide.config.js
```

`doc/img` – картинки для вики

`src/components` – ui компоненты интерфейса

`styleguide/index.html` – сборка ui

`package.json` – настройка пакета

`less-watch-compiler.config.json` – настройки для сборщика less в css

`styleguide.config.js` – настройки для сборщика в `styleguide/`





