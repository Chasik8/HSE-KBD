# Роли пользователей и действия для каждой роли

Система определяет следующие роли пользователей. Каждая роль имеет специфические действия, связанные с безопасностью и доступом.

---

## Клиент (Customer)

*   **Регистрация и аутентификация.**
*   **Просмотр меню ресторанов.**
*   **Создание заказа**: выбор блюд, указание адреса доставки.
*   **Оплата заказа.**
*   **Отслеживание статуса заказа** (от создания до доставки).
*   **Отмена заказа** (до определенного статуса).
*   **Оставление отзывов** о заказе и ресторане.

---

## Владелец/Менеджер ресторана (Restaurant Manager)

*   **Регистрация ресторана** и управление профилем.
*   **Управление меню**: добавление/удаление/обновление блюд.
*   **Просмотр входящих заказов.**
*   **Подтверждение или отклонение заказа.**
*   **Обновление статуса приготовления** (например, "в приготовлении", "готово").
*   **Просмотр отчетов** по заказам и отзывам.

---

## Курьер (Courier)

*   **Регистрация и верификация.**
*   **Просмотр доступных заказов** для доставки в своем районе.
*   **Принятие заказа** для доставки.
*   **Обновление статуса доставки** (например, "в пути", "доставлено").
*   **Подтверждение получения оплаты** (если наличными).
*   **Просмотр истории доставок.**

---

## Администратор (Admin)

*   **Управление всеми пользователями**: регистрация, блокировка, редактирование.
*   **Управление ресторанами**: одобрение регистрации, удаление.
*   **Мониторинг заказов и платежей.**
*   **Генерация отчетов по системе** (финансовые, аналитические).
*   **Обработка споров и возвратов.**

---

Роли реализуются через систему аутентификации (например, JWT), с контролем доступа на основе ролей (RBAC).

---

# Объекты для хранения данных

Данные хранятся в реляционной базе данных (например, PostgreSQL). Основные сущности (таблицы):

*   **User**: Общая таблица для всех пользователей (клиенты, менеджеры, курьеры, админы). Содержит ID, email, пароль (хэш), роль, дату регистрации.
*   **Customer**: Расширение для клиентов. Содержит адрес, телефон, предпочтения.
*   **Restaurant**: Информация о ресторанах. ID, название, адрес, описание, рейтинг.
*   **Courier**: Расширение для курьеров. Текущая локация, статус доступности, транспорт.
*   **MenuItem**: Блюда в меню. ID, название, цена, описание, ресторан_ID (foreign key).
*   **Order**: Заказы. ID, клиент_ID, ресторан_ID, дата создания, статус (new, confirmed, cooking, ready, in_delivery, delivered, cancelled), общая сумма.
*   **OrderItem**: Детали заказа. ID, order_ID, menuItem_ID, количество, цена.
*   **Payment**: Платежи. ID, order_ID, сумма, метод (card, cash), статус (pending, paid, refunded).
*   **Delivery**: Доставка. ID, order_ID, courier_ID, адрес доставки, время доставки, статус.
*   **Review**: Отзывы. ID, order_ID, рейтинг, комментарий.

---

## Связи между объектами

*   **User (1:1)** с **Customer**, **Courier**, **RestaurantManager** (используя роль или подтаблицы для наследования).
*   **Restaurant (1:N)** с **MenuItem** (один ресторан имеет много блюд).
*   **Customer (1:N)** с **Order** (один клиент имеет много заказов).
*   **Restaurant (1:N)** с **Order** (один ресторан обрабатывает много заказов).
*   **Order (1:N)** с **OrderItem** (один заказ содержит много позиций).
*   **Order (1:1)** с **Payment** (каждый заказ имеет один платеж).
*   **Order (1:1)** с **Delivery** (каждый заказ имеет одну доставку).
*   **Courier (1:N)** с **Delivery** (один курьер выполняет много доставок).
*   **Order (1:N)** с **Review** (один заказ может иметь отзывы).

Это обеспечивает нормализацию данных (3NF), минимизируя дублирование.

---

# Схема объектной модели

Схема представлена в формате ER-диаграммы с использованием Mermaid (можно рендерить в GitHub или инструментах вроде Mermaid Live). Объекты и связи интегрированы в диаграмму.

```mermaid
erDiagram
USER ||--o{ CUSTOMER : "is"
USER ||--o{ COURIER : "is"
USER ||--o{ RESTAURANT_MANAGER : "is"
USER ||--o{ ADMIN : "is"

    RESTAURANT ||--|{ MENU_ITEM : "has"
    RESTAURANT ||--o{ ORDER : "processes"
    
    CUSTOMER ||--o{ ORDER : "places"
    
    ORDER ||--|{ ORDER_ITEM : "contains"
    ORDER ||--|| PAYMENT : "has"
    ORDER ||--|| DELIVERY : "requires"
    ORDER ||--o{ REVIEW : "receives"
    
    MENU_ITEM ||--|{ ORDER_ITEM : "is"
    
    COURIER ||--o{ DELIVERY : "performs"
    
    USER {
        int id PK
        string email
        string password_hash
        string role
        datetime created_at
    }
    
    CUSTOMER {
        int user_id PK,FK
        string address
        string phone
    }
    
    COURIER {
        int user_id PK,FK
        string location
        boolean available
    }
    
    RESTAURANT_MANAGER {
        int user_id PK,FK
        int restaurant_id FK
    }
    
    ADMIN {
        int user_id PK,FK
    }
    
    RESTAURANT {
        int id PK
        string name
        string address
        float rating
    }
    
    MENU_ITEM {
        int id PK
        int restaurant_id FK
        string name
        decimal price
        string description
    }
    
    ORDER {
        int id PK
        int customer_id FK
        int restaurant_id FK
        datetime created_at
        string status
        decimal total_amount
    }
    
    ORDER_ITEM {
        int id PK
        int order_id FK
        int menu_item_id FK
        int quantity
        decimal price
    }
    
    PAYMENT {
        int id PK
        int order_id FK
        decimal amount
        string method
        string status
    }
    
    DELIVERY {
        int id PK
        int order_id FK
        int courier_id FK
        string address
        datetime delivery_time
        string status
    }
    
    REVIEW {
        int id PK
        int order_id FK
        int rating
        string comment
    }