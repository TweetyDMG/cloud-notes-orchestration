# Cloud Notes Orchestration — Контейнеризация и оркестрация веб-приложения заметок

Трёхкомпонентное веб-приложение для создания и управления заметками, упакованное в Docker-контейнеры и развёрнутое в кластере Kubernetes (minikube). Проект демонстрирует полный жизненный цикл: от Dockerfile с multistage-сборкой до rolling update, autoscaling (HPA) и SecurityContext в production-подобном окружении. Исполнение курсового проекта по дисциплине «Облачные технологии».

---

## 🛠 Технологический стек

При проектировании архитектуры приложения упор делался на масштабируемость и надежность хранения данных.

*   **Язык разработки:** JavaScript (Node.js 22)
*   **Фреймворки:** Express 4.21
*   **Базы данных:** PostgreSQL 17 (Alpine)
*   **Кэширование и очереди:** не используются
*   **Контейнеризация и DevOps:** Docker (multi-stage build, HEALTHCHECK), Docker Compose, Kubernetes (minikube)
*   **Инструменты тестирования:** Trivy (сканирование образов)

---

## 🚀 Ключевой функционал

Система оцифровывает и автоматизирует следующие бизнес-процессы:

*   **Управление заметками:** CRUD — создание, чтение, удаление текстовых заметок с заголовком и содержимым
*   **Автоматизация логики:** Сортировка по дате создания (новые сверху), health-check эндпоинт `/api/health`
*   **Интеграции:** Reverse proxy nginx → backend, параметризованные SQL-запросы (защита от SQL-инъекций)
*   **Валидация и безопасность:** Непривилегированный пользователь (`USER node`), SecurityContext (readOnlyRootFilesystem, no privilege escalation)

---

## 📁 Архитектура и структура проекта

В проекте используется трёхкомпонентная архитектура (frontend + backend + database) с reverse proxy. Это обеспечивает независимость компонентов и упрощает масштабирование.

```text
cloud-notes-orchestration/
├── .env.example                 # Пример переменных окружения
├── .gitignore                   # Игнорируемые файлы
├── docker-compose.yml           # Локальный запуск (3 сервиса)
├── README.md                    # Текущая документация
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
├── docs/                        # Документация курсовой работы
│   ├── req.md                   # Задание на курсовой проект
│   └── report.md                # Пояснительная записка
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

### Архитектура взаимодействия компонентов

```
Браузер               Docker Compose / Kubernetes
┌─────────────┐      ┌───────────────────────────────────┐
│ Пользователь│─HTTP→│  ┌──────────┐   /api/*   ┌──────┐ │
│  (80/tcp)   │←HTTP─│  │ frontend │──────────→│backend│ │
└─────────────┘      │  │ (nginx)  │←──────────│:8000 │ │
                     │  └──────────┘  reverse   └──┬───┘ │
                     │                proxy        │     │
                     │                         ┌───┴───┐ │
                     │                         │  db   │ │
                     │                         │:5432  │ │
                     │                         └───────┘ │
                     └───────────────────────────────────┘
```

---

## 💻 Локальное развертывание

Для запуска проекта в изолированном окружении вам понадобятся **Docker** и **Docker Compose**.

### 1. Клонирование репозитория

```bash
git clone https://github.com/<ваш-username>/cloud-notes-orchestration.git
cd cloud-notes-orchestration
```

### 2. Настройка переменных окружения

Создайте файл `.env` в корневой директории проекта по образцу `.env.example`:

```env
DB_NAME=notes_db
DB_USER=postgres
DB_PASSWORD=notes
```

### 3. Запуск инфраструктуры

Сборка образов и запуск контейнеров приложения, базы данных и сопутствующих сервисов в фоновом режиме:

```bash
docker compose up --build -d
# Открыть в браузере: http://localhost
```

### 4. Остановка

```bash
docker compose down -v   # -v удалит том с данными БД
```

### 5. Развёртывание в minikube (опционально)

```bash
minikube start --cpus=4 --memory=4096
eval $(minikube docker-env)
docker compose build
minikube image load notes-backend:1.0
minikube image load notes-frontend:1.0
kubectl apply -f app/k8s/db/
kubectl apply -f app/k8s/backend/
kubectl apply -f app/k8s/frontend/
kubectl apply -f app/k8s/ingress.yaml
minikube addons enable ingress
minikube service frontend --url
```

---

## 🔌 Примеры эндпоинтов API

Полная интерактивная документация (Swagger / OpenAPI) отсутствует — приложение учебное, имеет 4 эндпоинта.

| Метод | Эндпоинт | Описание | Доступ |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Проверка работоспособности + доступности БД | Публичный (инфраструктурный) |
| `GET` | `/api/notes` | Получить все заметки (сорт. по дате DESC) | Публичный |
| `POST` | `/api/notes` | Создать заметку | Публичный |
| `DELETE` | `/api/notes/:id` | Удалить заметку по ID | Публичный |

### Пример запроса (curl)

```bash
# Создать заметку
curl -X POST http://localhost/api/notes \
  -H "Content-Type: application/json" \
  -d '{"title": "Купить продукты", "content": "Молоко, хлеб, яйца"}'

# Получить список
curl http://localhost/api/notes
```

---

## 👥 Разработчики

* [**Артем Рогачев**](https://github.com/TweetyDMG) — Backend Developer
* **Руководитель:** Н.А. Рындин

## 📜 Лицензия

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Проект распространяется на условиях лицензии **MIT**. Полный текст лицензии находится в файле [LICENSE](./LICENSE).
