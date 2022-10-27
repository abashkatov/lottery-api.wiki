# Методы:

## Лоты

### /lots GET - получить список лотов
#### Query-параметры
Обязательные:
* page - страница для пагинации, начинается отсчёт от 1
* limit - лимит выдачи на странице

Необязательные:
* order - поле для сортировки (возможные значения: id, priceStart)
* dest - направление сортировки (возможные значения: ASC, DESC)
* isMy - фильтруе выдачу по автору. Возможные значения:
  * отсутствует - выдаются все лоты
  * true - выдаются только лоты текущего пользователя
  * любое значение - выдаются все лоты, кроме лотов текущего пользователя
* status - фильтрует по статусу: open, sales, closed, draft

### /lots POST - создать лот
#### Пейлоад:
```json
{
  "title": string (255),
  "description": string (255),
  "address": string (255),
  "priceStart": int,
  "priceStep": int,
  "biddingEnd" string (format "date tim": 2022-10-28T17:10:48+00:00),
}
```

### /lots/{lot} GET - получить лот по айди

### /lots/{lot} PATCH - изменить лот
#### Пейлоад:
```json
{
  "title": string (255),
  "description": string (255),
  "address": string (255),
  "priceStart": int,
  "priceStep": int,
  "status": enum(open, sales, closed, draft),
  "biddingEnd" string (format "date tim": 2022-10-28T17:10:48+00:00),
}
```

### /lots/{lot}/image POST - загрузить изображение к лоту
#### Пейлоад:
```json
{
  "image": string (разрешены форматы: jpg, jpeg, png),
}
```

### /lots/counters GET - возвращает счётчики лотов для текущего пользователя
```json
{
    "total": int,
    "my": int
}
```