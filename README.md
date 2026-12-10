# Лабораторная работа: REST API для тройки сущностей

[SQLite](https://metanit.com/sql/sqlite/)

## Что необходимо сдать:

- Рабочий Express REST API
- Коллекцию bruno (папка `bruno-collection-<ваша_фамилия>`)

## Часть 1. Тройка сущностей

### 1.1. Выберите схему связей

**Что нужно сделать:**

1. Выберите три сущности из своей предметной области: **A**, **B**, **C**.
2. Зафиксируйте, что B всегда ссылается на A.
3. Выберите, на что ссылается C, — на B или на A. Получится одна из двух схем:

    ```
    Схема 1 (цепочка):     A → B → C
    Схема 2 (развилка):    A → B
                           A → C
    ```

4. Убедитесь, что у каждой сущности есть `id` и `created_at`.
5. У A должен быть `title`.
6. У B должны быть `title`, внешний ключ `<a>_id` и логическое поле (`done`, `active`, `paid`, ...).
7. У C должны быть `title`, внешний ключ `<parent>_id` (это `<b>_id` в схеме 1 или `<a>_id` в схеме 2) и целое поле с ограниченным диапазоном (`rating`, `score`, `quantity`, ...).
8. Оба внешних ключа объявляются с `ON DELETE CASCADE`.
9. Имена таблиц и полей — латиницей, в `snake_case`.
10. Аутентификация в этой работе не нужна. Если в вашей тройке есть пользователь, это обычная сущность без пароля и токенов.
11. Данные придумываете сами; для демонстрации достаточно 3–5 записей.

> Если в предметной области нет логического поля, используйте статус из 2–4 значений (`TEXT` + `CHECK`) и валидируйте его по списку. В примерах ниже используется `done`.

## Часть 2. База данных

### 2.1. Подключение к SQLite

В заготовке файла `db.js` нет. Создайте его.

**Что нужно сделать:**

1. Открывайте БД по абсолютному пути: `path.join(__dirname, 'database.db')`. Путь переопределяется переменной `DB_PATH`.
2. Включите `foreign_keys = ON` и `journal_mode = WAL`.
3. Создайте три таблицы через `CREATE TABLE IF NOT EXISTS`.
4. Поставьте `user_version = 1`.
5. Убедитесь, что повторный запуск не падает и не дублирует таблицы.
6. В `.gitignore` замените `database.db` на `database.db*`, чтобы WAL-файлы тоже не попадали в git.

```js
const path = require('path')
const Database = require('better-sqlite3')

const dbPath = process.env.DB_PATH || path.join(__dirname, 'database.db')
const db = new Database(dbPath)

db.pragma('???')
db.pragma('???')

db.exec(`
    -- TODO: три CREATE TABLE
`)

db.pragma('user_version = 1')

module.exports = db
```

`DB_PATH` переопределяет путь к файлу; `DB_PATH=:memory:` создаёт БД в памяти.

### 2.2. Структура проекта

| Файл            | Назначение                                                   |
| --------------- | ------------------------------------------------------------ |
| `app.js`        | сборка Express-приложения, лог запросов, 404 и error handler |
| `db.js`         | подключение к SQLite и создание схемы                        |
| `server.js`     | запуск сервера и корректное завершение                       |
| `routes/<a>.js` | CRUD сущности A                                              |
| `routes/<b>.js` | CRUD сущности B                                              |
| `routes/<c>.js` | CRUD сущности C                                              |

`<a>`, `<b>`, `<c>` — это заглушки. В реальных именах файлов используйте названия своих таблиц: например, `routes/projects.js`, `routes/tasks.js`, `routes/comments.js`.

В заготовке уже есть `app.js`, `server.js`, `package.json` и `.gitignore`. Файлы `db.js` и `routes/*` создайте сами.

### 2.3. Таблицы

**Что нужно сделать:**

1. Создайте таблицу A.
2. Создайте таблицу B с внешним ключом на A.
3. Создайте таблицу C по выбранной схеме: с внешним ключом на B или на A.
4. Добавьте `CHECK` для логического поля и для целочисленного поля (_если такие есть_).

Минимальный набор полей:

| Таблица | Поля                                                 |
| ------- | ---------------------------------------------------- |
| `<a>`   | `id`, `title`, `created_at`                          |
| `<b>`   | `id`, `<a>_id`, `title`, `done`, `created_at`        |
| `<c>`   | `id`, `<parent>_id`, `title`, `rating`, `created_at` |

Требования к полям:

- `id INTEGER PRIMARY KEY AUTOINCREMENT`;
- `created_at TEXT NOT NULL DEFAULT (datetime('now'))`;
- `title TEXT NOT NULL`;
- внешние ключи `NOT NULL` + `REFERENCES ... ON DELETE CASCADE`;
- у B внешний ключ ссылается на A, у C — на B (схема 1) или на A (схема 2);
- `done INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1))`;
- `rating INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5)`.

Шаблон SQL:

```sql
CREATE TABLE IF NOT EXISTS <a> (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    title      TEXT NOT NULL,
    created_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS <b> (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    <a>_id     INTEGER NOT NULL,
    title      TEXT NOT NULL,
    done       INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1)),
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (<a>_id) REFERENCES <a>(id) ON DELETE CASCADE
);

-- Схема 1: C ссылается на B
CREATE TABLE IF NOT EXISTS <c> (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    <b>_id     INTEGER NOT NULL,
    title      TEXT NOT NULL,
    rating     INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (<b>_id) REFERENCES <b>(id) ON DELETE CASCADE
);

-- Схема 2: C ссылается на A.
-- Удалите таблицу из схемы 1 и раскомментируйте этот блок.
-- CREATE TABLE IF NOT EXISTS <c> (
--     id         INTEGER PRIMARY KEY AUTOINCREMENT,
--     <a>_id     INTEGER NOT NULL,
--     title      TEXT NOT NULL,
--     rating     INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
--     created_at TEXT NOT NULL DEFAULT (datetime('now')),
--     FOREIGN KEY (<a>_id) REFERENCES <a>(id) ON DELETE CASCADE
-- );
```

В готовом коде должна остаться только одна таблица `<c>` — выберите вариант под свою схему.

Для примера с `projects`, `tasks` и `comments` это выглядит так:

```sql
CREATE TABLE IF NOT EXISTS projects (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    title      TEXT NOT NULL,
    created_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS tasks (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    project_id INTEGER NOT NULL,
    title      TEXT NOT NULL,
    done       INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1)),
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE
);
```

Дальше — один из двух вариантов `comments`.

Схема 1, комментарий относится к задаче:

```sql
CREATE TABLE IF NOT EXISTS comments (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    task_id    INTEGER NOT NULL,
    title      TEXT NOT NULL,
    rating     INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE
);
```

Схема 2, комментарий относится к проекту:

```sql
CREATE TABLE IF NOT EXISTS comments (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    project_id INTEGER NOT NULL,
    title      TEXT NOT NULL,
    rating     INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE
);
```

### 2.4. Чистая база и проверка

**Что нужно сделать:**

1. Удалите старую базу.
2. Запустите сервер.
3. Убедитесь, что файл создался сам, таблицы на месте, а `PRAGMA user_version` равен `1`.

```bash
rm -f database.db database.db-wal database.db-shm
npm run dev
```

---

## Часть 3. Ошибки и валидация

В заготовке `app.js` уже есть обработчик, который логирует ошибку и возвращает `500`. Отдельные файлы для проверки данных не нужны: проверяйте данные прямо в роутерах и сразу отвечайте `400` или `404`.

### 3.1. Правила проверки

**Что нужно сделать:**

1. `id` в URL и внешние ключи — положительные целые числа.
2. `title` — строка; после `trim` не пустая и не длиннее 200 символов.
3. `done` — строго `boolean` (не `"true"` и не `1`).
4. `rating` — число, целое, от 1 до 5.
5. При нарушении — `400` и `{ "error": "..." }`.
6. Если сущность не найдена — `404` и `{ "error": "..." }`.

### 3.2. Пример проверки

Проверку `title` можно писать прямо в обработчике:

```js
router.post('/', (req, res) => {
    const rawTitle = req.body?.title

    if (typeof rawTitle !== 'string') {
        return res
            .status(400)
            .json({ error: 'Поле title обязательно и должно быть строкой' })
    }

    const title = rawTitle.trim()

    if (title.length === 0) {
        return res
            .status(400)
            .json({ error: 'Поле title не может быть пустым' })
    }

    if (title.length > 200) {
        return res
            .status(400)
            .json({ error: 'Поле title не должно быть длиннее 200 символов' })
    }

    // дальше — вставка в базу
})
```

Проверка `id`:

```js
const id = Number(req.params.id)

if (!Number.isInteger(id) || id <= 0) {
    return res
        .status(400)
        .json({ error: 'Параметр id должен быть положительным целым числом' })
}
```

Проверка `done`:

```js
if (typeof req.body?.done !== 'boolean') {
    return res
        .status(400)
        .json({ error: 'Поле done должно быть boolean (true или false)' })
}
```

Проверка `rating`:

```js
const rating = req.body?.rating

if (
    typeof rating !== 'number' ||
    !Number.isInteger(rating) ||
    rating < 1 ||
    rating > 5
) {
    return res
        .status(400)
        .json({ error: 'Поле rating должно быть целым числом от 1 до 5' })
}
```

Повторите эти проверки в остальных обработчиках. Если не хотите дублировать код, вынесите функции в начало файла роутера.

### 3.3. Поведение эндпоинта

| Запрос                                               | Ответ |
| ---------------------------------------------------- | ----- |
| `POST /api/<a>` с `{}` или `{"title":"   "}`         | `400` |
| `PATCH /api/<b>/1` с `{"done":"true"}`               | `400` |
| `POST /api/<c>` с `rating` вне диапазона или строкой | `400` |
| Непредвиденная ошибка в обработчике                  | `500` |

Проверки входных данных возвращают `400` прямо из роутера. До `500` доходят только ошибки, которые вы не обработали.

---

## Часть 4. CRUD сущности A

Создайте папку `routes` и файл `routes/<a>.js`. В примерах кода `<a>`, `<b>` и `<c>` — заглушки; замените их на имена своих таблиц.

### 4.1. Подготовленные выражения

**Что нужно сделать:**

1. Подключите `express` и `db`.
2. Опишите подготовленные выражения на уровне модуля: `selectAll`, `selectById`, `insertA`, `updateA`, `deleteA`.

```js
const express = require('express')
const db = require('../db')

const router = express.Router()

const selectAll = db.prepare(
    'SELECT id, title, created_at FROM <a> ORDER BY id',
)
const selectById = db.prepare(
    'SELECT id, title, created_at FROM <a> WHERE id = ?',
)
const insertA = db.prepare('INSERT INTO <a> (title) VALUES (?)')
const updateA = db.prepare('UPDATE <a> SET title = ? WHERE id = ?')
const deleteA = db.prepare('DELETE FROM <a> WHERE id = ?')
```

### 4.2. Пять маршрутов

**Что нужно сделать:**

1. `GET /api/<a>` — `200` и массив.
2. `POST /api/<a>` — тело `{ "title": "..." }`, ответ `201` и созданный объект.
3. `GET /api/<a>/:id` — `200` или `404`.
4. `PATCH /api/<a>/:id` — тело `{ "title": "..." }`, ответ `200` и обновлённый объект.
5. `DELETE /api/<a>/:id` — `204` без тела.

```js
router.get('/', (req, res) => {
    res.json(selectAll.all())
})

router.post('/', (req, res) => {
    const rawTitle = req.body?.title

    if (typeof rawTitle !== 'string') {
        return res
            .status(400)
            .json({ error: 'Поле title обязательно и должно быть строкой' })
    }

    const title = rawTitle.trim()

    if (title.length === 0) {
        return res
            .status(400)
            .json({ error: 'Поле title не может быть пустым' })
    }

    if (title.length > 200) {
        return res
            .status(400)
            .json({ error: 'Поле title не должно быть длиннее 200 символов' })
    }

    const { lastInsertRowid } = insertA.run(title)

    res.status(201).json(selectById.get(lastInsertRowid))
})

router.get('/:id', (req, res) => {
    const id = Number(req.params.id)

    if (!Number.isInteger(id) || id <= 0) {
        return res.status(400).json({
            error: 'Параметр id должен быть положительным целым числом',
        })
    }

    const row = selectById.get(id)

    if (!row) {
        return res
            .status(404)
            .json({ error: `Сущность A с id=${id} не найдена` })
    }

    res.json(row)
})

// TODO: PATCH /:id и DELETE /:id
```

В `PATCH` проверьте `id`, затем `title` по правилам из части 3 и верните `404`, если строки нет. В `DELETE` проверьте `id` и верните `404`, если строки нет.

Все запросы — только через `db.prepare(...)`. Не склеивайте SQL строками.

### 4.3. Подключение роутера

**Что нужно сделать:** добавьте в `app.js` строку `app.use("/api/<a>", aRouter)`. В конце каждого файла роутера не забудьте `module.exports = router`.

**Поведение эндпоинта:**

- `GET /api/<a>` — `200`;
- `POST /api/<a>` с пустым `title` — `400`;
- `GET /api/<a>/:id` с несуществующим `id` — `404`;
- `DELETE /api/<a>/:id` — `204` и каскадное удаление B и C;
- непредвиденная ошибка — `500`.

---

## Часть 5. CRUD сущности B

Создайте файл `routes/<b>.js`. Подключите `express` и `db` так же, как в части 4.

### 5.1. Преобразование `done`

**Что нужно сделать:**

1. В ответах B заменяйте `done` из `0/1` на `boolean`.
2. Для одной строки используйте `{ ...row, done: Boolean(row.done) }`.
3. Для списка используйте `.map((row) => ({ ...row, done: Boolean(row.done) }))`.
4. Отдельный файл не нужен — делайте это прямо в роутере.

```js
const row = selectById.get(id)

res.json({ ...row, done: Boolean(row.done) })
```

```js
res.json(selectAll.all().map((row) => ({ ...row, done: Boolean(row.done) })))
```

### 5.2. Создание B

**Что нужно сделать:**

1. Опишите подготовленные выражения для B и отдельное выражение для проверки A.
2. В `POST` принимайте `{ "<a>_id": 1, "title": "..." }`.
3. Если A не существует, возвращайте `404`.
4. Поле `done` при создании не передаётся и получает значение `0`.
5. Верните `201` и объект с `done: false`.

> В примере ниже поле называется `project_id`. Замените его на `<a>_id` своей сущности A.

```js
const selectParent = db.prepare("SELECT id FROM <a> WHERE id = ?")

router.post("/", (req, res) => {
    const aId = Number(req.body?.project_id)

    if (!Number.isInteger(aId) || aId <= 0) {
        return res.status(400).json({ error: "Параметр project_id должен быть положительным целым числом" })
    }

    const parent = selectParent.get(aId)

    if (!parent) {
        return res.status(404).json({ error: `Проект с id=${aId} не найден` })
    }

    const title = ??? // проверьте title по правилам из части 3

    const { lastInsertRowid } = insertB.run(aId, title)
    const row = selectById.get(lastInsertRowid)

    res.status(201).json({ ...row, done: Boolean(row.done) })
})
```

### 5.3. Чтение, обновление, удаление

**Что нужно сделать:**

1. `GET /api/<b>` и `GET /api/<b>/:id` возвращают B с `done: boolean`.
2. `PATCH /api/<b>/:id` принимает `title` и/или `done`.
3. Если не передано ни одного поля — `400`.
4. Если `done` передан, проверьте, что это строго `boolean`.
5. Если `title` передан, проверьте его по правилам из части 3.
6. Если поле не передано, сохраняйте старое значение.
7. `DELETE /api/<b>/:id` возвращает `204`.

Логика `PATCH`:

```js
router.patch("/:id", (req, res) => {
    const id = Number(req.params.id)

    if (!Number.isInteger(id) || id <= 0) {
        return res.status(400).json({ error: "Параметр id должен быть положительным целым числом" })
    }

    const row = selectById.get(id)

    if (!row) {
        return res.status(404).json({ error: `Сущность B с id=${id} не найдена` })
    }

    const body = req.body ?? {}
    const hasTitle = Object.prototype.hasOwnProperty.call(body, "title")
    const hasDone = Object.prototype.hasOwnProperty.call(body, "done")

    if (!hasTitle && !hasDone) {
        return res.status(400).json({ error: "Передайте хотя бы одно поле: title или done" })
    }

    if (hasDone && typeof body.done !== "boolean") {
        return res.status(400).json({ error: "Поле done должно быть boolean (true или false)" })
    }

    const title = hasTitle ? ??? : row.title
    const done = hasDone ? (body.done ? 1 : 0) : row.done

    updateB.run(title, done, id)
    const updated = selectById.get(id)

    res.json({ ...updated, done: Boolean(updated.done) })
})
```

**Поведение эндпоинта:**

- `GET /api/<b>` и `GET /api/<b>/:id` — `200`;
- `POST /api/<b>` с несуществующим A — `404`;
- `PATCH /api/<b>/:id` с `{"done":true}` — `200` и `"done": true`;
- `PATCH` с пустым телом или `done` не `boolean` — `400`;
- `DELETE /api/<b>/:id` — `204`; в схеме 1 удаляет C, в схеме 2 C остаётся;
- непредвиденная ошибка — `500`.

---

## Часть 6. CRUD сущности C

Создайте файл `routes/<c>.js`. Подключите `express` и `db` так же, как в части 4.

### 6.1. Создание C

**Что нужно сделать:**

1. Опишите подготовленные выражения для C и отдельное выражение для проверки родителя.
2. Проверяйте родителя: B в схеме 1 или A в схеме 2.
3. Если родителя нет — `404`.
4. В `POST` принимайте `{ "<parent>_id": 1, "title": "...", "rating": 5 }`.
5. Все три поля обязательны: `title` и `rating` проверяются по правилам из части 3.

В схеме 1 вместо `<parent>_id` используется `<b>_id`, в схеме 2 — `<a>_id`. В примере ниже поле называется `task_id`; в схеме 2 замените его на `project_id` и поменяйте таблицу в `selectParent`.

```js
const selectParent = db.prepare("SELECT id FROM <b> WHERE id = ?")

router.post("/", (req, res) => {
    const parentId = Number(req.body?.task_id)

    if (!Number.isInteger(parentId) || parentId <= 0) {
        return res.status(400).json({ error: "Параметр task_id должен быть положительным целым числом" })
    }

    if (!selectParent.get(parentId)) {
        return res.status(404).json({ error: `Родитель с id=${parentId} не найден` })
    }

    const title = ??? // проверьте title по правилам из части 3

    const rating = req.body?.rating

    if (typeof rating !== "number" || !Number.isInteger(rating) || rating < 1 || rating > 5) {
        return res.status(400).json({ error: "Поле rating должно быть целым числом от 1 до 5" })
    }

    const { lastInsertRowid } = insertC.run(parentId, title, rating)

    res.status(201).json(selectById.get(lastInsertRowid))
})
```

### 6.2. Чтение, обновление, удаление

**Что нужно сделать:**

1. `GET /api/<c>` и `GET /api/<c>/:id` возвращают C.
2. `PATCH /api/<c>/:id` принимает `title` и/или `rating`.
3. Если не передано ни одного поля — `400`.
4. Если `rating` передан, проверьте, что это целое число от 1 до 5.
5. Если `title` передан, проверьте его по правилам из части 3.
6. Если поле не передано, сохраняйте старое значение.
7. `DELETE /api/<c>/:id` возвращает `204`.

`rating` хранится как целое число и возвращается числом. Отдельная сериализация не нужна.

**Поведение эндпоинта:**

- `GET /api/<c>` и `GET /api/<c>/:id` — `200`;
- `POST /api/<c>` с несуществующим родителем — `404`;
- `POST` или `PATCH` с `rating` вне диапазона или строкой — `400`;
- `PATCH {}` — `400`;
- `DELETE /api/<c>/:id` — `204`;
- непредвиденная ошибка — `500`.

---

## Часть 7. Сборка приложения

### 7.1. `app.js`

В заготовке уже есть `express.json()`, логгер, `GET /api` и обработчик `404`. Добавьте только подключение трёх роутеров.

**Что нужно сделать:**

1. Проверьте, что `express.json()` и логгер на месте.
2. Подключите три роутера до обработчика `404`.
3. Убедитесь, что `404` стоит после всех маршрутов.

```js
const aRouter = require('./routes/<a>')
const bRouter = require('./routes/<b>')
const cRouter = require('./routes/<c>')

app.use('/api/<a>', aRouter)
app.use('/api/<b>', bRouter)
app.use('/api/<c>', cRouter)
```

```js
app.use((req, res) => {
    res.status(404).json({ error: `Маршрут ${req.originalUrl} не найден` })
})
```

Порядок важен: `404` ставится после всех маршрутов, error handler — самым последним.

---

## Эндпоинты

Все эндпоинты публичные: аутентификация в этой работе не требуется. Базовый URL: `http://ваш-кодспейс-юрл-3000.dev`. Тело запросов и ответов — JSON. Поля — в `snake_case`, как в базе. В путях `<a>`, `<b>`, `<c>` — заглушки; замените их на имена своих таблиц.

Ошибки всегда в одном формате:

```json
{ "error": "Проект с id=42 не найден" }
```

### 1. Проверка сервиса

**GET** `/api`

**Ответ (успех):**

```json
{ "message": "Service is healthy" }
```

**Возможные ошибки:** —

### 2. Список A

**GET** `/api/<a>`

**Ответ (успех):** `200` и массив.

```json
[{ "id": 1, "title": "Учёба", "created_at": "2026-12-10 10:00:00" }]
```

**Возможные ошибки:** —

### 3. Создание A

**POST** `/api/<a>`

**Тело запроса:**

```json
{ "title": "Учёба" }
```

**Ответ (успех):** `201`.

```json
{ "id": 1, "title": "Учёба", "created_at": "2026-12-10 10:00:00" }
```

**Возможные ошибки:**

- `400` — `title` не передан, не строка, пустой или длиннее 200 символов.

### 4. Одна A

**GET** `/api/<a>/:id`

**Ответ (успех):** `200`.

```json
{ "id": 1, "title": "Учёба", "created_at": "2026-12-10 10:00:00" }
```

**Возможные ошибки:**

- `400` — `id` не положительное целое число;
- `404` — сущность не найдена.

### 5. Обновление A

**PATCH** `/api/<a>/:id`

**Тело запроса:**

```json
{ "title": "Новое название" }
```

**Ответ (успех):** `200` с обновлённым объектом.

**Возможные ошибки:**

- `400` — `title` не передан или неверного типа;
- `404` — сущность не найдена.

### 6. Удаление A

**DELETE** `/api/<a>/:id`

**Ответ (успех):** `204` без тела.

**Возможные ошибки:**

- `400` — `id` не положительное целое число;
- `404` — сущность не найдена.

Удаление A каскадно удаляет B и C.

### 7. Список B

**GET** `/api/<b>`

**Ответ (успех):** `200` и массив.

```json
[
    {
        "id": 1,
        "project_id": 1,
        "title": "Сделать лабораторную",
        "done": false,
        "created_at": "2026-12-10 10:05:00"
    }
]
```

**Возможные ошибки:** —

### 8. Создание B

**POST** `/api/<b>`

**Тело запроса:**

```json
{ "project_id": 1, "title": "Сделать лабораторную" }
```

Поле `project_id` — это `<a>_id` вашей сущности A.

**Ответ (успех):** `201`.

```json
{
    "id": 1,
    "project_id": 1,
    "title": "Сделать лабораторную",
    "done": false,
    "created_at": "2026-12-10 10:05:00"
}
```

**Возможные ошибки:**

- `400` — `<a>_id` или `title` неверного типа;
- `404` — сущность A не найдена.

### 9. Одна B

**GET** `/api/<b>/:id`

**Ответ (успех):** `200`.

```json
{
    "id": 1,
    "project_id": 1,
    "title": "Сделать лабораторную",
    "done": false,
    "created_at": "2026-12-10 10:05:00"
}
```

**Возможные ошибки:**

- `400` — `id` не положительное целое число;
- `404` — сущность не найдена.

### 10. Обновление B

**PATCH** `/api/<b>/:id`

**Тело запроса:** `title` и/или `done`.

```json
{ "done": true }
```

**Ответ (успех):** `200` с обновлённым объектом.

```json
{
    "id": 1,
    "project_id": 1,
    "title": "Сделать лабораторную",
    "done": true,
    "created_at": "2026-12-10 10:05:00"
}
```

**Возможные ошибки:**

- `400` — пустое тело, `title` неверного типа или `done` не `boolean`;
- `404` — сущность не найдена.

### 11. Удаление B

**DELETE** `/api/<b>/:id`

**Ответ (успех):** `204` без тела.

**Возможные ошибки:**

- `400` — `id` не положительное целое число;
- `404` — сущность не найдена.

В схеме 1 удаление B каскадно удаляет C. В схеме 2 C остаётся, пока существует A.

### 12. Список C

**GET** `/api/<c>`

**Ответ (успех):** `200` и массив.

```json
[
    {
        "id": 1,
        "task_id": 1,
        "title": "Проверить оформление",
        "rating": 5,
        "created_at": "2026-12-10 10:10:00"
    }
]
```

В схеме 2 вместо `task_id` в объекте будет `project_id`.

**Возможные ошибки:** —

### 13. Создание C

**POST** `/api/<c>`

**Тело запроса:** в схеме 1 — `task_id`, в схеме 2 — `project_id`.

Схема 1, C ссылается на B:

```json
{ "task_id": 1, "title": "Проверить оформление", "rating": 5 }
```

Схема 2, C ссылается на A:

```json
{ "project_id": 1, "title": "Проверить оформление", "rating": 5 }
```

**Ответ (успех):** `201`.

```json
{
    "id": 1,
    "task_id": 1,
    "title": "Проверить оформление",
    "rating": 5,
    "created_at": "2026-12-10 10:10:00"
}
```

**Возможные ошибки:**

- `400` — родитель, `title` или `rating` неверного типа, `rating` вне диапазона;
- `404` — родитель не найден.

### 14. Одна C

**GET** `/api/<c>/:id`

**Ответ (успех):** `200`.

```json
{
    "id": 1,
    "task_id": 1,
    "title": "Проверить оформление",
    "rating": 5,
    "created_at": "2026-12-10 10:10:00"
}
```

**Возможные ошибки:**

- `400` — `id` не положительное целое число;
- `404` — сущность не найдена.

### 15. Обновление C

**PATCH** `/api/<c>/:id`

**Тело запроса:** `title` и/или `rating`.

```json
{ "rating": 4 }
```

**Ответ (успех):** `200` с обновлённым объектом.

**Возможные ошибки:**

- `400` — пустое тело, `title` неверного типа или `rating` вне диапазона;
- `404` — сущность не найдена.

### 16. Удаление C

**DELETE** `/api/<c>/:id`

**Ответ (успех):** `204` без тела.

**Возможные ошибки:**

- `400` — `id` не положительное целое число;
- `404` — сущность не найдена.

---

## Структура данных

### Сущность A

```json
{
    "id": 1,
    "title": "Учёба",
    "created_at": "2026-12-10 10:00:00"
}
```

### Сущность B

```json
{
    "id": 1,
    "project_id": 1,
    "title": "Сделать лабораторную",
    "done": false,
    "created_at": "2026-12-10 10:05:00"
}
```

`done` в JSON — `boolean`, в базе — `0/1`.

### Сущность C

```json
{
    "id": 1,
    "task_id": 1,
    "title": "Проверить оформление",
    "rating": 5,
    "created_at": "2026-12-10 10:10:00"
}
```

В схеме 2 вместо `task_id` будет `project_id`.

---

## Коды ошибок

- `200` — успешный запрос;
- `201` — сущность создана;
- `204` — удаление, ответ без тела;
- `400` — неверный `id`, пустой `title`, неверный тип `done`, `rating` вне диапазона, пустой `PATCH`, битый JSON;
- `404` — сущность или родитель не найдены;
- `500` — внутренняя ошибка сервера.

# Как сдавать

- Создайте форк репозитория `31ISR/up09-database-lab` в организации `31ISR` с названием `up09-database-вашафамилия` (или используйте организацию, которую указал преподаватель).
- Работайте в ветке `wip`.
- Зафиксируйте изменения в своём репозитории.
- Создайте pull request из ветки `wip` в ветку `main` и укажите `ktkv419` как reviewer.
- Не мержите PR сами — это сделает преподаватель после проверки.
