# Лабораторна робота № 2: Архітектурне моделювання (C4 Model та UML 2.5)

* **Студент:** Пятько Олександр
* **Група:** 2ПРС
* **Варіант:** № 3 — Smart Campus & Educational Portal (Університетський портал)
* **GitHub-репозиторій:** https://github.com
* **Git-тег:** `lr2`

---

## Розділ 1. Архітектурна модель C4 (System Context та Container Diagrams)

### 1.1. C4 Level 1 — System Context Diagram (Діаграма контексту)
Діаграма відображає взаємодію **Smart Campus & Educational Portal** із основними групами користувачів (Студент, Викладач, Працівник деканату) та зовнішніми університетськими системами через захищені протоколи.

```mermaid
C4Context
    title C4 Level 1: System Context Diagram — Smart Campus & Educational Portal

    Person(student, "Студент", "Переглядає розклад, складає онлайн-тести, подає заяви, перевіряє оцінки")
    Person(teacher, "Викладач", "Виставляє оцінки в журнал, створює модульні тести")
    Person(deanery, "Працівник деканату", "Керує контингентом студентів, погоджує електронні заяви")

    System(portal, "Smart Campus & Educational Portal", "Веб-платформа для автоматизації освітнього процесу та документообігу університету")

    System_Ext(sso, "Corporate SSO (Keycloak / Microsoft 365)", "Єдина система автентифікації університету")
    System_Ext(contingent, "Система обліку контингенту", "База даних студентів, груп та навчальних планів")
    System_Ext(moodle, "LMS Moodle", "Система дистанційного навчання та зберігання методичних матеріалів")

    Rel(student, portal, "Користується порталом", "HTTPS / JSON")
    Rel(teacher, portal, "Веде журнал та тести", "HTTPS / JSON")
    Rel(deanery, portal, "Обробляє заяви", "HTTPS / JSON")

    Rel(portal, sso, "Перевіряє облікові записи та ролі", "HTTPS / OIDC / OAuth2")
    Rel(portal, contingent, "Синхронізує списки груп та студентів", "HTTPS / REST API (JSON)")
    Rel(portal, moodle, "Імпортує навчальні матеріали", "HTTPS / REST API (JSON)")
```

---

### 1.2. C4 Level 2 — Container Diagram (Діаграма контейнерів)
Діаграма деталізує внутрішню будову порталу на рівні контейнерів: клієнтський додаток, API Gateway, ядро системи (Modular Monolith), асинхронний брокер повідомлень та гібридне сховище даних із точним зазначенням мережевих протоколів.

```mermaid
C4Container
    title C4 Level 2: Container Diagram — Smart Campus & Educational Portal

    Person(user, "Користувач (Студент / Викладач / Деканат)", "Працює через браузер або мобільний пристрій")

    System_Boundary(campus_boundary, "Smart Campus & Educational Portal") {
        Container(spa, "Web Application (SPA)", "React, TypeScript", "Інтерфейс користувача для розкладу, журналу, заяв та тестів")
        Container(gateway, "API Gateway", "Nginx / Envoy", "Маршрутизація запитів, перевірка JWT-токенів, Rate Limiting")
        Container(core, "Portal Core (Modular Monolith)", "C# / .NET 8 (Schedule, Gradebook, Testing, Documents)", "Бізнес-логіка основних модулів порталу")
        Container(worker, "Background Notification & Sync Worker", "C# / .NET Worker Service", "Асинхронна відправка сповіщень та фонова синхронізація")
        Container(mq, "Message Broker", "RabbitMQ", "Черга подій для перевірки тестів та сповіщень")
        ContainerDb(db, "Primary Database", "PostgreSQL 16", "Зберігання оцінок, заяв, користувачів та протоколів іспитів")
        ContainerDb(cache, "In-Memory Cache & Session Store", "Redis", "Кешування розкладу та тимчасових відповідей на тести")
    }

    System_Ext(sso, "Keycloak / University SSO", "Сервер ідентифікації OIDC")
    System_Ext(contingent, "Система обліку контингенту", "Зовнішня БД деканату")

    Rel(user, spa, "Завантажує веб-додаток", "HTTPS")
    Rel(spa, gateway, "Виконує API-запити", "HTTPS / JSON")
    Rel(gateway, sso, "Валідує токени доступу", "HTTPS / OIDC")
    Rel(gateway, core, "Проксіює авторизовані запити", "gRPC / HTTP2")

    Rel(core, db, "Читає та записує транзакційні дані", "TCP/IP (PostgreSQL Wire Protocol)")
    Rel(core, cache, "Кешує розклад та сесії тестів", "TCP/IP (RESP)")
    Rel(core, mq, "Публікує події (TestSubmitted, DocCreated)", "AMQP")

    Rel(mq, worker, "Передає повідомлення з черги", "AMQP")
    Rel(worker, db, "Оновлює результати перевірки", "TCP/IP")
    Rel(worker, contingent, "Синхронізує склад груп", "HTTPS / JSON")
```
