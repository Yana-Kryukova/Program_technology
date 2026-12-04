# Практика по LINQ: задания

Сегодня закрепляем LINQ на практике. Работаем на одной модели: клиенты, заказы, позиции заказов, товары, категории. Решения писать самостоятельно: подсказки и ожидаемые результаты есть, готовых ответов нет.

**План занятия (40 минут):**

| Время | Что делаем |
|-------|-----------|
| 0–5 мин | Разминка (устные вопросы) |
| 5–12 мин | Короткое повторение теории |
| 12–22 мин | Блок 1: LINQ to Objects, задачи 1–4 |
| 22–32 мин | Блок 2: EF Core и `IQueryable`, задачи 5–8 |
| 32–38 мин | Блок 3: поиск ошибок |
| 38–40 мин | Итоги и домашнее задание |

---

## 0. Подготовка проекта

Нужен .NET 8 или новее и Docker (для PostgreSQL в блоке 2).

```bash
dotnet new console -n LinqPractice
cd LinqPractice
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL

docker run --name linq-pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16
```

### Models.cs

```csharp
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Age { get; set; }
    public string City { get; set; } = "";
    public List<Order> Orders { get; set; } = new();
}

public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public List<Product> Products { get; set; } = new();
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int CategoryId { get; set; }
    public Category Category { get; set; } = null!;
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public Customer Customer { get; set; } = null!;
    public DateTime CreatedAt { get; set; }
    public decimal Total { get; set; }
    public List<OrderItem> Items { get; set; } = new();
}

public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public Order Order { get; set; } = null!;
    public int ProductId { get; set; }
    public Product Product { get; set; } = null!;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

// DTO для задачи 5
public class CustomerStatsDto
{
    public string Name { get; init; } = "";
    public decimal TotalSpent { get; init; }
    public int OrdersCount { get; init; }
}
```

### SeedData.cs

```csharp
public static class SeedData
{
    public static (List<Customer> Customers, List<Product> Products, List<Order> Orders) Build()
    {
        // Npgsql требует DateTimeKind.Utc для timestamptz
        static DateTime D(int y, int m, int d) => new(y, m, d, 0, 0, 0, DateTimeKind.Utc);

        static Customer C(int id, string name, int age, string city) =>
            new() { Id = id, Name = name, Age = age, City = city };

        static Product P(int id, string name, decimal price, Category cat) =>
            new() { Id = id, Name = name, Price = price, CategoryId = cat.Id, Category = cat };

        static Order O(int id, Customer c, DateTime date, params (Product Product, int Qty)[] lines)
        {
            var order = new Order { Id = id, CustomerId = c.Id, Customer = c, CreatedAt = date };
            var itemId = id * 10;
            foreach (var (product, qty) in lines)
            {
                order.Items.Add(new OrderItem
                {
                    Id = ++itemId,
                    OrderId = id, Order = order,
                    ProductId = product.Id, Product = product,
                    Quantity = qty,
                    UnitPrice = product.Price
                });
            }
            order.Total = order.Items.Sum(i => i.Quantity * i.UnitPrice);
            c.Orders.Add(order);
            return order;
        }

        var notebooks   = new Category { Id = 1, Name = "Ноутбуки" };
        var phones      = new Category { Id = 2, Name = "Телефоны" };
        var accessories = new Category { Id = 3, Name = "Аксессуары" };

        var notebookPro = P(1, "Ноутбук Pro",   120_000m, notebooks);
        var notebookAir = P(2, "Ноутбук Air",    80_000m, notebooks);
        var phoneX      = P(3, "Смартфон X",     70_000m, phones);
        var phoneMini   = P(4, "Смартфон Mini",  40_000m, phones);
        var headphones  = P(5, "Наушники",        8_000m, accessories);
        var charger     = P(6, "Зарядка",         2_000m, accessories);
        var cover       = P(7, "Чехол",           1_500m, accessories);

        var ivan  = C(1, "Иван",  25, "Москва");
        var anna  = C(2, "Анна",  17, "Казань");
        var boris = C(3, "Борис", 34, "Москва");
        var darya = C(4, "Дарья", 19, "Новосибирск");
        var egor  = C(5, "Егор",  16, "Казань");
        var vera  = C(6, "Вера",  42, "Москва");

        var orders = new List<Order>
        {
            O(1, ivan,  D(2026, 1, 10), (notebookPro, 1), (cover, 1)),
            O(2, ivan,  D(2026, 2,  5), (headphones, 2)),
            O(3, anna,  D(2026, 2, 14), (charger, 3)),
            O(4, boris, D(2026, 3,  1), (phoneX, 1), (headphones, 1)),
            O(5, boris, D(2026, 3, 20), (notebookAir, 1)),
            O(6, darya, D(2026, 4,  2), (phoneMini, 1), (cover, 2)),
            O(7, vera,  D(2026, 4, 15), (notebookPro, 1), (headphones, 1), (charger, 1)),
            O(8, vera,  D(2026, 5,  1), (cover, 1)),
        };

        var customers = new List<Customer> { ivan, anna, boris, darya, egor, vera };
        var products  = new List<Product> { notebookPro, notebookAir, phoneX, phoneMini, headphones, charger, cover };

        return (customers, products, orders);
    }
}
```

