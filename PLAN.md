# PLAN.md — TradeTempo

Учебно-продакшен проект: клон аналитического сервиса [TradeOn Pulse](https://pulse.tradeon.space/ru) —
агрегатор цен и аналитика для трейдинга скинов CS2.

Цель двойная:
1. **Обучение** Django + Django REST Framework через реальные, продакшен-ориентированные задачи.
2. **Продукт** — рабочий REST API, к которому можно прикрутить фронтенд.

## Стек

| Слой | Выбор                                                          |
| --- |----------------------------------------------------------------|
| Python | 3.14+                                                          |
| Фреймворк | Django 6.x (LTS)                                               |
| API | Django REST Framework                                          |
| БД | PostgreSQL 16 (в Docker)                                       |
| Конфиг | `django-environ` + `.env`                                      |
| Фильтрация | `django-filter`                                                |
| Аутентификация | `djangorestframework-simplejwt` (+ `djoser` при необходимости) |
| Фоновые задачи | Celery + Redis (позже)                                         |
| Документация | `drf-spectacular` (OpenAPI)                                    |
| Тесты | `pytest` + `pytest-django` + `factory-boy`                     |

## Правила и ограничения

- **Только DRF.** Не пишем Django-views и шаблоны. Весь интерфейс — REST API
  (для ручной проверки — DRF Browsable API и `curl`/HTTPie).
- **Django берём необходимое:** ORM, модели, миграции, админка (готовый инструмент ввода
  данных, без кастомных view), сигналы, management-команды, middleware, настройки.
- **Одна задача за раз:** я даю задачу → ты присылаешь решение → я ревью → следующая.
- Каждая задача — законченный кусок продукта + конкретный учебный навык.

## Как работаем

1. Читаешь задачу и её критерии приёмки.
2. Реализуешь в отдельной ветке/коммите.
3. Прогоняешь `python manage.py check`, миграции, тесты.
4. Присылаешь решение на ревью.

**Шаблон критериев приёмки для любой задачи:**
- [ ] `python manage.py makemigrations && migrate` проходит без ошибок
- [ ] `python manage.py check` чистый
- [ ] тесты (`pytest`) зелёные
- [ ] эндпоинты отвечают корректным JSON
- [ ] нет N+1 запросов (где применимо)

---

# Фаза 0 — Фундамент и окружение

## 01. Инициализация проекта

**Что строим:** чистый Django-проект с разведёнными настройками.

**Что сделать:**
1. Виртуальное окружение; установить `Django`, `djangorestframework`, `django-environ`,
   `psycopg[binary]`; зафиксировать в `requirements.txt`.
2. `django-admin startproject config .` — пакет настроек называем `config`.
3. Развести настройки на `config/settings/base.py`, `dev.py`, `prod.py`:
   - `base.py` — общее: `INSTALLED_APPS`, `MIDDLEWARE`, `LANGUAGE_CODE="ru-ru"`,
     `TIME_ZONE="UTC"`, подключение `rest_framework`.
   - `dev.py` — `DEBUG=True`, SQLite, консольные логи.
   - `prod.py` — `DEBUG=False`, секреты только из окружения, `ALLOWED_HOSTS` из env.
   - `SECRET_KEY`, `DEBUG` — из `.env` через `django-environ`.
4. `.env` и `.env.example` (в примере — без реальных секретов).
5. `.gitignore`: `.env`, `__pycache__/`, `*.pyc`, `db.sqlite3`, `venv/`.
6. `DJANGO_SETTINGS_MODULE` → `config.settings.dev` (в `manage.py` или через `--settings`).

**Важно:** `migrate` **пока не запускаем** — в задаче 02 зададим `AUTH_USER_MODEL` *до*
первой миграции встроенных приложений (классическая грабля Django).

**Учимся:** структура проекта, `settings.py`, `manage.py`, переменные окружения, 12-factor.

**Критерии приёмки:**
- [ ] `python manage.py check` чисто
- [ ] `python manage.py runserver` стартует (warning о миграциях — норм)
- [ ] `DJANGO_SETTINGS_MODULE` переключается dev/prod без правок кода
- [ ] `.env` не в git, `.env.example` — в git
- [ ] `git status` чистый и осмысленный

## 02. Кастомная модель пользователя

**Модель:** `users.User` (приложение `users`), наследует `AbstractUser`.

**Набор полей:**
- `username = None` — убираем username, логин по email.
- `email` — `EmailField(unique=True)` — `USERNAME_FIELD`.
- `first_name`, `last_name` — из `AbstractUser` (оставляем).
- `avatar_url` — `URLField(blank=True, default="")`.
- `telegram_id` — `CharField(max_length=64, null=True, blank=True, unique=True)` (для Telegram-входа позже).
- `created_at` — `auto_now_add`; `updated_at` — `auto_now`.
- `USERNAME_FIELD = "email"`, `REQUIRED_FIELDS = []`.
- `objects = UserManager` — кастомный менеджер, `create_user`/`create_superuser` принимают email.

**Настройки:** `AUTH_USER_MODEL = "users.User"` в `base.py`.

**Админка:** `UserAdmin` — `list_display=(email, is_staff, is_superuser, date_joined)`,
`search_fields=(email, first_name, last_name)`, `ordering=("email",)`; поля для создания/редактирования под email.

**Учимся:** почему user-модель меняют сразу, `AbstractUser` vs `AbstractBaseUser`, кастомный менеджер, миграции.

**Критерии приёмки:**
- [ ] `makemigrations users` создаёт миграцию до любых `migrate`
- [ ] `migrate` проходит, `createsuperuser` создаёт юзера по email
- [ ] пользователь виден в админке, логин в админку работает

## 03. PostgreSQL в Docker

**Что строим:** `docker-compose.yml` с Postgres 16 + подключение из settings.

**Что сделать:**
1. `docker-compose.yml`: сервис `db` (image `postgres:16`), volume для данных,
   `healthcheck` (`pg_isready`), переменные `POSTGRES_DB/USER/PASSWORD` из `.env`.
2. В `base.py`/`dev.py`: подключение к Postgres через `DATABASES` (драйвер `psycopg`),
   параметры `HOST`, `PORT`, `NAME`, `USER`, `PASSWORD` из env.
3. В `prod.py` — те же параметры, но обязательные из окружения (не хардкод).

**Учимся:** окружение, подключение к БД, почему для продакшена Postgres, а не SQLite
(типы, транзакции, JSONB, полнотекст, параллелизм).

**Критерии приёмки:**
- [ ] `docker compose up -d db` поднимает здоровый контейнер
- [ ] `migrate` применяет миграции в Postgres
- [ ] данные переживают перезапуск контейнера (volume)

---

# Фаза 1 — Домен: предметы и площадки

## 04. Модели `Item` и `Marketplace`

**Приложение:** `items`.

### Модель `Item` (скин CS2)

**Набор полей:**
- `name` — `CharField(max_length=200, unique=True)` — напр. `"AWP | Gungnir"`.
- `weapon` — `CharField(max_length=50, choices=WEAPON_CHOICES)` (AWP, AK-47, M4A4, Glock-18, Desert Eagle, Knife, Gloves, …).
- `category` — `CharField(max_length=50, choices=CATEGORY_CHOICES)` (rifle, pistol, smg, heavy, knife, gloves, sticker, other).
- `rarity` — `CharField(max_length=50, choices=RARITY_CHOICES)` (consumer, industrial, mil_spec, restricted, classified, covert, contraband).
- `collection` — `CharField(max_length=100, blank=True)` — коллекция.
- `exterior` — `CharField(max_length=50, choices=EXTERIOR_CHOICES)` (factory_new, minimal_wear, field_tested, well_worn, battle_scarred).
- `image_url` — `URLField(blank=True)`.
- `is_stattrak` — `BooleanField(default=False)`.
- `is_souvenir` — `BooleanField(default=False)`.
- `created_at` — `auto_now_add`; `updated_at` — `auto_now`.

**Meta:** `ordering=("name",)`, индексы на `rarity`, `weapon`, `category` (по ним будут фильтры).

### Модель `Marketplace` (площадка)

**Набор полей:**
- `name` — `CharField(max_length=100, unique=True)` (Steam, CS.MONEY, DMarket, Buff, Skinport, Waxpeer, …).
- `slug` — `SlugField(unique=True)`.
- `url` — `URLField(blank=True)`.
- `currency` — `CharField(max_length=3, default="USD")`.
- `is_active` — `BooleanField(default=True)`.
- `priority` — `PositiveSmallIntegerField(default=0)` — порядок в таблице.
- `created_at`, `updated_at`.

**Meta:** `ordering=("priority", "name")`.

**Админка (обе модели):** `ItemAdmin` — `list_display=(name, weapon, rarity, exterior, is_stattrak)`,
`search_fields=(name,)`, `list_filter=(weapon, rarity, category, exterior, is_stattrak)`.
`MarketplaceAdmin` — `list_display=(name, slug, currency, is_active, priority)`, `search_fields=(name, slug)`,
`list_filter=(is_active,)`.

**Учимся:** поля модели, `choices`, индексы, `Meta`, `__str__`, админка как инструмент.

**Критерии приёмки:** миграции применяются; обе модели редактируются в админке; фильтры/поиск в админке работают.

## 05. Модель `Price` (котировка)

**Приложение:** `items`.

**Набор полей:**
- `item` — `ForeignKey(Item, on_delete=CASCADE, related_name="prices")`.
- `marketplace` — `ForeignKey(Marketplace, on_delete=CASCADE, related_name="prices")`.
- `price` — `DecimalField(max_digits=12, decimal_places=2)`.
- `currency` — `CharField(max_length=3, default="USD")`.
- `float_value` — `FloatField(null=True, blank=True)` — float конкретного оффера.
- `recorded_at` — `DateTimeField(default=timezone.now, db_index=True)`.

**Meta:** `ordering=("-recorded_at",)`; составной индекс `(item, marketplace, recorded_at)`.

**Админка:** `PriceAdmin` — `list_display=(item, marketplace, price, currency, recorded_at)`,
`list_filter=(marketplace, currency)`, `search_fields=(item__name,)`, `raw_id_fields=(item,)` (когда item'ов станет много).

**Учимся:** FK-отношения, `related_name`, временные ряды, индексы под реальные запросы, `DecimalField` для денег.

**Критерии приёмки:** миграция проходит; в админке можно добавить цену предмета на площадке; `Price.objects.filter(item=..., marketplace=...)` возвращает последние котировки первыми.

---

# Фаза 2 — Первые API на DRF

## 06. Сериализаторы + ViewSet + Router (list/retrieve)

**API (только чтение):**
- `GET /api/items/` — список предметов.
- `GET /api/items/{id}/` — карточка предмета.
- `GET /api/marketplaces/` — список площадок.
- `GET /api/marketplaces/{id}/` — карточка площадки.

**Сериализаторы:**
- `ItemSerializer` — `ModelSerializer`, поля: `id, name, weapon, category, rarity, collection, exterior, image_url, is_stattrak, is_souvenir`.
- `MarketplaceSerializer` — `ModelSerializer`, все поля кроме служебных (или явно: `id, name, slug, url, currency, is_active, priority`).

**View:** `ItemViewSet`, `MarketplaceViewSet` — `ReadOnlyModelViewSet`; `queryset` через `select_related`/без лишнего; подключить `DefaultRouter` в `config/urls.py` под префикс `api/`.

**Учимся:** `Serializer`, `ModelSerializer`, `ViewSet`, `ReadOnlyModelViewSet`, Router, маршрутизация DRF.

**Критерии приёмки:** оба эндпоинта отдают JSON; в Browsable API видны list/retrieve; статусы 200/404 корректны.

## 07. Валидация и кастомные поля

**Что строим:** расширяем сериализаторы бизнес-логикой.

**Что сделать:**
- В `ItemSerializer` — `SerializerMethodField` для human-readable значений: `weapon_display`, `rarity_display`, `exterior_display` (через `get_<field>_display()`).
- `MarketplaceSerializer` — метод `get_full_url` или маскирование служебных полей.
- read/write разделение: пока модели read-only, но продемонстрировать `validate_*` (например, на будущей записи Price): `validate_price` — неотрицательная, `validate` — логика между полями.
- `source=` для переименования поля в API-ответе (например, `created_at` → `created`).

**Учимся:** жизненный цикл сериализатора, `validate_<field>` / `validate`, `SerializerMethodField`, `source`, read-only vs write-only.

**Критерии приёмки:** эндпоинты отдают кастомные поля; валидаторы отрабатывают на невалидных данных (проверить вручную или тестом).

## 08. Вложенные данные и «актуальная цена»

**API:**
- `GET /api/items/{id}/` — предмет + его цены по площадкам (актуальная цена).
- `GET /api/items/` — список предметов + мин/макс цена и спред (агрегация).

**Сериализаторы:**
- `PriceSerializer` — `id, marketplace, price, currency, float_value, recorded_at` (marketplace можно вложить как `{id, name, slug}`).
- `ItemListSerializer` — поля Item + `min_price`, `max_price` (через `annotate`).
- `ItemDetailSerializer` — поля Item + вложенные `prices` (последняя цена по каждой площадке) и/или `latest_price`.

**Оптимизация:** последняя цена по площадке — через `prefetch_related` + `Prefetch` с нужным queryset, либо `Subquery`/оконные функции. Список — через `annotate(Min/Max("prices__price"))`. Проверить отсутствие N+1.

**Учимся:** nested serializers, `Prefetch`, `annotate`/`aggregate`, избежание N+1, разница list/detail сериализаторов.

**Критерии приёмки:** карточка предмета показывает актуальную цену по каждой площадке; список — мин/макс/спред; число SQL-запросов не растёт с числом предметов (проверить в `django-debug-toolbar` или `assertNumQueries`).

---

# Фаза 3 — Фильтрация, пагинация, оптимизация

## 09. Фильтрация, поиск, сортировка, пагинация

**API:** `GET /api/items/` с параметрами.

**Что сделать:**
- `django-filter`: `ItemFilter` (фильтр по `weapon`, `rarity`, `category`, `exterior`, `is_stattrak`, диапазон цены через `min_price`/`max_price` — кастомный метод).
- `SearchFilter` — по `name`, `collection`.
- `OrderingFilter` — по `name`, `rarity`, `min_price`, `created_at`.
- `PageNumberPagination` с настраиваемым `page_size` и параметром `page_size`.
- `MarketplaceFilter` — по `is_active`, `currency`.

**Учимся:** `django-filter` + `FilterSet`, `SearchFilter`, `OrderingFilter`, пагинация, кастомные фильтры.

**Критерии приёмки:** `?weapon=awp&rarity=covert` фильтрует; `?search=gungnir` ищет; `?ordering=-min_price` сортирует; `?page=2` работает и возвращает `count`/`next`/`previous`.

## 10. Агрегация и оптимизация запросов

**Что строим:** аналитические эндпоинты + проверка производительности.

**API (примеры):**
- `GET /api/marketplaces/{id}/stats/` — по площадке: число предметов, средняя цена, мин/макс.
- `GET /api/items/{id}/price-history/` — история цен (с фильтром по периоду и площадке).

**Что сделать:**
- `select_related`/`prefetch_related` на всех горячих queryset.
- `annotate` + `aggregate` (Count/Min/Max/Avg).
- Группировка истории по периоду (1d/7d/30d) — `TruncDate`/`TruncDay`.
- Подключить `django-debug-toolbar`, убедиться в отсутствии N+1 и избыточных запросов.

**Учимся:** ORM-агрегация, `Trunc*`, оптимизация QuerySet, профилирование.

**Критерии приёмки:** эндпоинты отвечают; число запросов к БД не растёт с числом объектов; debug-toolbar показывает отсутствие дублирующихся запросов.

---

# Фаза 4 — Аутентификация и права доступа

## 11. JWT-аутентификация + регистрация/вход

**API:**
- `POST /api/auth/register/` — регистрация (email + password).
- `POST /api/auth/token/` — получение access/refresh.
- `POST /api/auth/token/refresh/` — обновление access.
- `GET /api/auth/me/` — текущий пользователь.

**Что сделать:**
- `djangorestframework-simplejwt` (или `djoser` для готовых эндпоинтов регистрации).
- `DEFAULT_AUTHENTICATION_CLASSES = [JWTAuthentication]`; `DEFAULT_PERMISSION_CLASSES` — по умолчанию `IsAuthenticatedOrReadOnly` (чтение публично, запись — под токеном).
- `UserSerializer` — `id, email, first_name, last_name, avatar_url`.
- Регистрация: создать пользователя через `UserManager`, вернуть сериализатор.

**Учимся:** authentication classes, access/refresh токены, lifecycle токенов, регистрация.

**Критерии приёмки:** без токена — только чтение; с токеном — запись; `/me/` возвращает данные по токену; refresh работает.

## 12. Права доступа и throttling

**Что сделать:**
- Кастомные permissions: `IsOwnerOrReadOnly` (владелец или чтение).
- Скоупинг `get_queryset` по `request.user` (пользователь видит только свои объекты).
- Throttling: `AnonRateThrottle` (жёсткий лимит для анонимов) и `UserRateThrottle`; настройка `DEFAULT_THROTTLE_RATES`.
- Отдельные лимиты для тяжёлых эндпоинтов (агрегации) через `throttle_scope`.

**Учимся:** permissions, ownership, `get_queryset`-скоупинг, throttling.

**Критерии приёмки:** аноним получает 429 при превышении лимита; пользователь не видит чужое; владелец может менять свои объекты.

---

# Фаза 5 — Пользовательские данные

## 13. `Watchlist` и `WatchlistItem` (списки)

**Приложение:** `watchlists`.

### Модель `Watchlist`
- `owner` — `ForeignKey(User, on_delete=CASCADE, related_name="watchlists")`.
- `name` — `CharField(max_length=100)`.
- `created_at`, `updated_at`.
- **Meta:** `unique_together = ("owner", "name")`.

### Модель `WatchlistItem`
- `watchlist` — `ForeignKey(Watchlist, on_delete=CASCADE, related_name="items")`.
- `item` — `ForeignKey(Item, on_delete=CASCADE, related_name="watchlist_items")`.
- `target_price` — `DecimalField(max_digits=12, decimal_places=2, null=True, blank=True)`.
- `created_at`.
- **Meta:** `unique_together = ("watchlist", "item")`.

**API (всё — только для владельца):**
- `GET /api/watchlists/` — свои списки.
- `POST /api/watchlists/` — создать список.
- `GET/PATCH/DELETE /api/watchlists/{id}/` — просмотр/правка/удаление.
- `POST /api/watchlists/{id}/items/` — добавить предмет (с `target_price`).
- `DELETE /api/watchlists/{id}/items/{item_id}/` — убрать предмет.

**Сериализаторы:**
- `WatchlistSerializer` — `id, name, created_at, items_count`.
- `WatchlistItemSerializer` — `id, item, target_price, created_at`.
- `WatchlistDetailSerializer` — `WatchlistSerializer` + вложенные `items` (с `item` развёрнутым: `id, name, rarity`, и `latest_price`).
- Вложенное создание через `WatchlistItemSerializer` с проверкой, что `watchlist` принадлежит `request.user`.

**Админка:** `WatchlistAdmin`, `WatchlistItemAdmin` (list_display с owner/watchlist/item, `list_filter` по owner).

**Учимся:** M2M/`through`, вложенная запись, скоупинг по владельцу, nested serializers на запись.

**Критерии приёмки:** пользователь видит только свои списки; чужой список возвращает 404/403; вложенное создание проверяет владельца; дубликат предмета в списке отклоняется (400).

## 14. `Purchase` (учёт закупок) + расчёт P&L

**Приложение:** `purchases`.

### Модель `Purchase`
- `owner` — `ForeignKey(User, on_delete=CASCADE, related_name="purchases")`.
- `item` — `ForeignKey(Item, on_delete=CASCADE, related_name="purchases")`.
- `marketplace` — `ForeignKey(Marketplace, on_delete=CASCADE, related_name="purchases")`.
- `buy_price` — `DecimalField(max_digits=12, decimal_places=2)`.
- `quantity` — `PositiveIntegerField(default=1)`.
- `bought_at` — `DateTimeField(default=timezone.now)`.
- `created_at`.

**API (только владелец):**
- `GET /api/purchases/` — свои закупки.
- `POST /api/purchases/` — добавить закупку.
- `GET/PATCH/DELETE /api/purchases/{id}/`.
- `GET /api/purchases/summary/` — агрегированный P&L (общая стоимость, текущая стоимость, прибыль, %).

**Сериализаторы:**
- `PurchaseSerializer` — поля модели + вычисляемые `current_price` (последняя цена предмета на площадке покупки, fallback на лучшую), `profit` (`(current_price - buy_price) * quantity`), `profit_percent`.
- `PurchaseSummarySerializer` — `total_invested`, `total_current`, `total_profit`, `total_profit_percent`.

**Админка:** `PurchaseAdmin` — `list_display=(owner, item, marketplace, buy_price, quantity, bought_at)`, `list_filter=(marketplace, bought_at)`, `search_fields=(item__name,)`.

**Учимся:** вычисляемая бизнес-логика, аннотации, `SerializerMethodField` для расчётов, сводная статистика.

**Критерии приёмки:** в ответе закупки есть `current_price`/`profit`/`profit_percent`; summary корректно суммирует; вычисления не грузят БД лишними запросами.

---

# Фаза 6 — Продвинутый DRF и продакшен-фичи

## 15. `Alert` + фоновые проверки

**Приложение:** `alerts`.

### Модель `Alert`
- `owner` — `ForeignKey(User, on_delete=CASCADE, related_name="alerts")`.
- `item` — `ForeignKey(Item, on_delete=CASCADE, related_name="alerts")`.
- `marketplace` — `ForeignKey(Marketplace, on_delete=CASCADE, null=True, blank=True, related_name="alerts")` (пусто = любая площадка).
- `condition` — `CharField(choices=CONDITION_CHOICES)` (`price_below`, `price_above`, `spread_above`).
- `threshold` — `DecimalField(max_digits=12, decimal_places=2)`.
- `is_active` — `BooleanField(default=True)`.
- `last_triggered_at` — `DateTimeField(null=True, blank=True)`.
- `created_at`, `updated_at`.

**API (владелец):** CRUD `/api/alerts/` + `POST /api/alerts/{id}/toggle/` (вкл/выкл).

**Фоновые проверки:** management-команда (или Celery-таск) `check_alerts` — по активным алертам взять последнюю цену, при выполнении условия залогировать/отметить `last_triggered_at`. Уведомления в Telegram — позже (заглушка: `print`/лог).

**Сериализаторы:** `AlertSerializer` (поля + human-readable `condition_display`), `AlertToggleSerializer`.

**Учимся:** сигналы vs фоновые задачи, периодические задачи, `Q`-объекты/условия, выбор стратегии уведомлений.

**Критерии приёмки:** алерты CRUD работают; команда корректно находит сработавшие алерты и не дублирует срабатывание.

## 16. API-ключи и кастомная аутентификация

**Приложение:** `apikeys` (или в `users`).

### Модель `ApiKey`
- `user` — `ForeignKey(User, on_delete=CASCADE, related_name="api_keys")`.
- `name` — `CharField(max_length=100)` — метка ключа.
- `key` — `CharField(max_length=64, unique=True)` (хранить только хеш, отдавать ключ один раз при создании).
- `prefix` — `CharField(max_length=12)` — для отображения (`sk_...abcd`).
- `is_active` — `BooleanField(default=True)`.
- `created_at`, `last_used_at` — `DateTimeField(null=True, blank=True)`.

**Что сделать:**
- Кастомный `ApiKeyAuthentication(BaseAuthentication)` — читает ключ из заголовка `Authorization: Bearer <key>` или `X-Api-Key`, ищет пользователя, проверяет `is_active`, обновляет `last_used_at`.
- Генерация ключа: `secrets.token_urlsafe`, в БД — хеш (например, `hashlib.sha256`).
- Эндпоинты: `POST /api/api-keys/` (создать, вернуть ключ единожды), `GET /api/api-keys/` (список с `prefix`, без ключа), `DELETE /api/api-keys/{id}/`.
- Кастомный throttling, привязанный к API-ключу/тарифу.

**Учимся:** свой authentication backend, `has_permission`/`authenticate`, безопасное хранение секретов, одноразовая выдача ключа.

**Критерии приёмки:** запрос с валидным ключом аутентифицирует пользователя; невалидный/неактивный — 401; ключ в БД захеширован; список не раскрывает ключ.

## 17. Тарифы и подписки

**Приложение:** `billing` (или `plans`).

### Модель `Plan`
- `name` — `CharField(max_length=100, unique=True)` (Starter/Medium/Premium).
- `code` — `SlugField(unique=True)` (starter/medium/premium).
- `price_monthly` — `DecimalField(max_digits=8, decimal_places=2)`.
- `max_marketplaces` — `PositiveIntegerField(default=0)` (0 = без лимита).
- `max_alerts` — `PositiveIntegerField(default=0)`.
- `max_watchlists` — `PositiveIntegerField(default=0)`.
- `features` — `JSONField(default=dict)` — список фич/флагов.
- `is_active` — `BooleanField(default=True)`.

### Модель `Subscription`
- `user` — `ForeignKey(User, on_delete=CASCADE, related_name="subscriptions")`.
- `plan` — `ForeignKey(Plan, on_delete=CASCADE, related_name="subscriptions")`.
- `status` — `CharField(choices=STATUS_CHOICES)` (`active`, `canceled`, `expired`).
- `started_at` — `DateTimeField(default=timezone.now)`.
- `expires_at` — `DateTimeField(null=True, blank=True)`.
- `created_at`.

**Что сделать:**
- Эндпоинты: `GET /api/plans/` (публично), `POST /api/subscriptions/` (выбрать тариф), `GET /api/subscriptions/me/` (текущая подписка и лимиты).
- Permission-классы, ограничивающие действия по тарифу (например, `HasActiveSubscription`, проверка лимитов `max_alerts`/`max_watchlists` при создании).
- Композиция permission-классов в ViewSet.

**Учимся:** проектирование прав по плану, композиция permissions, `JSONField`, проверка лимитов.

**Критерии приёмки:** список тарифов доступен; пользователь может подписаться; превышение лимита возвращает 403 с понятным сообщением.

## 18. Тесты

**Что сделать:**
- `pytest` + `pytest-django` + `factory-boy` + `pytest-django`.
- Фабрики: `UserFactory`, `ItemFactory`, `MarketplaceFactory`, `PriceFactory`, `WatchlistFactory`, `PurchaseFactory`.
- Тесты API через `APITestCase`/`APIClient`:
  - доступ (аноним/владелец/чужой пользователь);
  - CRUD всех основных эндпоинтов;
  - валидация (некорректные данные → 400);
  - пагинация/фильтрация;
  - вычисляемые поля (P&L, актуальная цена);
  - throttling.
- Мокинг времени (`freezegun`) и внешних зависимостей.

**Учимся:** `pytest-django`, `APIClient`, фабрики, изоляция тестов, мокинг.

**Критерии приёмки:** `pytest` зелёный; ключевые сценарии покрыты; тесты не зависят от порядка и не трогают реальную БД.

## 19. OpenAPI-документация и health-check

**Что сделать:**
- `drf-spectacular`: `Schema` + `SpectacularAPIView`, `SpectacularSwaggerView` (Swagger UI), `SpectacularRedocView`.
- Эндпоинты: `/api/schema/`, `/api/docs/` (Swagger), `/api/redoc/`.
- Эндпоинт `GET /api/health/` — проверка БД (и опционально Redis/Celery).
- Логирование (`LOGGING`): консоль в dev, файл/ротация в prod.

**Учимся:** авто-документация API, OpenAPI, observability, health-check.

**Критерии приёмки:** Swagger/Redoc отдают схему; `health` возвращает 200 и состояние БД; логи пишутся.

## 20. Деплой и CI

**Что сделать:**
- `Dockerfile` — многоступенчатая сборка, `gunicorn`/`uvicorn` + статика (если появится), non-root пользователь.
- `docker-compose.yml` расширить: `web` + `db` (+ `redis`/`worker`, если есть Celery).
- CI (GitHub Actions): `pip install` → `check` → `makemigrations --check` → `migrate` → `pytest`.
- Переменные окружения в CI через secrets; `.env.example` актуален.

**Учимся:** контейнеризация, пайплайн, продакшен-сборка, non-root, проверка миграций в CI.

**Критерии приёмки:** образ собирается; `docker compose up` поднимает сервис; CI зелёный на PR.

---

## Дальше (опционально)

- [ ] Live-лента «купи-продай» через WebSocket (Django Channels + DRF).
- [ ] Импорт цен с реальных площадок (scraping/API) и нормализация.
- [ ] Реферальная программа.
- [ ] Redis-кэширование горячих эндпоинтов (цены, тренды).
- [ ] Фоновая пересборка агрегатов (материализованные представления).
