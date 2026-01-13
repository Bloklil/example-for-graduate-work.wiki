Для документации API используется springdoc-openapi.

Swagger UI доступен по адресу:

http://localhost:8080/swagger-ui.html


# 🔧 API документация

## 📍 Доступ к документации
- **Swagger UI:** http://localhost:8080/swagger-ui.html
- **OpenAPI спецификация:** http://localhost:8080/v3/api-docs
- **JSON спецификация:** http://localhost:8080/v3/api-docs.json

---

## 🔐 Аутентификация
Все запросы, кроме `/register` и `/login`, требуют JWT токен в заголовке:
```
Authorization: Bearer <ваш_jwt_токен>
```

---

## 📋 Эндпоинты API

### 🔐 **Авторизация и Регистрация**

#### `POST /register` - Регистрация пользователя
```http
POST /register
Content-Type: application/json
```

**Тело запроса:**
```json
{
  "username": "user@example.com",
  "password": "password123",
  "firstName": "Иван",
  "lastName": "Иванов",
  "phone": "+7 999 123-45-67",
  "role": "USER"
}
```

**Параметры:**
| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| username | string | Логин (email) | 4-32 символа |
| password | string | Пароль | 8-16 символов |
| firstName | string | Имя | 2-16 символов |
| lastName | string | Фамилия | 2-16 символов |
| phone | string | Телефон | Формат: +7 XXX XXX-XX-XX |
| role | string | Роль | USER или ADMIN |

**Ответы:**
- `201 Created` - Пользователь успешно создан
- `400 Bad Request` - Неверные данные

---

#### `POST /login` - Вход в систему
```http
POST /login
Content-Type: application/json
```

**Тело запроса:**
```json
{
  "username": "user@example.com",
  "password": "password123"
}
```

**Ответы:**
- `200 OK` - Возвращает JWT токен
- `401 Unauthorized` - Неверные учетные данные

---

### 👤 **Пользователи**

#### `GET /users/me` - Получение информации о текущем пользователе
```http
GET /users/me
Authorization: Bearer <token>
```

**Ответ (`200 OK`):**
```json
{
  "id": 1,
  "email": "user@example.com",
  "firstName": "Иван",
  "lastName": "Иванов",
  "phone": "+7 999 123-45-67",
  "role": "USER",
  "image": "/images/avatar.jpg"
}
```

---

#### `PATCH /users/me` - Обновление информации о пользователе
```http
PATCH /users/me
Authorization: Bearer <token>
Content-Type: application/json
```

**Тело запроса:**
```json
{
  "firstName": "Петр",
  "lastName": "Петров",
  "phone": "+7 888 987-65-43"
}
```

**Ограничения:**
- firstName: 3-10 символов
- lastName: 3-10 символов
- phone: формат +7 XXX XXX-XX-XX

---

#### `PATCH /users/me/image` - Обновление аватара
```http
PATCH /users/me/image
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**Параметры формы:**
| Параметр | Тип | Описание |
|----------|-----|----------|
| image | file | Изображение аватара |

**Ответ:**
- `200 OK` - Аватар успешно обновлен
- `401 Unauthorized` - Не авторизован

---

#### `POST /users/set_password` - Изменение пароля
```http
POST /users/set_password
Authorization: Bearer <token>
Content-Type: application/json
```

**Тело запроса:**
```json
{
  "currentPassword": "oldPassword123",
  "newPassword": "newPassword456"
}
```

**Ограничения паролей:** 8-16 символов

**Ответы:**
- `200 OK` - Пароль успешно изменен
- `401 Unauthorized` - Неверный текущий пароль
- `403 Forbidden` - Доступ запрещен

---

### 📦 **Объявления (Ads)**

#### `GET /ads` - Получение всех объявлений
```http
GET /ads
```

**Ответ (`200 OK`):**
```json
{
  "count": 5,
  "results": [
    {
      "author": 1,
      "image": "/images/ad1.jpg",
      "pk": 123,
      "price": 10000,
      "title": "iPhone 12"
    }
  ]
}
```

---

#### `POST /ads` - Создание объявления
```http
POST /ads
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**Параметры формы:**
| Параметр | Тип | Описание | Обязательный |
|----------|-----|----------|--------------|
| properties | JSON | Данные объявления | Да |
| image | file | Изображение товара | Да |

**Пример JSON для properties:**
```json
{
  "title": "Название товара",
  "price": 15000,
  "description": "Подробное описание товара"
}
```

**Ограничения:**
- title: 4-32 символа
- price: 0-10,000,000
- description: 8-64 символа

**Ответ (`201 Created`):**
```json
{
  "author": 1,
  "image": "/images/ad123.jpg",
  "pk": 123,
  "price": 15000,
  "title": "Название товара"
}
```

---

#### `GET /ads/{id}` - Получение объявления по ID
```http
GET /ads/123
```

**Параметры пути:**
- `id` - ID объявления (integer)

**Ответ (`200 OK`):**
```json
{
  "pk": 123,
  "authorFirstName": "Иван",
  "authorLastName": "Иванов",
  "description": "Подробное описание",
  "email": "user@example.com",
  "image": "/images/ad123.jpg",
  "phone": "+7 999 123-45-67",
  "price": 15000,
  "title": "Название товара"
}
```

---

#### `PATCH /ads/{id}` - Обновление объявления
```http
PATCH /ads/123
Authorization: Bearer <token>
Content-Type: application/json
```

