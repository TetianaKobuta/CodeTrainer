# CodeTrainer

**CodeTrainer** - вебплатформа для навчання програмування в школі. Вчитель створює курси
й завдання на Python або JavaScript, а учні розв'язують їх прямо в браузері.
Рішення автоматично перевіряються на прихованих тестах, і учень одразу бачить результат.

## Можливості

- реєстрація з ролями: учень, вчитель, адміністратор; підтвердження нових акаунтів;
- курси з кодом доступу, прив'язка курсу до класів;
- завдання з вхідними параметрами, прихованими тестами, незмінним заголовком коду
  і перевіркою тестів на еталонному рішенні;
- редактор коду (Monaco) з запуском і перевіркою рішення;
- виконання коду учнів в ізольованій пісочниці (Docker або Judge0)
  з обмеженням часу і пам'яті;
- журнал оцінок, статистика курсу, коментарі вчителя до рішень;
- скидання пароля через електронну пошту;
- темна і світла теми інтерфейсу.

## Технології

| Частина | Технології |
|---|---|
| Фронтенд | React, React Router, Tailwind CSS, Monaco Editor, Axios |
| Бекенд | Python, FastAPI, Uvicorn, bcrypt |
| База даних | MySQL 8 |
| Пісочниця | Docker або Judge0 |
| Розгортання | Docker Compose, Nginx, Terraform (Azure), GitHub Codespaces |
| Тести | pytest, Jest, React Testing Library |

## Структура проєкту

```
code-trainer/
├── backend/                  серверна частина (FastAPI)
│   ├── main.py               усі API-запити: користувачі, курси, завдання, рішення, журнал;
│   │                         створення таблиць бази даних під час запуску
│   ├── code_runner.py        запуск коду учня в пісочниці (docker / judge0 / local)
│   ├── task_tests.py         розбір тестів завдання і порівняння результату з очікуваним
│   ├── mailer.py             надсилання листів для скидання пароля
│   ├── create_admin.py       створення адміністратора
│   ├── seed_demo.py          заповнення бази демонстраційними даними
│   ├── .env.example          приклад налаштувань (база, пісочниця, пошта)
│   ├── requirements.txt      залежності Python
│   ├── tests/                модульні тести (pytest)
│   └── perf/load_test.py     навантажувальний тест працюючого сервера
├── frontend/myapp/           клієнтська частина (React)
│   └── src/
│       ├── App.js            маршрути сторінок
│       ├── config.js         адреса бекенду
│       ├── auth.js           збереження сесії користувача
│       ├── services/api.js   запити до бекенду
│       ├── pages/            сторінки: вхід, реєстрація, курси, розв'язання завдання,
│       │                     журнал, статистика, панель адміністрування
│       ├── components/       форма завдання, скидання пароля
│       └── __tests__/        тести інтерфейсу (Jest)
├── deploy/
│   ├── local/                Docker Compose: MySQL + бекенд + Nginx + посилання Cloudflare
│   ├── azure/                скрипти встановлення й оновлення на сервері Ubuntu
│   ├── terraform/            створення віртуальної машини в Azure
│   └── codespaces/           запуск у GitHub Codespaces
├── judge0/                   власний сервер Judge0 (необов'язково)
├── start.bat / stop.bat      запуск і зупинка на Windows через Docker Desktop
├── create_admin.bat          створення адміністратора (Docker)
└── demo_data.bat             демонстраційні дані (Docker)
```

## Запуск локально

### Спосіб 1. Через Docker (найпростіший)

Потрібен лише [Docker Desktop](https://www.docker.com/products/docker-desktop/).

1. Запустіть Docker Desktop і дочекайтеся напису «Engine running».
2. Запустіть `start.bat` у корені проєкту (перший запуск триває 5-10 хвилин).
   Або з терміналу:
   ```bash
   docker compose -f deploy/local/docker-compose.yml up -d --build
   ```
3. Відкрийте http://localhost:8080
4. Створіть адміністратора: `create_admin.bat`.
5. За бажанням заповніть базу демонстраційними даними: `demo_data.bat`.

Зупинка: `stop.bat` (дані зберігаються).

### Спосіб 2. Без Docker (для розробки)

Потрібні: Python 3.11+, Node.js 18+, MySQL 8 (наприклад, з XAMPP).

**1. База даних.** Запустіть MySQL і створіть базу (таблиці створяться автоматично):

```sql
CREATE DATABASE codetrainer CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

**2. Бекенд** (у першому терміналі):

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

У файлі `backend/.env` вкажіть режим пісочниці `CODE_RUNNER=local`
(або `docker`, якщо запущено Docker Desktop) і за потреби дані доступу до MySQL.
Потім:

```bash
uvicorn main:app --reload
```

Бекенд працює на http://127.0.0.1:8000 (документація API: http://127.0.0.1:8000/docs).

**3. Фронтенд** (у другому терміналі):

```bash
cd frontend/myapp
npm install
npm start
```

Сайт відкриється на http://localhost:3000

**4. Адміністратор і демо-дані** (у терміналі бекенду, з активованим venv):

```bash
python create_admin.py
python seed_demo.py
```

`seed_demo.py` видаляє всі дані й створює демонстраційні курси, завдання та користувачів.
Паролі: `admin123` (admin), `teacher123` (olena_teacher, ihor_teacher),
`student123` (учні, наприклад anna_koval).

> Режим `CODE_RUNNER=local` запускає код без ізоляції, тому підходить лише для розробки.

## Тести

```bash
cd backend
pip install -r requirements-dev.txt
pytest
```

```bash
cd frontend/myapp
npm test
```

Тести бекенду не потребують MySQL: замість неї використовується тимчасова база SQLite.

## Розгортання на сервері

- **Azure (Terraform):** див. [deploy/terraform/README.md](deploy/terraform/README.md).
- **Сервер Ubuntu вручну:** `deploy/azure/setup.sh`.
- **GitHub Codespaces:** Code → Codespaces → Create codespace, сайт запуститься автоматично.