### ShopContext.cs

Флаг `logSql` включает вывод SQL в консоль. В блоке 2 смотрим, что именно уходит в базу.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging;

public class ShopContext : DbContext
{
    private readonly bool _logSql;

    public ShopContext(bool logSql = false) => _logSql = logSql;

    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Category> Categories => Set<Category>();
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();

    protected override void OnConfiguring(DbContextOptionsBuilder options)
    {
        options.UseNpgsql("Host=localhost;Port=5432;Database=linq_practice;Username=postgres;Password=postgres");

        if (_logSql)
        {
            options.LogTo(Console.WriteLine,
                new[] { DbLoggerCategory.Database.Command.Name },
                LogLevel.Information);
        }
    }

    protected override void ConfigureConventions(ModelConfigurationBuilder builder)
        => builder.Properties<decimal>().HavePrecision(18, 2);
}
```

### Program.cs (заготовка)

```csharp
using Microsoft.EntityFrameworkCore;

// Данные для блока 1 (в памяти)
var (customers, products, orders) = SeedData.Build();

// Заполнение БД для блока 2 (выполняется при каждом запуске)
await using (var seedDb = new ShopContext())
{
    await seedDb.Database.EnsureDeletedAsync();
    await seedDb.Database.EnsureCreatedAsync();
    seedDb.Customers.AddRange(customers);
    seedDb.Products.AddRange(products);
    await seedDb.SaveChangesAsync();
}

// ===== Блок 1: задачи 1–4 пишем здесь, на коллекциях customers / products / orders =====

