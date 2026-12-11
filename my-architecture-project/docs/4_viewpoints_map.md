# 4. Карта архітектурних ракурсів (Architectural Viewpoints Map)

Відповідність між ракурсами опису архітектури (за стандартом ISO/IEC/IEEE 42010:2022), діаграмами та зацікавленими сторонами проєкту **Smart Campus & Educational Portal**:

| Viewpoint (Ракурс) | View (Вигляд / Артефакт) | Нотація | Зацікавлені сторони (Stakeholders) |
| :--- | :--- | :--- | :--- |
| **Context Viewpoint** | C4 Level 1: System Context Diagram (взаємодія з системами деканату, SSO, Moodle) | C4 Model / Structurizr | Ректорат / Деканат, Студенти, Викладачі |
| **Container Viewpoint** | C4 Level 2: Container Diagram (Web App, API Gateway, Модульний моноліт, БД, Redis) | C4 Model / PlantUML | Software Architect, Lead Dev, Адміністратор ЦОД |
| **Structural Viewpoint** | UML Component / Class Diagram (внутрішні модулі: Розклад, Журнал, Тести, Заяви) | UML 2.5 | Розробники, власники модулів (Module Owners) |
| **Behavioral Viewpoint** | UML Sequence / State Diagram (процес складання тесту або погодження заяви) | UML 2.5 | Backend Developers, QA Engineers |
| **Deployment Viewpoint** | UML Deployment Diagram (розгортання контейнерів на серверах університету) | UML 2.5 / C4 | DevOps / SysAdmin, Відділ інформаційної безпеки |
