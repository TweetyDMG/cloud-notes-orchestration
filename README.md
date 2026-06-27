# Приложение для заметок (Notes App) — контейнеризация и оркестрация

Трёхкомпонентное веб-приложение для создания и управления заметками, упакованное в Docker-контейнеры и развёрнутое в кластере Kubernetes (minikube). Проект демонстрирует полный жизненный цикл: от Dockerfile с multistage-сборкой до rolling update, autoscaling (HPA) и SecurityContext в production-подобном окружении.

Репозиторий — исполнение курсового проекта по дисциплине «Облачные технологии».

## 🛠 Технологический стек

### Языки и рантаймы
- **Node.js 22** (Alpine) — серверный JavaScript-рантайм для backend
- **Express 4.21** — минималистичный веб-фреймворк для REST API
- **PostgreSQL 17** (Alpine) — реляционная СУБД
- **Nginx 1.27** (Alpine) — статический веб-сервер + reverse proxy

### Инфраструктура и DevOps
- **Docker** — контейнеризация (multi-stage build, HEALTHCHECK, .dockerignore)
- **Docker Compose** — локальная оркестрация трёх сервисов (backend, frontend, db)
- **Kubernetes** (minikube) — оркестрация в кластере
- **Kubernetes Resources** — Deployment, Service (ClusterIP), ConfigMap, Secret, PVC, Ingress, HPA, SecurityContext
- **Trivy** — сканирование контейнерных образов на уязвимости

## 🚀 Ключевой функционал

### Бизнес-логика (backend)
- **CRUD заметок** — создание, чтение, удаление текстовых заметок с заголовком и содержимым
- **Сортировка** — заметки возвращаются по дате создания (новые сверху)
- **Health-check** — эндпоинт `/api/health` для инфраструктурных проверок liveness/readiness

### Инфраструктура
- **Автоматическое создание схемы БД** — таблица `notes` создаётся при старте backend (retry loop до 30 сек)
- **Параметризованные SQL-запросы** — защита от SQL-инъекций через плейсхолдеры `$1`, `$2`
- **Reverse proxy** — nginx направляет `/api/*` запросы на backend, устраняя CORS в production
- **Масштабирование** — HPA от 2 до 5 подов по CPU при 50% утилизации
- **Отказоустойчивость** — rolling update, автоматическое восстановление подов, liveness/readiness probes
- **Безопасность** — непривилегированный пользователь (`USER node`/`runAsNonRoot`), SecurityContext (readOnlyRootFilesystem, no privilege escalation), сканирование Trivy

### Frontend
- SPA на ванильном JavaScript (без фреймворков) с экранированием XSS через DOM API
- Адаптивный интерфейс (max-width контейнер, корректное отображение на мобильных)
- Индикатор состояния доступа к API (живой/недоступен)

## 📁 Архитектура и структура данных

### Схема БД
```sql
notes
├── id         SERIAL PRIMARY KEY       — автоинкрементный идентификатор
├── title      TEXT NOT NULL             — заголовок заметки (обязателен)
├── content    TEXT NOT NULL DEFAULT ''  — содержимое заметки
└── created_at TIMESTAMP DEFAULT NOW()   — дата и время создания
```

### Архитектура взаимодействия компонентов

```
         Браузер               Docker Compose / Kubernetes
      ┌─────────────┐         ┌───────────────────────────────────┐
      │  Пользователь│──HTTP──>│  ┌──────────┐    /api/*    ┌──────┐│
      │  (80/tcp)   │<──HTTP──│  │  frontend │───────────>│backend││
      └─────────────┘         │  │ (nginx)   │<───────────│:8000 ││
                              │  └──────────┘  reverse    └──┬───┘│
                              │                proxy         │    │
                              │                          ┌───┴───┐│
                              │                          │  db   ││
                              │                          │:5432  ││
                              │                          └───────┘│
                              └───────────────────────────────────┘
```

### Структура проекта