// ===== Блок 2: задачи 5–8 пишем здесь =====
await using var db = new ShopContext(logSql: true);
```

---

## 1. Разминка (устно, без кода)

1. Чем `IEnumerable<T>` отличается от `IQueryable<T>`?
2. Когда реально выполняется запрос: в момент написания `Where` или позже?
3. Чем `First` отличается от `Single` и `FirstOrDefault`?

---

## 2. Шпаргалка по теории

- **Отложенное выполнение.** Запрос строится, но не исполняется до `foreach`, `ToList()`, `Count()`, `First()` и т. п.
- **Операторы:**
  - фильтрация: `Where`;
  - проекция: `Select`, `SelectMany`;
  - сортировка: `OrderBy`, `ThenBy`;
  - агрегаты: `Count`, `Sum`, `Average`, `Max`;
  - группировка: `GroupBy`;
  - соединения: `Join`, `GroupJoin`;
  - проверки: `Any`, `All`;
  - выборка: `First`, `Single`, `Take`, `Skip`.
- **`IQueryable` и EF Core.** Выражение превращается в SQL, поэтому внутри `Where` нельзя вызывать произвольные C#-методы.
- **Правила хорошего тона:**
  - `Any()` вместо `Count() > 0`;
  - проекция `Select` вместо загрузки всей сущности;
  - `AsNoTracking()` для запросов на чтение;
  - `ToList()` как можно позже, а не сразу.

**Вопрос для размышления.** Что не так в этой строке?

```csharp
var result = db.Orders.ToList().Where(o => o.Total > 1000);
```

---

## 3. Блок 1. LINQ to Objects

Работаем с `customers`, `products`, `orders` из `SeedData.Build()`. На каждую задачу 2–3 минуты.

### Задача 1. Совершеннолетние клиенты по алфавиту

**Условие.** Получить имена клиентов старше 18 лет, отсортированные по алфавиту.

**Подсказка.** Фильтр, сортировка, проекция. Порядок операторов важен.

**Проверьте себя.** `Борис, Вера, Дарья, Иван`.

**Задание на понимание.** Сохраните запрос в переменную, посчитайте `Count()`, затем добавьте в `customers` ещё одного взрослого клиента и посчитайте снова. Почему результат изменился? Как зафиксировать результат на момент вызова? (После эксперимента удалите добавленного клиента.)

---

### Задача 2. Самый дорогой товар в каждой категории

**Условие.** Для каждой категории найти самый дорогой товар. Вывести категорию, название и цену.

**Подсказка.** Группировка по категории, внутри группы поиск максимума. В .NET 6+ есть `MaxBy`.

**Проверьте себя.**

```
Ноутбуки: Ноутбук Pro, 120 000
Телефоны: Смартфон X, 70 000
Аксессуары: Наушники, 8 000
```

**Задание на понимание.** Решите ещё одним способом, без `MaxBy`. Какой вариант читается лучше? Какой делает лишнюю работу?

---

### Задача 3. Сумма заказов по клиентам

**Условие.** Посчитать общую сумму заказов и количество заказов по каждому клиенту. Отсортировать по убыванию суммы.

**Подсказка.** Группируйте заказы (`orders`) по клиенту.

**Проверьте себя.**

```
Борис: 158 000 (2 зак.)
Иван: 137 500 (2 зак.)
Вера: 131 500 (2 зак.)
Дарья: 43 000 (1 зак.)
Анна: 6 000 (1 зак.)
```

**Задание на понимание.** Егора в списке нет. Почему? Как получить всех клиентов, включая тех, у кого сумма заказов равна 0?

---

### Задача 4. Плоский список всех позиций

**Условие.** Получить единый плоский список всех позиций всех заказов: номер заказа, название товара, количество, сумма по позиции.

**Подсказка.** Нужен оператор, который «разворачивает» вложенные коллекции. Посмотрите перегрузку с `resultSelector`: она позволяет сохранить доступ к родительскому заказу.

**Проверьте себя.** 13 строк. Первые три:

```
#1 Ноутбук Pro x1 = 120 000
#1 Чехол x1 = 1 500
#2 Наушники x2 = 16 000
```

**Задание на понимание.** Чем `Select(o => o.Items)` отличается от `SelectMany(o => o.Items)`? Какой тип вернёт каждый?

---

## 4. Блок 2. EF Core и `IQueryable`

Данные уже лежат в PostgreSQL. Работаем с `db` (`new ShopContext(logSql: true)`), SQL печатается в консоль. **После каждой задачи смотрим на SQL.**

### Задача 5. Топ-5 клиентов с проекцией в DTO

**Условие.** Получить топ-5 клиентов по сумме заказов: имя, сумма, количество заказов. Не загружать целые сущности.

**Подсказка.** Проекция в `CustomerStatsDto` через `Select`. Агрегаты по вложенной коллекции (`c.Orders.Sum(...)`) EF Core переводит в подзапрос.

**Проверьте себя.**

```
Борис: 158 000 (2)
Иван: 137 500 (2)
Вера: 131 500 (2)
Дарья: 43 000 (1)
Анна: 6 000 (1)
```

**Задание на понимание.** Найдите в SQL `LIMIT 5`. Что изменилось бы, если сначала сделать `ToListAsync()`, а потом сортировать и брать топ?

---

### Задача 6. Постраничный вывод товаров

**Условие.** Вывести товары постранично: размер страницы 3, показать вторую страницу, порядок по возрастанию цены. Вывести также общее число страниц.

**Подсказка.** `Skip` и `Take` без явной сортировки дают недетерминированный результат.

**Проверьте себя.**

```
Страница 2 из 3
Смартфон Mini: 40 000
Смартфон X: 70 000
Ноутбук Air: 80 000
```

**Задание на понимание.** Что произойдёт, если у двух товаров одинаковая цена? Что нужно добавить в сортировку и зачем? Найдите в SQL `OFFSET` и `LIMIT`.

---

### Задача 7. Смотрим SQL: `Any` против `Count() > 0`

**Условие.** Проверить, есть ли заказы дороже 5000. Сделать это двумя способами и сравнить SQL.

**Подсказка.** Для обычного запроса SQL можно получить методом `ToQueryString()`, он ничего не выполняет. Для `AnyAsync` и `CountAsync` SQL виден в логе.

**Проверьте себя.** Оба способа дают `True`. В логе у `Any` будет `EXISTS`, у `Count` будет `count(*)`.

**Задание на понимание.** Почему `EXISTS` может быть быстрее `COUNT` на большой таблице?

---

### Задача 8. N+1: найти и исправить

**Условие.** Вывести для каждого заказа количество позиций. Сначала напишите «наивно»: загрузите заказы, а количество позиций каждого заказа запрашивайте отдельным запросом в цикле. Посчитайте запросы в логе. Затем исправьте двумя способами: проекцией и `Include`.

**Подсказка.** Вопрос к себе: сколько запросов должно остаться после исправления?

**Проверьте себя.**

```
Заказ 1: позиций 2
Заказ 2: позиций 1
Заказ 3: позиций 1
Заказ 4: позиций 2
Заказ 5: позиций 1
Заказ 6: позиций 2
Заказ 7: позиций 3
Заказ 8: позиций 1
```

**Задание на понимание.** Сколько запросов получилось в наивном варианте и сколько после исправления? Когда лучше проекция, а когда `Include`?

---

## 5. Блок 3. Поиск ошибок

Найдите в коде проблемы (их минимум четыре) и перепишите его так, чтобы он работал эффективно.

```csharp
var orders = db.Orders.ToList();
var big = orders.Where(o => o.Total > 1000);
foreach (var o in big)
    Console.WriteLine(o.Customer.Name);

