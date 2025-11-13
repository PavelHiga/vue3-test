## Быстрый старт

1. Установите зависимости: `npm install`
2. Запустите локальный сервер: `npm run dev`
3. Соберите продакшен-версию (при необходимости): `npm run build`


### Задача 1

```js
Array.from(
  document.querySelectorAll('.vertical.menu.tree_categories a[data-id]'))
    .map(el => el.innerText)
```

### Задача 2

```js
Array.from(document.querySelectorAll('li.tab-pane-product-parameter-item'))
  .map(el => {
    const lines = el.innerText.split('\n');
    return { [lines[0]]: lines[1] };
  });

```