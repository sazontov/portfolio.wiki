<p align="right"><a href="C3-MCP-Server">ENG</a></p>

MCP Server предоставляет корпоративным ИИ-агентам и ИИ-автоматизациям единую защищённую точку доступа к возможностям платформы. Через неё клиенты получают и вызывают MCP-инструменты (`tools`), ресурсы (`resources`) и подсказки (`prompts`) для работы с данными, метаданными, памятью, знаниями, навыками, вычислениями и платформенными сервисами.

Компонент реализован на FastMCP как федеративный MCP Gateway. Он поддерживает защищённые клиентские соединения, проверяет доступ пользователя и агента к запрошенной возможности, выполняет проверки запроса и результата, определяет целевой маршрут и проксирует вызов в специализированный MCP-сервер.

## Архитектурная диаграмма

[![C3 MCP Сервер](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MCP-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MCP-C3.svg)

[Открыть диаграмму в полном размере](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MCP-C3.svg)

## Назначение MCP Server

К MCP Server подключаются Enterprise AI Agents Runtime и AI Automation Runtime. Клиенты используют MCP Streamable HTTP/SSE с mTLS и работают с единым каталогом инструментов, ресурсов и подсказок.

Подключённые MCP-серверы специализируются на отдельных предметных областях. Одни предоставляют доступ к данным и аналитическим сервисам, другие обслуживают метаданные, память, знания, навыки, вычисления и лабораторные операции. Федеративный шлюз объединяет эти возможности под общей точкой доступа и маршрутизирует каждый запрос к его владельцу.

MCP Server выполняет следующие функции:

- принимает MCP-запросы от агентских сред и автоматизаций;
- проверяет Bearer JWT и формирует аутентифицированный контекст;
- сопоставляет пользователя и агента с запрошенной MCP-возможностью;
- выполняет цепочки предвалидации и поствалидации;
- маршрутизирует инструменты, ресурсы и подсказки по пространствам имён;
- проксирует запросы и ответы между клиентами и специализированными MCP-серверами;
- передаёт журналы, метрики и состояние компонентов в сервис наблюдаемости.

## Федерация MCP-возможностей на FastMCP

[FastMCP](https://gofastmcp.com/getting-started/welcome) предоставляет серверные и клиентские примитивы MCP, композицию серверов, Proxy Provider и механизм middleware. Эти возможности формируют технологическую основу федеративного шлюза.

Каждый подключаемый MCP-сервер монтируется по URL и получает собственное пространство имён. Обобщённый пример:

```python
from fastmcp import FastMCP
from fastmcp.server import create_proxy

gateway = FastMCP("Enterprise MCP Gateway")
gateway.mount(
    create_proxy("https://service.platform.example/mcp"),
    namespace="service",
)
```

Метод `.mount()` включает инструменты, ресурсы и подсказки подключённого сервера в федеративную модель. `create_proxy(URL)` создаёт прокси к удалённой точке MCP, а `namespace` добавляет префикс к именам возможностей. MCP Request Router использует этот префикс для выбора маршрута.

Контейнер MCP Proxy Clients содержит отдельный FastMCP ProxyClient для каждого подключённого MCP-сервера. Клиенты поддерживают соединения, передают запросы с пространствами имён и возвращают MCP-ответы и ошибки. Соответствие конкретных клиентов и серверов приводится в таблицах объектов и связей диаграммы.

Документация: [композиция FastMCP-серверов](https://gofastmcp.com/servers/composition), [FastMCP Proxy Provider](https://gofastmcp.com/servers/providers/proxy), [компоненты FastMCP Server](https://gofastmcp.com/servers/server).

## Базовые компоненты

Внутренний путь MCP-запроса образуют пять последовательно связанных компонентов:

`HTTP/SSE Transport Server → Capability Auth → Tool Guard Middleware → MCP Request Router → MCP Proxy Clients`

Результат выполнения или ошибка возвращаются в обратном направлении и проходят поствалидацию перед отправкой клиенту.

### HTTP/SSE Transport Server

HTTP/SSE Transport Server обслуживает соединения Enterprise AI Agents Runtime и AI Automation Runtime. Компонент построен на FastAPI и Uvicorn и принимает MCP Streamable HTTP/SSE-трафик с mTLS.

Для каждого вызова транспортный сервер формирует внутренний контекст и передаёт в Capability Auth:

- Bearer JWT;
- пользовательский контекст;
- агентский контекст;
- запрошенную возможность;
- данные MCP-запроса.

После завершения обработки компонент сериализует MCP-ответ либо контролируемую ошибку и отправляет результат клиенту.

Документация: [развёртывание FastMCP по HTTP](https://gofastmcp.com/deployment/http), [интеграция FastMCP с FastAPI](https://gofastmcp.com/integrations/fastapi), [спецификация MCP](https://modelcontextprotocol.io/specification/2025-11-25).

### Capability Auth

Capability Auth проверяет JWT и авторизует инструменты, ресурсы и подсказки для комбинации пользователя и агента. Компонент использует FastMCP `JWTVerifier`, PyJWT, SQLAlchemy и asyncpg.

Открытые ключи для проверки JWT поступают от Keycloak через JWKS/HTTPS. После подтверждения токена Capability Auth обращается к базе Capability RBAC в Agent Data Store по PostgreSQL Wire Protocol/TLS. База содержит маппинги пользователей и агентов на роли и разрешённые инструменты, ресурсы и подсказки.

Capability Auth сопоставляет пользовательский и агентский контекст с запрошенной возможностью и формирует решение `allow/deny`. Решение `allow` сопровождается аутентифицированным пользовательско-агентским контекстом и передаётся в Tool Guard Middleware. Решение `deny` возвращается клиенту как контролируемый отказ.

Документация: [FastMCP authentication](https://gofastmcp.com/servers/auth/authentication), [проверка токенов](https://gofastmcp.com/servers/auth/token-verification), [FastMCP и Keycloak](https://gofastmcp.com/integrations/keycloak), [PyJWT](https://pyjwt.readthedocs.io/).

### Tool Guard Middleware

Tool Guard Middleware — кастомный компонент платформы на Python, созданный на базе механизма middleware FastMCP. Он выполняет проверки входа и выхода MCP-возможности.

На вход компонент получает аутентифицированный пользовательско-агентский контекст, запрошенную возможность, решение Capability Auth и данные запроса. Затем он обращается к базе Validations в Agent Data Store по PostgreSQL Wire Protocol/TLS. В базе хранятся привязки цепочек предвалидации и поствалидации к MCP-возможностям, конфигурации валидаторов и порядок их выполнения.

Предвалидационная цепочка проверяет запрос перед маршрутизацией. Успешный результат передаётся MCP Request Router, контролируемый отказ возвращается клиенту. После выполнения возможности поствалидационная цепочка проверяет результат или ошибку перед формированием ответа агенту.

Документация по механизму расширения: [FastMCP Middleware](https://gofastmcp.com/servers/middleware).

### MCP Request Router

MCP Request Router получает проверенный запрос вместе с пользовательско-агентским контекстом. Компонент анализирует префикс инструмента, ресурса или подсказки и выбирает соответствующий клиент в MCP Proxy Clients.

Маршрутизатор передаёт запрос выбранному клиенту, получает MCP-ответ или ошибку и направляет результат в Tool Guard Middleware для поствалидации.

### MCP Proxy Clients

MCP Proxy Clients содержит выделенные клиентские реализации на FastMCP ProxyClient. Выбранный клиент передаёт запрос в специализированный MCP-сервер по MCP over HTTPS и возвращает результат в MCP Request Router.

Специализированный MCP-сервер преобразует MCP-вызов в обращение к соответствующему интерфейсу платформы: API Слоя поставки, сервису метаданных, базе Agent Data Store, лабораторному сервису либо Computational Services Runtime.

## Прецедент обработки MCP-запроса

1. Enterprise AI Agents Runtime или AI Automation Runtime формирует запрос к инструменту, ресурсу либо подсказке.
2. HTTP/SSE Transport Server принимает запрос по MCP Streamable HTTP/SSE с mTLS.
3. Транспортный сервер передаёт в Capability Auth Bearer JWT, пользовательский и агентский контекст, запрошенную возможность и данные запроса.
4. Capability Auth проверяет JWT с использованием открытых ключей Keycloak, полученных через JWKS/HTTPS.
5. Capability Auth читает из базы Capability RBAC маппинг пользователя и агента на запрошенную возможность.
6. Решение `allow` формирует аутентифицированный контекст и продолжает обработку; решение `deny` завершает запрос контролируемым отказом.
7. Tool Guard Middleware читает из базы Validations цепочки предвалидации и поствалидации, конфигурации валидаторов и порядок их выполнения.
8. Tool Guard Middleware выполняет предвалидацию входного запроса.
9. MCP Request Router определяет маршрут по пространству имён и выбирает MCP Proxy Client.
10. MCP Proxy Client передаёт запрос в специализированный MCP-сервер по MCP over HTTPS.
11. Специализированный MCP-сервер выполняет предметную операцию и возвращает результат либо ошибку.
12. MCP Proxy Client передаёт ответ в MCP Request Router, затем результат поступает в Tool Guard Middleware.
13. Tool Guard Middleware выполняет поствалидацию результата или ошибки.
14. HTTP/SSE Transport Server возвращает клиенту проверенный MCP-ответ либо контролируемый отказ.
15. MCP Server передаёт журналы, метрики и состояние компонентов в Logging and Monitoring Service.

## Управление доступом к MCP-возможностям

Доступ строится на последовательном применении транспортной защиты, аутентификации и авторизации возможности.

**mTLS** защищает соединение между клиентской средой и HTTP/SSE Transport Server. Сертификаты и доверенная цепочка подтверждают идентичность участников сетевого взаимодействия.

**Bearer JWT** содержит пользовательский контекст и проверяется в Capability Auth. Keycloak публикует открытые ключи через JWKS/HTTPS, а FastMCP `JWTVerifier` и PyJWT выполняют техническую проверку токена.

**Capability RBAC** хранит маппинги пользователей и агентов на роли и разрешённые MCP-возможности. Capability Auth читает эти данные и принимает решение для конкретной комбинации пользователя, агента и инструмента, ресурса либо подсказки.

**Vault** предоставляет платформенным сервисам секреты, сертификаты и учётные данные через Vault API/HTTPS.

**Logging and Monitoring Service** собирает журналы и метрики MCP Server. OpenSearch используется для журналов, Prometheus — для метрик и состояния компонентов, Grafana — для эксплуатационных панелей.

## Проверки MCP-вызовов

Tool Guard Middleware выполняет две назначенные цепочки вокруг вызова возможности:

```text
аутентифицированный запрос
    → предвалидация
    → маршрутизация и выполнение возможности
    → поствалидация результата
    → ответ агенту
```

База Validations содержит связь MCP-возможности с цепочками проверок, конфигурацию каждого валидатора и порядок выполнения. Tool Guard Middleware загружает эту конфигурацию и последовательно исполняет валидаторы.

Предвалидация работает с пользовательско-агентским контекстом, запрошенной возможностью и входными данными. Результат проверки определяет передачу запроса в MCP Request Router либо формирование контролируемого отказа.

Поствалидация работает с результатом или ошибкой, полученными от специализированного MCP-сервера. Успешная проверка передаёт ответ в HTTP/SSE Transport Server, а отказ формирует контролируемый результат для агента.

Проверки запросов к LLM и выдачи LLM выполняются в Computational Services Runtime. Их архитектура будет раскрыта в статье **«C3 Рантайм вычислительных сервисов»**.

## Использование Agent Data Store

Agent Data Store построен на PostgreSQL и содержит базы состояния агентской системы: User Memory, Agent Memory, Interaction History, Session Memory, Knowledge Base, Base Skills, Shared Skills, User Skills, Evolution, Capability RBAC и Validations.

MCP-система использует Agent Data Store по двум направлениям:

- Capability Auth и Tool Guard Middleware читают управляющие данные для авторизации и проверок текущего вызова;
- специализированные MCP-серверы предоставляют агентам инструменты, ресурсы и подсказки для работы с памятью, знаниями, навыками и эволюционными данными.

Все обращения компонентов MCP к Agent Data Store выполняются по PostgreSQL Wire Protocol/TLS.

### Память пользователя, агента и сессии

Agent Memory MCP Server предоставляет инструменты, ресурсы и подсказки для четырёх баз:

- **User Memory** хранит долгосрочные факты о пользователе, предпочтения, настройки, цели и устойчивый персональный контекст;
- **Agent Memory** хранит наблюдения агента, решения, опыт выполнения, изученный контекст и постоянное внутреннее состояние;
- **Interaction History** хранит диалоги, вызовы инструментов, ответы, события и другие взаимодействия пользователей, агентов и платформенных сервисов;
- **Session Memory** хранит временный контекст, рабочее состояние и промежуточные результаты активных сессий.

Agent Memory MCP Server читает и обновляет эти базы. Enterprise AI Agents Runtime работает с памятью через MCP-возможности, а соединение с PostgreSQL обслуживает специализированный сервер.

### Knowledge Base

Knowledge Base хранит структурированные факты, сущности, отношения, правила, гипотезы и текущую модель предметной области. Knowledge Base MCP Server предоставляет инструменты, ресурсы и подсказки для чтения и обновления этих данных.

Агент получает предметный контекст через MCP, применяет его при планировании и выполнении операций и сохраняет подтверждённые изменения через возможности Knowledge Base MCP Server.

### Base Skills, Shared Skills и User Skills

Skills MCP Server предоставляет управляемый доступ к трём базам навыков:

- **Base Skills** хранят исходный доверенный набор навыков платформы, их версии и параметры выполнения;
- **Shared Skills** хранят управляемые повторно используемые навыки, версии, состояния публикации и правила совместного использования;
- **User Skills** хранят экземпляры навыков конкретного пользователя, адаптации, конфигурации и параметры активации.

Новая версия Shared Skill применяется при установке навыка новым пользователям. Существующий User Skill сохраняет текущую версию до явной команды обновления, сброса, отключения или удаления. Skills MCP Server обслуживает чтение, установку и управление этими объектами.

### Evolution

Evolution хранит накопленные свидетельства выполнения, предложения изменений, оценки, состояния согласования и историю продвижения. Evolution MCP Server предоставляет инструменты, ресурсы и подсказки для анализа опыта, подготовки предложений, оценки изменений и продвижения утверждённых версий в общие навыки и модели знаний агента.

### Capability RBAC и Validations

База **Capability RBAC** содержит маппинги пользователей и агентов на роли и разрешённые инструменты, ресурсы и подсказки. Capability Auth читает эти данные при обработке каждого запроса.

База **Validations** содержит привязки цепочек предвалидации и поствалидации к MCP-возможностям, конфигурации валидаторов и порядок выполнения. Tool Guard Middleware читает эти данные перед выполнением проверок.

## Agent Data Store в агентском процессе

Типовой агентский процесс использует базы Agent Data Store следующим образом:

1. агент получает пользовательскую, агентскую и сессионную память через Agent Memory MCP Server;
2. Knowledge Base MCP Server предоставляет структурированные знания и доменный контекст;
3. Skills MCP Server предоставляет базовые, общие и пользовательские навыки;
4. агент вызывает платформенные инструменты, ресурсы и подсказки через федеративный MCP Server;
5. Agent Memory MCP Server обновляет Session Memory и Interaction History;
6. подтверждённые сведения сохраняются в User Memory, Agent Memory или Knowledge Base через соответствующие MCP-возможности;
7. Evolution MCP Server записывает свидетельства выполнения и обслуживает процесс развития общих навыков и моделей знаний.

Каждый вызов проходит Capability Auth, предвалидацию, маршрутизацию и поствалидацию. Agent Data Store предоставляет агентской системе управляемое состояние на протяжении всего процесса.

## Основные интеграции

Внутренние и внешние интеграции сгруппированы по назначению:

- **Enterprise AI Agents Runtime и AI Automation Runtime** получают инструменты, ресурсы, подсказки и проксируемые возможности через HTTP/SSE Transport Server;
- **специализированные MCP-серверы данных** обращаются к API Слоя поставки и аналитическим инструментам;
- **MCP-серверы Agent Data Store** работают с памятью, знаниями, навыками и эволюционными данными в PostgreSQL;
- **платформенные MCP-серверы** предоставляют метаданные, вычислительные и лабораторные возможности;
- **Keycloak** предоставляет открытые ключи для проверки JWT;
- **HashiCorp Vault** предоставляет секреты, сертификаты и учётные данные;
- **Logging and Monitoring Service** принимает журналы, метрики и состояние компонентов;
- **GitLab CI/CD** развёртывает MCP Server, инструменты, ресурсы и подсказки через Kubernetes API/HTTPS.

## Используемые технологии

| Технология | Использование |
|---|---|
| [FastMCP](https://gofastmcp.com/getting-started/welcome) | Федеративный MCP Gateway, композиция серверов, Proxy Provider, маршрутизация и точки расширения middleware |
| [FastAPI](https://fastapi.tiangolo.com/) и [Uvicorn](https://www.uvicorn.org/) | HTTP/SSE Transport Server и асинхронная обработка клиентских соединений |
| FastMCP `JWTVerifier` и [PyJWT](https://pyjwt.readthedocs.io/) | Проверка Bearer JWT в Capability Auth |
| [SQLAlchemy asyncio](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html) и [asyncpg](https://magicstack.github.io/asyncpg/current/) | Асинхронный доступ компонентов MCP к PostgreSQL |
| [PostgreSQL](https://www.postgresql.org/docs/current/) | Базы Agent Data Store |
| [Pydantic](https://docs.pydantic.dev/latest/concepts/models/) | Типизированные модели данных внутренних MCP-серверов |
| MCP Streamable HTTP/SSE и mTLS | Защищённое соединение агентских сред с HTTP/SSE Transport Server |
| MCP over HTTPS | Проксирование между MCP Proxy Clients и специализированными MCP-серверами |

FastMCP формирует протокольную и композиционную основу. Capability Auth реализует платформенную авторизацию пользователя и агента, Tool Guard Middleware выполняет назначенные проверки входа и выхода MCP-возможности, а специализированные MCP-серверы инкапсулируют работу с предметными сервисами и хранилищами.

## Вывод

MCP Server объединяет корпоративные MCP-возможности в федеративную точку доступа. Запрос последовательно проходит транспортный сервер, Capability Auth, Tool Guard Middleware, MCP Request Router и MCP Proxy Clients. Ответ возвращается тем же путём и проходит поствалидацию перед отправкой агенту.

Capability Auth использует базу Capability RBAC для проверки маппинга пользователя и агента на возможность. Кастомный Tool Guard Middleware использует базу Validations для выполнения цепочек проверок запроса и результата. Agent Data Store предоставляет память, знания, навыки, историю, сессионное состояние и данные эволюции через специализированные MCP-серверы.

Проверки выдачи LLM выполняются в Computational Services Runtime и описаны в статье C3 [Рантайм вычислительных сервисов](C3-Рантайм-вычислительных-сервисов).

## Объекты диаграммы

| № п.п. | Код | Название | Тип | Описание | Технология |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | Enterprise Data, ML and AI Platform | Software System | Собирает, хранит, обрабатывает и предоставляет данные и аналитику; управляет метаданными и доступом; предоставляет ML/AI-сервисы и автоматизацию платформы. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2 | 3.1 | Metadata Layer | Container | Управляет каталогом данных, их происхождением (lineage), владельцами, схемами, доменами, глоссарием, тегами, документацией, средствами наблюдаемости (observability) и метаданными управления платформой. | DataHub |
| 3 | 3.1.2 | DataHub MCP Server | Component | Предоставляет инструменты, промпты и ресурсы для агентного доступа к метаданным. | FastMCP, DataHub |
| 4 | 3.5 | Data Marts Layer | Container | Формирует и предоставляет готовые продукты данных для аналитики, приложений, поиска, систем RAG, графовых моделей, доступа к файлам и использования AI-агентами. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 5 | 3.5.4 | Analytical Data Marts | Component | Хранит подготовленные аналитические данные. | Apache Iceberg, S3/MinIO, Hive Metastore, Trino |
| 6 | 3.5.9 | In-Memory Store | Component | Хранит данные для доступа с низкой задержкой. | Redis |
| 7 | 3.5.10 | Stream Enrichment Processor | Component | Обогащает события данными из витрин данных. | Apache Flink |
| 8 | 3.5.11 | Hot Storage | Component | Хранит события из Kafka и горячие данные из Iceberg. | ClickHouse |
| 9 | 3.5.14 | Search & RAG Store | Component | Хранит online-профили, поисковые документы, индексы RAG, чанки, эмбеддинги, метаданные, графовые связи и геоиндексы. | OpenSearch |
| 10 | 3.5.16 | Graph Store | Component | Хранит данные в нативной графовой структуре. | Neo4j |
| 11 | 3.5.17 | Secure File Store | Component | Хранит исходные и анонимизированные файлы, метаданные и теги обработки. | MinIO/S3, bucket encryption |
| 12 | 3.7 | Artificial Intelligence Layer | Container | Предоставляет защищенные промышленные среды выполнения для ИИ-агентов, ИИ-ассистентов, ИИ-автоматизации, запуска ML/DL/LLM-моделей и вычислительных сервисов, MCP-сервера и агентской памяти. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models |
| 13 | 3.7.1 | Agent Data Store | Container | Обслуживает базы данных: User Memory, Agent Memory, Knowledge Base, Interaction History, Session Memory, Base Skills, User Skills, Shared Skills, Capability RBAC, Validations, Evolution, AI Automation. | PostgreSQL |
| 14 | 3.7.1.1 | User Memory | Component | Хранит долгосрочные сведения о пользователе, предпочтения, настройки, цели и постоянный персональный контекст. | PostgreSQL |
| 15 | 3.7.1.2 | Agent Memory | Component | Хранит наблюдения агента, решения, опыт выполнения, усвоенный контекст и постоянное внутреннее состояние. | PostgreSQL |
| 16 | 3.7.1.3 | Interaction History | Component | Хранит диалоги, вызовы инструментов, ответы, события и другие взаимодействия между пользователями, агентами и сервисами платформы. | PostgreSQL |
| 17 | 3.7.1.4 | Session Memory | Component | Хранит временный контекст, рабочее состояние и промежуточные результаты активных сессий. | PostgreSQL |
| 18 | 3.7.1.5 | Knowledge Base | Component | Хранит структурированные факты, сущности, связи, правила, гипотезы и текущую модель предметной области и среды, сформированную агентом. | PostgreSQL |
| 19 | 3.7.1.6 | Base Skills | Component | Хранит неизменяемые платформенные навыки, предоставляемые агентам в качестве исходного доверенного набора навыков. Агенты могут читать и устанавливать их, но не могут изменять. | PostgreSQL |
| 20 | 3.7.1.7 | Shared Skills | Component | Хранит управляемые переиспользуемые навыки, созданные или развитые на основе успешных сценариев использования и совместно используемые агентами определённого типа или домена. Новые версии по умолчанию устанавливаются для новых пользователей и не перезаписывают существующие адаптированные User Skills без явной команды обновления, сброса, отключения или удаления. | PostgreSQL |
| 21 | 3.7.1.8 | User Skills | Component | Хранит изменяемые экземпляры навыков, установленные или созданные для конкретного пользователя. После валидации агенты могут адаптировать эти копии, не изменяя исходный Base Skill или Shared Skill. | PostgreSQL |
| 22 | 3.7.1.9 | Evolution | Component | Хранит накопленные свидетельства выполнения, предложения изменений, результаты оценок, состояния согласования и историю продвижения, используемые для развития общих навыков и моделей знаний агентов. | PostgreSQL |
| 23 | 3.7.1.10 | Validations | Component | Хранит декларативные привязки цепочек предвалидации и поствалидации к возможностям MCP, включая конфигурацию валидаторов и порядок их выполнения. | PostgreSQL |
| 24 | 3.7.1.11 | Capability RBAC | Component | Хранит сопоставления пользователей и агентов с ролями и разрешёнными возможностями, включая инструменты, ресурсы и подсказки. | PostgreSQL |
| 25 | 3.7.2 | Enterprise AI Agents Runtime | Component | Предоставляет среду выполнения для ИИ-агентов и команд ИИ-агентов. | Hermes, Paperclip |
| 26 | 3.7.3 | AI Automation Runtime | Component | Обеспечивает безопасное промышленное выполнение ИИ-пайплайнов и ИИ-автоматизации, встроенных в бизнес-приложения ИИ-ассистентов. | n8n, Supabase |
| 27 | 3.7.4 | MCP Server | Container | Предоставляет унифицированное использование MCP-инструментов, промптов и ресурсов платформы с применением RBAC-проверки агентских и пользовательских учетных данных, а также цепочек пре- и поствалидации запросов и результатов ответов. | FastMCP |
| 28 | 3.7.4.1 | Trino MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для исследования каталога, просмотра схем и выполнения аналитических SQL-запросов. | tuannvm/mcp-trino |
| 29 | 3.7.4.2 | Superset MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для исследования наборов данных, выполнения SQL-запросов, работы с диаграммами и дашбордами. | Apache Superset MCP Service, FastMCP |
| 30 | 3.7.4.3 | ClickHouse MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для выполнения OLAP-запросов, исследования схем и доступа к аналитическим данным. | ClickHouse/mcp-clickhouse |
| 31 | 3.7.4.4 | Kafka MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для управления топиками, выполнения операций с сообщениями и мониторинга брокера. | confluentinc/mcp-confluent |
| 32 | 3.7.4.5 | Redis MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для работы с данными key-value, JSON-документами, управления TTL и векторного поиска. | redis/mcp-redis |
| 33 | 3.7.4.6 | RAG-Anything MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для мультимодального индексирования, извлечения знаний и выполнения операций RAG. | jesse-merhi/rag-anything-mcp |
| 34 | 3.7.4.7 | OpenSearch MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для исследования индексов, mappings, работы с Query DSL и векторным поиском, диагностики кластера. | opensearch-project/opensearch-mcp-server-py |
| 35 | 3.7.4.8 | Neo4j MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для исследования графов, выполнения Cypher-запросов и графового поиска. | neo4j-contrib/mcp-neo4j |
| 36 | 3.7.4.9 | S3 MCP Server | Component | Предоставляет инструменты для исследования бакетов, просмотра объектов, получения метаданных, чтения, записи, копирования, удаления и генерации предварительно подписанных URL. | txn2/mcp-s3, MCP Go SDK, AWS SDK for Go v2 |
| 37 | 3.7.4.10 | Computational Services MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для обнаружения и вызова сервисов ML, DL, LLM и детерминированных вычислительных сервисов. | FastMCP, HTTPX, LiteLLM Python SDK, Kafka Client, Kubernetes Python Client, Pydantic |
| 38 | 3.7.4.11 | MCP Proxy Clients | Container | Содержит отдельную реализацию клиента для каждого подключённого MCP-сервера, поддерживает соединения и маршрутизирует запросы к инструментам, ресурсам и промптам с учётом пространств имён. | FastMCP ProxyClient |
| 39 | 3.7.4.11.1 | Trino MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 40 | 3.7.4.11.2 | Superset MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 41 | 3.7.4.11.3 | ClickHouse MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 42 | 3.7.4.11.4 | Kafka MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 43 | 3.7.4.11.5 | Redis MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 44 | 3.7.4.11.6 | RAG-Anything MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 45 | 3.7.4.11.7 | OpenSearch MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 46 | 3.7.4.11.8 | Neo4j MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 47 | 3.7.4.11.9 | S3 MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 48 | 3.7.4.11.10 | Computational Services MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 49 | 3.7.4.11.11 | DataHub MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 50 | 3.7.4.11.12 | Data & AI Lab MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 51 | 3.7.4.11.13 | Evolution MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 52 | 3.7.4.11.14 | Skills MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 53 | 3.7.4.11.15 | Knowledge Base MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 54 | 3.7.4.11.16 | Agent Memory MCP Client | Component | Проксирует запросы и ответы MCP. | FastMCP ProxyClient |
| 55 | 3.7.4.12 | HTTP/SSE Transport Server | Component | Поддерживает постоянные сетевые SSE-соединения с ИИ-клиентами. | FastAPI, Uvicorn |
| 56 | 3.7.4.13 | Capability Auth | Component | Валидирует JWT-токены и авторизует инструменты, ресурсы и промпты для комбинации пользователя и агента. | FastMCP JWTVerifier, PyJWT, SQLAlchemy, asyncpg |
| 57 | 3.7.4.14 | Tool Guard Middleware | Component | Выполняет цепочки валидаторов ДО и ПОСЛЕ выполнения инструмента. | FastMCP, Python |
| 58 | 3.7.4.15 | MCP Request Router | Component | Анализирует префиксы в именах инструментов и соответствующим образом маршрутизирует вызовы. | FastMCP Core Orchestrator |
| 59 | 3.7.4.16 | Evolution MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для анализа свидетельств выполнения, создания и оценки предложений по улучшению, отслеживания согласований, продвижения одобренных изменений в модели знаний агентов и общие навыки. | FastMCP, SQLAlchemy, asyncpg, Pydantic |
| 60 | 3.7.4.17 | Skills MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для базовых, пользовательских и общих навыков. | FastMCP, SQLAlchemy, asyncpg, Pydantic |
| 61 | 3.7.4.18 | Knowledge Base MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для структурированных фактов, сущностей, связей, правил, гипотез и текущей модели предметной области и среды, сформированной агентом. | FastMCP, SQLAlchemy, asyncpg, Pydantic |
| 62 | 3.7.4.19 | Agent Memory MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для пользовательской памяти, памяти агента, истории взаимодействий, сессионной памяти и данных развития. | FastMCP, SQLAlchemy, asyncpg, Pydantic |
| 63 | 3.7.5 | Computational Services Runtime | Component | Размещает, выполняет и проксирует ML/DL/LLM/deterministic сервисы. | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy |
| 64 | 3.8 | Data Delivery Layer | Container | Предоставляет reverse-proxy API, доступ к кэшу и streaming-топики для контролируемой доставки данных консумерам. | Envoy, Webdis, Kafka |
| 65 | 3.8.1 | Analytical Data Marts API | Component | Проксирует запросы к данным аналитических витрин. | Envoy |
| 66 | 3.8.2 | In-Memory Store API | Component | Предоставляет HTTP-доступ к записям в кэше. | Webdis |
| 67 | 3.8.3 | Streaming Delivery Topics | Component | Хранит и доставляет потоковые данные. | Kafka |
| 68 | 3.8.4 | Hot Marts API | Component | Проксирует запросы к горячим аналитическим данным. | Envoy |
| 69 | 3.8.5 | Search & RAG API | Component | Проксирует запросы к функциям поиска и RAG-контексту. | Envoy |
| 70 | 3.8.6 | Graph Marts API | Component | Проксирует запросы к графовым данным. | Envoy |
| 71 | 3.8.7 | Secure File Store API | Component | Проксирует запросы к файлам. | Envoy |
| 72 | 3.9 | Analytical Tools Layer | Container | Предоставляет инструменты для работы с дашбордами, SQL, ноутбуками, графовым анализом, поиском и навигацией по объектному хранилищу. | Apache Superset, CloudBeaver, JupyterHub, Neo4j Browser, OpenSearch Dashboards, OpenMaxIO Object Browser |
| 73 | 3.9.1 | Business Intelligence | Component | Предоставляет функции дашбордов, отчетов, метрик и OLAP-анализа. | Apache Superset |
| 74 | 3.10 | Data & AI Lab | Container | Обеспечивает поддержку жизненных циклов DE, ML и AI. | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks |
| 75 | 3.10.7 | Gitlab | Component | Хранит репозитории исследований, моделей и data pipelines; поддерживает change management, review, CI/CD-конфигурацию и публикацию артефактов. | GitLab, Git,  CI/CD, Container Registry |
| 76 | 3.10.8 | Data & AI Lab MCP Server | Component | Предоставляет инструменты, ресурсы и промпты для работы с лабораторией. | FastMCP and others |
| 77 | 4 | Logging and Monitoring Service | External Container | Собирает журналы и метрики из компонентов платформы; предоставляет панели мониторинга для анализа журналов, мониторинга состояния сервисов и диагностики инцидентов. | OpenSearch, Prometheus, Grafana |
| 78 | 6 | Identity Provider | External System | Аутентифицирует пользователей, выпускает identity-токены и предоставляет публичные ключи для проверки токенов сервисами платформы. | Keycloak |
| 79 | 17 | Secrets Management System | External System | Управляет секретами, сертификатами и учетными данными. | HashiCorp Vault |


## Связи диаграммы

| № п.п. | Коды связей | Код источника | Объект-источник | Код цели | Объект-цель | Описание | Технология |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Получение секретов доступа к сервисам платформы | Vault API / HTTPS |
| 2 | 8 | 3 | Enterprise Data, ML and AI Platform | 6 | Identity Provider | Получение публичных ключей для валидации JWT | JWKS / HTTPS |
| 3 | 55 | 3.5.10 | Stream Enrichment Processor | 3.8.3 | Streaming Delivery Topics | Публикация обогащенных событий | Kafka protocol / mTLS |
| 4 | 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Отправка логов, метрик и статусов компонент платформы | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 5 | 68 | 3.7.2 | Enterprise AI Agents Runtime | 3.7.4.12 | HTTP/SSE Transport Server | Получение MCP-промптов, ресурсов и инструментов | MCP over HTTPS / SSE, mTLS |
| 6 | 69 | 3.7.3 | AI Automation Runtime | 3.7.4.12 | HTTP/SSE Transport Server | Получение MCP-промптов, ресурсов, инструментов и проксируемых MCP возможностей | MCP over HTTPS / SSE, mTLS |
| 7 | 70.1 | 3.7.4.1 | Trino MCP Server | 3.8.1 | Analytical Data Marts API | Отправка запросов метаданных и аналитических SQL-запросов, получение результатов запросов | Trino Client Protocol / HTTPS |
| 8 | 70.2 | 3.7.4.2 | Superset MCP Server | 3.9.1 | Business Intelligence | Отправка запросов для работы с наборами данных, диаграммами, дашбордами и SQL-запросами, получение метаданных и результатов | Superset REST API / HTTPS |
| 9 | 70.3 | 3.7.4.3 | ClickHouse MCP Server | 3.8.4 | Hot Marts API | Отправка запросов метаданных схем и аналитических SQL-запросов, получение схем, статусов запросов и результатов запросов | ClickHouse / HTTPS |
| 10 | 70.4 | 3.7.4.4 | Kafka MCP Server | 3.8.3 | Streaming Delivery Topics | Отправка запросов на выполнение операций с топиками и сообщениями, получение метаданных топиков, сообщений и результатов операций | Kafka protocol / mTLS |
| 11 | 70.5 | 3.7.4.5 | Redis MCP Server | 3.8.2 | In-Memory Store API | Отправка запросов для работы с данными key-value, JSON, TTL и векторным поиском, получение значений, метаданных и результатов поиска | RESP / mTLS |
| 12 | 70.6 | 3.7.4.6 | RAG-Anything MCP Server | 3.8.5 | Search & RAG API | Отправка запросов на индексирование, работу с графом знаний и извлечение, получение статуса индексирования и результатов поиска | OpenSearch REST API / HTTPS |
| 13 | 70.7 | 3.7.4.7 | OpenSearch MCP Server | 3.8.5 | Search & RAG API | Отправка запросов на поиск, фильтрацию и ранжирование профилей Person 360 и Organization 360, получение ранжированных профилей и метаданных поиска | OpenSearch REST API / HTTPS |
| 14 | 70.8 | 3.7.4.8 | Neo4j MCP Server | 3.8.6 | Graph Marts API | Отправка запросов на обход графа и Cypher-запросов, получение сущностей, связей, путей и результатов запросов | Bolt / mTLS |
| 15 | 70.9 | 3.7.4.9 | S3 MCP Server | 3.8.7 | Secure File Store API | Отправка запросов к бакетам, объектам и метаданным, получение данных объектов, метаданных и результатов операций | S3 API / HTTPS |
| 16 | 71 | 3.7.4.11.11 | DataHub MCP Client | 3.1.2 | DataHub MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 17 | 72.1 | 3.7.4.19 | Agent Memory MCP Server | 3.7.1.1 | User Memory | Чтение и обновление сведений о пользователе, предпочтений, настроек, целей и постоянного контекста | PostgreSQL Wire protocol / mTLS |
| 18 | 72.2 | 3.7.4.19 | Agent Memory MCP Server | 3.7.1.2 | Agent Memory | Чтение и обновление наблюдений агента, решений, опыта выполнения, усвоенного контекста и постоянного состояния | PostgreSQL Wire protocol / mTLS |
| 19 | 72.3 | 3.7.4.19 | Agent Memory MCP Server | 3.7.1.3 | Interaction History | Запись и получение диалогов, вызовов инструментов, ответов и событий взаимодействия | PostgreSQL Wire protocol / mTLS |
| 20 | 72.4 | 3.7.4.19 | Agent Memory MCP Server | 3.7.1.4 | Session Memory | Чтение и обновление контекста сессии, рабочего состояния и промежуточных результатов | PostgreSQL Wire protocol / mTLS |
| 21 | 72.5 | 3.7.4.18 | Knowledge Base MCP Server | 3.7.1.5 | Knowledge Base | Чтение и обновление структурированных фактов, сущностей, связей, правил, гипотез и моделей предметной области | PostgreSQL Wire protocol / mTLS |
| 22 | 72.6 | 3.7.4.17 | Skills MCP Server | 3.7.1.6 | Base Skills | Получение неизменяемых определений платформенных навыков, их версий и параметров выполнения | PostgreSQL Wire protocol / mTLS |
| 23 | 72.7 | 3.7.4.17 | Skills MCP Server | 3.7.1.7 | Shared Skills | Чтение и управление контролируемыми переиспользуемыми навыками, их версиями, состояниями публикации и правилами совместного использования | PostgreSQL Wire protocol / mTLS |
| 24 | 72.8 | 3.7.4.17 | Skills MCP Server | 3.7.1.8 | User Skills | Чтение и управление пользовательскими экземплярами навыков, адаптациями, конфигурациями и настройками активации | PostgreSQL Wire protocol / mTLS |
| 25 | 72.9 | 3.7.4.16 | Evolution MCP Server | 3.7.1.9 | Evolution | Запись и получение свидетельств выполнения, предложений изменений, оценок, состояний согласования и истории продвижения | PostgreSQL Wire protocol / mTLS |
| 26 | 72.10 | 3.7.4.13 | Capability Auth | 3.7.1.11 | Capability RBAC | Чтение сопоставлений пользователей и агентов с возможностями и разрешений на использование инструментов, ресурсов и промптов | PostgreSQL Wire protocol / mTLS |
| 27 | 72.11 | 3.7.4.14 | Tool Guard Middleware | 3.7.1.10 | Validations | Чтение цепочек предвалидации и поствалидации, конфигураций валидаторов и порядка выполнения | PostgreSQL Wire protocol / mTLS |
| 28 | 73 | 3.7.4.11.12 | Data & AI Lab MCP Client | 3.10.8 | Data & AI Lab MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 29 | 74 | 3.7.4.10 | Computational Services MCP Server | 3.7.5 | Computational Services Runtime | Получение результатов инференса, ответов LLM и результатов вычислений | REST API/HTTPS,  Kafka protocol / mTLS |
| 30 | 76 | 3.8.1 | Analytical Data Marts API | 3.5.4 | Analytical Data Marts | Получение бизнес-данных, справочных данных и измерений | Trino Client REST API / HTTPS |
| 31 | 77 | 3.8.2 | In-Memory Store API | 3.5.9 | In-Memory Store | Получение записей кэша | RESP/mTLS |
| 32 | 78 | 3.8.4 | Hot Marts API | 3.5.11 | Hot Storage | Получение событий, агрегатов и операционных снимков | ClickHouse / HTTPS |
| 33 | 79 | 3.8.5 | Search & RAG API | 3.5.14 | Search & RAG Store | Получение поисковых и RAG данных | OpenSearch API / HTTPS |
| 34 | 80 | 3.8.6 | Graph Marts API | 3.5.16 | Graph Store | Получение графовых данных | Bolt / mTLS |
| 35 | 81 | 3.8.7 | Secure File Store API | 3.5.17 | Secure File Store | Получение защищённых объектов | S3 API / HTTPS |
| 36 | 83.1 | 3.9.1 | Business Intelligence | 3.8.1 | Analytical Data Marts API | Получение аналитических данных | Trino Client Protocol / HTTPS |
| 37 | 83.2 | 3.9.1 | Business Intelligence | 3.8.4 | Hot Marts API | Получение горячих аналитических данных | ClickHouse HTTPS |
| 38 | 97 | 3.10.7 | Gitlab | 3.7.4 | MCP Server | CI/CD-развертывание MCP-сервера, инструментов, ресурсов и промптов | GitLab CI/CD, Kubernetes API / HTTPS |
| 39 | AI1 | 3.7.3 | AI Automation Runtime | 3.7.5 | Computational Services Runtime | Отправка запросов инференса из нод AI Agent, используемых ассистентами, получение ответов моделей и метаданных использования | LiteLLM Proxy API / HTTPS |
| 40 | AI2 | 3.7.2 | Enterprise AI Agents Runtime | 3.7.5 | Computational Services Runtime | Отправка запросов инференса к базовым моделям агентов, получение ответов моделей и метаданных использования | LiteLLM Proxy API / HTTPS |
| 41 | M1 | 3.7.4.11.1 | Trino MCP Client | 3.7.4.1 | Trino MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 42 | M2 | 3.7.4.11.2 | Superset MCP Client | 3.7.4.2 | Superset MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 43 | M3 | 3.7.4.11.3 | ClickHouse MCP Client | 3.7.4.3 | ClickHouse MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 44 | M4 | 3.7.4.11.4 | Kafka MCP Client | 3.7.4.4 | Kafka MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 45 | M5 | 3.7.4.11.5 | Redis MCP Client | 3.7.4.5 | Redis MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 46 | M6 | 3.7.4.11.6 | RAG-Anything MCP Client | 3.7.4.6 | RAG-Anything MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 47 | M7 | 3.7.4.11.7 | OpenSearch MCP Client | 3.7.4.7 | OpenSearch MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 48 | M8 | 3.7.4.11.8 | Neo4j MCP Client | 3.7.4.8 | Neo4j MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 49 | M9 | 3.7.4.11.9 | S3 MCP Client | 3.7.4.9 | S3 MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 50 | M10 | 3.7.4.11.10 | Computational Services MCP Client | 3.7.4.10 | Computational Services MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 51 | M11 | 3.7.4.11.16 | Agent Memory MCP Client | 3.7.4.19 | Agent Memory MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 52 | M12 | 3.7.4.11.15 | Knowledge Base MCP Client | 3.7.4.18 | Knowledge Base MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 53 | M13 | 3.7.4.11.14 | Skills MCP Client | 3.7.4.17 | Skills MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 54 | M14 | 3.7.4.11.13 | Evolution MCP Client | 3.7.4.16 | Evolution MCP Server | MCP-проксирование | MCP over HTTPS / SSE |
| 55 | M15 | 3.7.4.12 | HTTP/SSE Transport Server | 3.7.4.13 | Capability Auth | Отправка Bearer JWT, контекста пользователя и агента и запрашиваемой возможности, получение решения об авторизации и аутентифицированного контекста | FastMCP Auth Middleware / In-process |
| 56 | M16 | 3.7.4.13 | Capability Auth | 3.7.4.14 | Tool Guard Middleware | Отправка аутентифицированного контекста пользователя и агента, запрашиваемой возможности и решения об авторизации, получение провалидированного запроса или отказа | FastMCP Middleware / In-process |
| 57 | M17 | 3.7.4.14 | Tool Guard Middleware | 3.7.4.15 | MCP Request Router | Отправка провалидированных запросов к инструментам, ресурсам и промптам с контекстом пользователя и агента, получение результатов выполнения и ошибок | FastMCP / In-process |
| 58 | M18 | 3.7.4.15 | MCP Request Router | 3.7.4.11 | MCP Proxy Clients | Отправка маршрутизированных запросов к инструментам, ресурсам и промптам, получение MCP-ответов и ошибок | FastMCP ProxyClient / In-process |


---

<p align="center"><a href="C3-Слой-ИИ">← Назад</a> &nbsp;|&nbsp; <a href="C3-Рантайм-вычислительных-сервисов">Далее →</a></p>
