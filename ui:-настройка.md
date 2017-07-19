## Как завести

1. Установить [node.js](https://nodejs.org/en/)
2. Забрать (clone/download) [rtui](https://github.com/EVERYDAYHERO2000/rtui)
3. `cd {dir}` – в терминале перейти в локальную директорию rtui 
4. `npm instal` – установить, тянет необходимые для сборки пакеты
5. `less-watch-compiler` – компилирует src/components/components.less в src/components/components.css
6. `npm run styleguide` - запускает стайлгайд сервер dev, `npm run styleguide:build` – build
7. в браузере открыть [http://0.0.0.0:6060/](http://0.0.0.0:6060/)

`npm run build` – сборка проекта

## Структура директорий

```
rtui/
  README.md
  node_modules/
  package.json
  public/
    index.html
    favicon.ico
  src/
    App.css
    App.js
    App.test.js
    index.css
    index.js
    logo.svg
```