if (db.Orders.Count(o => o.Total > 5000) > 0)
    Console.WriteLine("Есть крупные заказы");
```

**Вопросы-ориентиры:**

- Где данные загружаются в память раньше, чем нужно?
- Где фильтрация происходит не в базе?
- Что будет с `o.Customer`: он вообще загружен?
- Нужен ли здесь `Count`?
- Что можно добавить для запроса, который только читает данные?

**Проверка.** После исправления в логе должно остаться два небольших запроса.

---

## 6. Итоги

Назовите три главные вещи, которые вы запомнили сегодня.

---

## 7. Домашнее задание

Взять модель из своего проекта и написать 5 запросов:

| № | Запрос | Что показать |
|---|--------|--------------|
| 1 | Фильтр + сортировка | SQL с `WHERE` и `ORDER BY` |
| 2 | Группировка с агрегатом | SQL с `GROUP BY` |
| 3 | `Join` или навигация между двумя сущностями | один запрос, а не N+1 |
| 4 | Пагинация | `OFFSET`/`LIMIT` и сортировка с тай-брейкером |
| 5 | Проекция в DTO | в SQL только нужные колонки |

Для каждого запроса приложить сгенерированный SQL и одну фразу о том, что в нём можно было бы сделать неэффективно.

**Самопроверка перед сдачей.**

- [ ] В запросах на чтение есть `AsNoTracking()` или проекция.
- [ ] Нет `ToList()` перед `Where`/`OrderBy`/`Take`.
- [ ] Нет обращений к навигациям в цикле без `Include` или проекции.
- [ ] Пагинация с детерминированной сортировкой.
- [ ] Для проверок существования используется `Any()`.

---

## Если останется время

- **Left join.** Выведите всех клиентов и количество их заказов, включая клиентов без заказов. Попробуйте через `GroupJoin` и через навигацию `c.Orders`.
- **`AsEnumerable()`.** Что делает этот вызов с цепочкой запроса? Почему важно, сколько данных прошло через `Where` до него?