```
cloud-notes-orchestration/
├── .env.example                 # Пример переменных окружения
├── .gitignore                   # Игнорируемые файлы (node_modules, .env, screenshots…)
├── docker-compose.yml           # Локальный запуск (3 сервиса)
├── README.md                    # Документация
│
├── app/                         # Исходный код приложения
│   ├── backend/
│   │   ├── .dockerignore
│   │   ├── Dockerfile           # Multi-stage: deps → runtime
│   │   ├── app.js               # Express REST API
│   │   └── package.json
│   └── frontend/
│       ├── .dockerignore
│       ├── Dockerfile           # nginx + статика
│       ├── index.html           # SPA-клиент
│       └── nginx.conf           # reverse-proxy на backend:8000
│
├── docs/                        # Документация курсовой работы
│   ├── req.md                   # Задание на курсовой проект
│   └── report.md                # Пояснительная записка
│
└── app/k8s/                     # Манифесты Kubernetes
    ├── backend/
    │   ├── configmap.yaml       # DB_HOST, DB_PORT, DB_NAME, DB_USER
    │   ├── deployment.yaml      # 2 реплики + initContainer + SecurityContext
    │   ├── hpa.yaml             # Автоскалирование (CPU 50%)
    │   └── service.yaml         # ClusterIP :8000
    ├── db/
    │   ├── deployment.yaml      # 1 реплика + PVC
    │   ├── pvc.yaml             # 1 GiB, ReadWriteOnce
    │   └── service.yaml         # ClusterIP :5432
    ├── frontend/
    │   ├── deployment.yaml      # 2 реплики + emptyDir для nginx
    │   └── service.yaml         # ClusterIP :80
    ├── ingress.yaml             # nginx Ingress (rewrite-target)
    └── secrets.yaml             # Пароль БД (base64)
```

## 💻 Локальное развертывание

### Предварительные требования
- Docker Engine ≥ 24.x + Docker Compose ≥ 2.x
- (Опционально) minikube ≥ 1.34 и kubectl

### 1. Клонирование
```bash
git clone <repo-url>
cd cloud-notes-orchestration
```

### 2. Настройка переменных окружения
Скопируйте `.env.example` и отредактируйте при необходимости:
```bash
cp .env.example .env
```

Минимальное содержимое `.env`:
```ini
DB_NAME=notes_db
DB_USER=postgres
DB_PASSWORD=notes
```

### 3. Запуск через Docker Compose
```bash
# Сборка и запуск всех сервисов
docker compose up --build -d

# Проверка состояния
docker compose ps
docker compose logs -f

# Открыть в браузере: http://localhost
```

### 4. Остановка
```bash
docker compose down -v   # -v удалит том с данными БД
```

### 5. Развёртывание в minikube (опционально)
```bash
# Запуск кластера
minikube start --cpus=4 --memory=4096

# Загрузка образов в minikube
eval $(minikube docker-env)
docker compose build
minikube image load notes-backend:1.0
minikube image load notes-frontend:1.0

# Применение манифестов
kubectl apply -f app/k8s/db/
kubectl apply -f app/k8s/backend/
kubectl apply -f app/k8s/frontend/
kubectl apply -f app/k8s/ingress.yaml

# Включить Ingress-аддон
minikube addons enable ingress

# Получить URL
minikube service frontend --url
```

## 🔌 Эндпоинты API

| Метод | Путь | Описание | Доступ |
|-------|------|----------|--------|
| `GET` | `/api/health` | Проверка работоспособности + доступности БД | Публичный (инфраструктурный) |
| `GET` | `/api/notes` | Получить все заметки (сорт. по дате DESC) | Публичный |
| `POST` | `/api/notes` | Создать заметку (`{ "title": "...", "content": "..." }`) | Публичный |
| `DELETE` | `/api/notes/:id` | Удалить заметку по ID | Публичный |

> Swagger/OpenAPI спецификация отсутствует — приложение учебное, имеет 4 эндпоинта. Все эндпоинты принимают и возвращают JSON (кроме health-check).

### Пример запроса (curl)
```bash
# Создать заметку
curl -X POST http://localhost/api/notes \
  -H "Content-Type: application/json" \
  -d '{"title": "Купить продукты", "content": "Молоко, хлеб, яйца"}'

# Получить список
curl http://localhost/api/notes

# Проверить здоровье
curl http://localhost/api/health
```

---

> Проект выполнен в рамках курса «Облачные технологии».  
> Студент: А.Ю. Рогачев, группа ИСТ-231.  
> Руководитель: Н.А. Рындин.
