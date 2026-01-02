**Глава 1: Знакомство и старт (Основы)**
*   1.1. Введение в PostgreSQL: Что это такое и где применяется.
*   1.2. Установка сервера и создание базы данных.
*   1.3. Клиенты для работы: Графические (pgAdmin, DBeaver) и консольные (psql).
*   1.4. Базовые концепции: База данных, схемы, таблицы.

**Глава 2: Фундамент реляционных баз и SQL (DDL и DML)**
*   2.1. Реляционная модель: Отношения, кортежи, атрибуты.
*   2.2. Проектирование БД: ER-диаграммы (связи 1:1, 1:M, M:M) и Нормализация (1НФ, 2НФ, 3НФ, BCNF).
*   2.3. Определение структуры данных (DDL): CREATE, ALTER, DROP таблиц.
*   2.4. Ограничения (Constraints): PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK.
*   2.5. Операции с данными (CRUD): INSERT, SELECT, UPDATE, DELETE.
> *Практика: Спроектировать ER-схему для приложения "Список рецептов". Написать SQL для создания таблиц.*

**Глава 3: Базовые и Продвинутые запросы (DQL)**
*   3.1. Фильтрация и операторы: WHERE, LIKE, IN, BETWEEN, логические операторы.
*   3.2. Сортировка, пагинация и уникальность: ORDER BY, LIMIT, OFFSET, DISTINCT.
*   3.3. Подзапросы: Скалярные, IN/EXISTS, подзапросы в FROM.
*   3.4. Соединения (JOINs): Неявное соединение, CROSS JOIN, INNER JOIN, LEFT/RIGHT/FULL OUTER JOIN.
*   3.5. Операции над множествами: UNION (с и без ALL), INTERSECT, EXCEPT.

**Глава 4: Специфика PostgreSQL — Типы данных и Инструментарий**
*   4.1. Базовые типы данных:
    *   Числа: integer, bigint, numeric (для денег), real/double.
    *   Строки: text vs varchar.
    *   Временные метки: timestamp vs timestamptz.
*   4.2. Составные и специальные типы данных: Массивы, перечисления (ENUM), JSONB (неструктурированные данные).
*   4.3. Встроенные функции:
    *   Строковые (substring, concat, regex).
    *   Работа с датами (date_trunc, interval).
    *   COALESCE и NULLIF.
*   4.4. Условная логика: CASE WHEN ... THEN ... ELSE.
*   4.5. Группировка и Агрегация: GROUP BY, HAVING, агрегатные функции (count, sum, avg, min, max, string_agg, array_agg).

**Глава 5: Внутреннее устройство (Internals)**
*   5.1. Архитектура процессов и памяти: Postmaster, Backends, shared_buffers, work_mem, Toast.
*   5.2. MVCC (Multi-Version Concurrency Control):
    *   Физика INSERT, UPDATE, DELETE (версионирование строк).
    *   Системные столбцы: xmin, xmax, ctid.
    *   Почему COUNT(*) работает медленно.
*   5.3. VACUUM, Autovacuum и Bloat: Очистка мертвых строк, Transaction ID Wraparound, Visibility Map.
*   5.4. Write-Ahead Logging (WAL): Журналирование транзакций, Checkpoints, Crash Recovery.

**Глава 6: Продвинутый SQL и Аналитика**
*   6.1. Индексы (Indexing):
    *   B-Tree, GIN, GiST, BRIN.
    *   Типы сканирования: Seq Scan, Index Scan, Bitmap Heap Scan, Index Only Scan.
    *   Составные, частичные и функциональные индексы.
*   6.2. Оконные функции (Window Functions):
    *   OVER, PARTITION BY, ORDER BY.
    *   Ранжирование (row_number, rank) и аналитика (lead, lag).
*   6.3. CTE (Common Table Expressions): Конструкция WITH, Рекурсивные CTE (иерархии).

**Глава 7: Оптимизация производительности (Query Tuning)**
*   7.1. Анализ планов запросов: EXPLAIN и EXPLAIN (ANALYZE, BUFFERS). Узлы, cost, rows estimate.
*   7.2. Статистика PostgreSQL: Таблица pg_statistic, команда ANALYZE.
*   7.3. Оптимизация JOINs: Алгоритмы Nested Loop, Hash Join, Merge Join.
> *Практика: Сгенерировать 1 млн записей "Дневника снов", написать запрос поиска по тексту и оптимизировать его с помощью GIN-индекса, анализируя EXPLAIN.*

**Глава 8: Транзакции, Блокировки и Интеграция с кодом (Backend/Java)**
*   8.1. Транзакции: Свойства ACID, Уровни изоляции (Read Committed, Repeatable Read, Serializable).
*   8.2. Аномалии транзакций: Dirty Read, Non-repeatable Read, Phantom Read.
*   8.3. Блокировки (Locking):
    *   Уровни таблиц и строк (SELECT FOR UPDATE).
    *   Deadlocks (взаимоблокировки).
    *   Advisory Locks (блокировки на уровне приложения).
*   8.4. Подключения: Почему создание соединения дорого, Connection Pooling (PgBouncer, HikariCP).

**Глава 9: Администрирование и Архитектура (Уровень Expert)**
*   9.1. Конфигурация сервера (postgresql.conf): Память, диски, WAL, pg_stat_statements.
*   9.2. Бэкапы и восстановление: Logical (pg_dump), Physical (pg_basebackup, pgBackRest), PITR (Point-In-Time Recovery).
*   9.3. Репликация и отказоустойчивость: Физическая потоковая (Master-Replica), Синхронная vs Асинхронная, Логическая репликация, Patroni (HA).
*   9.4. Масштабирование: Декларативное партиционирование (Range, List, Hash), Шардинг (введение в Citus).