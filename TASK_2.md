# Задание 2. Проектирование REST API

## Запрос

```http
GET /v1/partners HTTP/1.1
Accept: application/json
```

## Ответ

```json
{
  "partners": [
  {
    "id": 1,
    "name": "METRO",
    "deliveryInfo": "Ближайшая доставка сегодня 21:00-23:00",
    "iconUrl": "https://f.sravni.ru/cms/KnowledgeBaseArticle/1/metro-logo.jpg",
    "externalUrl": "https://metro-cc.ru/"
  }, 
  {
    "id": 2,
    "name": "Ашан",
    "deliveryInfo": "Ближайшая доставка сегодня 18:00-20:00",
    "iconUrl": "https://ooodirs.ru/upload/medialibrary/219/21913bd9584b9439eeff8d767ea2c9a2.png",
    "externalUrl": "https://www.auchan.ru/"
  }, 
  {
    "id": 3,
    "name": "ВкусВилл",
    "deliveryInfo": "Быстрая доставка от 20 до 60 минут",
    "iconUrl": "https://avatars.mds.yandex.net/get-altay/4524003/2a0000017c0c93cd50c76921b4ac9d18fc4c/S",
    "externalUrl": "https://vkusvill.ru/"
  }, 
  {
    "id": 4,
    "name": "ВИКТОРИЯ",
    "deliveryInfo": "Ближайшая доставка сегодня 17:00", 
    "iconUrl": "https://kvasprom.ru/wp-content/uploads/2018/06/logo-viktoriya.png",
    "externalUrl": "https://www.victoria-group.ru/"
  }
  ]
}