**Тело запроса:**
```json
{
  "title": "Обновленное название",
  "price": 14000,
  "description": "Обновленное описание"
}
```

**Ответы:**
- `200 OK` - Объявление обновлено
- `401 Unauthorized` - Не авторизован
- `403 Forbidden` - Не автор объявления
- `404 Not Found` - Объявление не найдено

---

#### `DELETE /ads/{id}` - Удаление объявления
```http
DELETE /ads/123
Authorization: Bearer <token>
```

**Ответы:**
- `204 No Content` - Успешно удалено
- `401 Unauthorized` - Не авторизован
- `403 Forbidden` - Не автор объявления
- `404 Not Found` - Объявление не найдено

---

#### `PATCH /ads/{id}/image` - Обновление изображения объявления
```http
PATCH /ads/123/image
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**Параметры формы:**
| Параметр | Тип | Описание | Обязательный |
|----------|-----|----------|--------------|
| image | file | Новое изображение | Да |

---

#### `GET /ads/me` - Получение моих объявлений
```http
GET /ads/me
Authorization: Bearer <token>
```

Возвращает все объявления текущего пользователя в том же формате, что и `GET /ads`.

---

### 💬 **Комментарии**

#### `GET /ads/{id}/comments` - Получение комментариев к объявлению
```http
GET /ads/123/comments
```

**Ответ (`200 OK`):**
```json
{
  "count": 2,
  "results": [
    {
      "author": 2,
      "authorImage": "/images/avatar2.jpg",
      "authorFirstName": "Мария",
      "createdAt": 1672531200000,
      "pk": 456,
      "text": "Отличный товар!"
    }
  ]
}
```

---

#### `POST /ads/{id}/comments` - Добавление комментария
```http
POST /ads/123/comments
Authorization: Bearer <token>
Content-Type: application/json
```

**Тело запроса:**
```json
{
  "text": "Интересный товар, есть вопросы"
}
```

**Ограничения:**
- text: 8-64 символа (обязательное поле)

**Ответ (`200 OK`):**
```json
{
  "author": 1,
  "authorImage": "/images/avatar.jpg",
  "authorFirstName": "Иван",
  "createdAt": 1672531200000,
  "pk": 789,
  "text": "Интересный товар, есть вопросы"
}
```

---

#### `PATCH /ads/{adId}/comments/{commentId}` - Обновление комментария
```http
PATCH /ads/123/comments/789
Authorization: Bearer <token>
Content-Type: application/json
```

**Параметры пути:**
- `adId` - ID объявления
- `commentId` - ID комментария

**Тело запроса:**
```json
{
  "text": "Обновленный текст комментария"
}
```

**Ответы:**
- `200 OK` - Комментарий обновлен
- `401 Unauthorized` - Не авторизован
- `403 Forbidden` - Не автор комментария
- `404 Not Found` - Комментарий не найден

---

#### `DELETE /ads/{adId}/comments/{commentId}` - Удаление комментария
```http
DELETE /ads/123/comments/789
Authorization: Bearer <token>
```

**Ответы:**
- `200 OK` - Успешно удалено
- `401 Unauthorized` - Не авторизован
- `403 Forbidden` - Не автор комментария
- `404 Not Found` - Комментарий не найден

---

## 🏷️ Коды ответов

| Код | Описание | Когда возвращается |
|-----|----------|-------------------|
| 200 | OK | Успешный запрос |
| 201 | Created | Ресурс создан |
| 204 | No Content | Успешно, без тела ответа |
| 400 | Bad Request | Неверные данные запроса |
| 401 | Unauthorized | Требуется аутентификация |
| 403 | Forbidden | Нет прав доступа |
| 404 | Not Found | Ресурс не найден |

---

## 📝 Примеры использования

### Пример 1: Полный цикл работы с объявлением
```bash
# 1. Регистрация
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"username":"test@mail.com","password":"password123","firstName":"Test","lastName":"User","phone":"+7 999 111-22-33","role":"USER"}'

# 2. Вход и получение токена
curl -X POST http://localhost:8080/login \
  -H "Content-Type: application/json" \
  -d '{"username":"test@mail.com","password":"password123"}'

# 3. Создание объявления (с токеном из шага 2)
curl -X POST http://localhost:8080/ads \
  -H "Authorization: Bearer <your_token>" \
  -F "properties={\"title\":\"Телефон\",\"price\":10000,\"description\":\"Новый телефон\"}" \
  -F "image=@phone.jpg"
```

### Пример 2: Работа с комментариями
```bash
# Добавление комментария
curl -X POST http://localhost:8080/ads/123/comments \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"text":"Сколько времени пользовались?"}'

# Получение всех комментариев
curl -X GET http://localhost:8080/ads/123/comments
```

---

## ⚠️ Важные замечания

1. **Размеры файлов:** Ограничения на загрузку изображений определяются в конфигурации приложения
2. **Время жизни токена:** JWT токен имеет ограниченное время жизни (обычно 24 часа)
3. **Валидация:** Все данные проходят валидацию на стороне сервера
4. **Безопасность:** Пароли хранятся в захэшированном виде

---

**← Назад:** [Архитектура]()  
**Вперед →:** [База данных]()

[🏠 На главную]()

Этот файл содержит:
1. Полное описание всех эндпоинтов
2. Примеры запросов и ответов
3. Форматы данных и ограничения
4. Коды ответов
5. Практические примеры использования
6. Навигацию между страницами
