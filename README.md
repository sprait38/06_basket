# Технозавррр — интернет-магазин

Учебный SPA интернет-магазина на **Vue 2**: каталог товаров с фильтрацией и
пагинацией, страница товара и корзина. Бэкенда нет — данные берутся из
статических модулей в `src/data/`.

## Возможности

- **Каталог** — список товаров с постраничной навигацией (3 товара на страницу).
- **Фильтры** — по цене (`от` / `до`) и категории. Значения передаются в
  родителя через `.sync`-пропсы.
- **Карточка товара** — характеристики, счётчик количества, добавление в корзину.
  Несуществующий `id` редиректит на страницу `404`.
- **Корзина** — ведётся в Vuex: изменение количества, удаление позиции,
  подсчёт итоговой суммы.

## Технологии

| Технология | Версия |
| --- | --- |
| Vue | 2.6 |
| Vue Router | 3.x |
| Vuex | 3.x |
| Stylus | 0.55 |
| Vue CLI | 5.x |
| ESLint | `@vue/airbnb` |

## Структура проекта

```
src/
├── assets/            шрифты и изображения
├── components/        переиспользуемые компоненты
│   ├── BasePagination.vue    постраничная навигация (v-model)
│   ├── Cartindicator.vue     счётчик корзины в шапке
│   ├── Cartitem.vue          одна позиция корзины
│   ├── ProductFilter.vue     панель фильтров
│   ├── ProductItem.vue       карточка товара в списке
│   └── ProductList.vue       список товаров
├── data/              статические данные
│   ├── categories.js
│   ├── colors.js
│   └── products.js
├── helpers/
│   └── numberFormat.js       форматирование цены (Intl.NumberFormat)
├── page/              страницы, подключены через роутер
│   ├── MainPage.vue          каталог       /
│   ├── ProductPage.vue       товар         /product/:id
│   ├── CartPage.vue          корзина       /cart/
│   └── NotFoundPage.vue      404           *
├── router/index.js    таблица маршрутов
├── store/index.js     состояние корзины (mutations + getters)
├── App.vue            каркас: шапка, подвал, <router-view>
└── main.js            точка входа
```

## Vuex-хранилище

Состояние корзины живёт в `src/store/index.js`.

| Тип | Имя | Назначение |
| --- | --- | --- |
| state | `cartProducts` | массив `{ productId, amount }` |
| mutation | `addProductToCart` | добавить товар или увеличить количество |
| mutation | `updateCartProductAmount` | задать количество позиции напрямую |
| mutation | `deleteCartProduct` | удалить позицию по `productId` |
| getter | `cartDetailProducts` | позиции, дополненные данными товара |
| getter | `cartTotalPrice` | итоговая сумма корзины |

## Запуск

### Установка зависимостей

```
npm install
```

### Компиляция и hot-reloads для разработки

```
npm run serve
```

### Компиляция и минификация для продакшена

```
npm run build
```

### Линтинг и автофикс файлов

```
npm run lint
```

## Конфигурация

См. [Configuration Reference](https://cli.vuejs.org/config/).

