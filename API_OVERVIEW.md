# Технічний огляд API — FitPulse REST API

Документація описує базові REST API endpoints для взаємодії мобільного застосунку **FitPulse** із серверною частиною (отримання списку програм, збереження результатів тренувань та отримання статистики користувача).

* **Базовий URL:** `https://api.fitpulse.app/v1`
* **Формат даних:** `application/json`
* **Авторизація:** Заголовок `Authorization: Bearer <access_token>`

---

## Список Endpoints

### 1. Отримання списку програм тренувань

* **Метод та шлях:** `GET /workouts/programs`
* **Призначення:** Повертає список доступних програм тренувань з урахуванням фільтра за рівнем складності.

**Приклад запиту:**
```http
GET /v1/workouts/programs?level=beginner HTTP/1.1
Host: api.fitpulse.app
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Приклад успішної відповіді (200 OK):JSON{
  "status": "success",
  "count": 2,
  "data": [
    {
      "id": "prog_101",
      "title": "Базовий старт вдома",
      "level": "beginner",
      "duration_weeks": 4,
      "workouts_per_week": 3
    },
    {
      "id": "prog_102",
      "title": "Здорова спина та постава",
      "level": "beginner",
      "duration_weeks": 6,
      "workouts_per_week": 2
    }
  ]
}
2. Збереження завершеного тренуванняМетод та шлях: POST /workouts/logsПризначення: Записує результати проведеного тренування (виконані вправи, робочі ваги, тривалість) в історію користувача.Приклад запиту:HTTPPOST /v1/workouts/logs HTTP/1.1
Host: api.fitpulse.app
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "program_id": "prog_101",
  "duration_minutes": 45,
  "calories_burned": 320,
  "exercises": [
    {
      "exercise_id": "ex_12",
      "name": "Присідання з власною вагою",
      "sets": [
        { "reps": 15, "weight_kg": 0 },
        { "reps": 15, "weight_kg": 0 }
      ]
    }
  ]
}
Приклад успішної відповіді (201 Created):JSON{
  "status": "created",
  "log_id": "log_9845",
  "message": "Тренування успішно збережено",
  "current_streak_days": 4
}
3. Отримання статистики прогресу користувачаМетод та шлях: GET /users/{userId}/statsПризначення: Повертає зведену статистику тренувань за поточний місяць.Приклад запиту:HTTPGET /v1/users/42/stats HTTP/1.1
Host: api.fitpulse.app
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Приклад відповіді при помилці (404 Not Found):JSON{
  "status": "error",
  "code": 404,
  "message": "Користувача з вказаним ID не знайдено"
}
Коди відповідей та помилок HTTPКод статусуНазваОпис ситуації200OKЗапит виконано успішно, дані повернуто у тілі відповіді.201CreatedНовий запис (наприклад, лог тренування) успішно створено.400Bad RequestНекоректний формат JSON або пропущені обов'язкові поля (наприклад, від'ємна вага).401UnauthorizedВідсутній або прострочений токен авторизації користувача.404Not FoundЗапитувану програму тренувань або профіль користувача не знайдено.500Internal Server ErrorВнутрішня помилка сервера або тимчасова недоступність бази даних.
