# Практика по LINQ: задачи и решения

Практическая часть занятия на 40 минут (см. `linq-lesson-plan.md`). Все задачи работают на одной модели: клиенты, заказы, позиции заказов, товары, категории.

Структура документа:

- **Подготовка** (сделать до занятия): проект, модели, тестовые данные, контекст БД.
- **Разминка**: вопросы и ключ.
- **Блок 1**: LINQ to Objects, задачи 1–4.
- **Блок 2**: EF Core и `IQueryable`, задачи 5–8.
- **Блок 3**: поиск ошибок.
- **Домашнее задание**.

К каждой задаче даны: условие, подсказка, решение, ожидаемый результат и вопрос для обсуждения. Для студента решения стоит скрыть и показывать после попытки.

---

## 0. Подготовка (до занятия)

Нужен .NET 8 или новее и Docker (для PostgreSQL в блоке 2).

```bash
dotnet new console -n LinqPractice
cd LinqPractice
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL

docker run --name linq-pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16
```

Почему PostgreSQL, а не SQLite: провайдер SQLite не умеет сортировать и агрегировать `decimal` на стороне БД, и задача 5 упадёт с `NotSupportedException`. Это отдельная тема, на занятии она только отвлечёт.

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

Данные небольшие, чтобы результат каждой задачи можно было проверить глазами. В них заложены «ловушки»: клиент без заказов, несовершеннолетние клиенты, товары из одной категории с разной ценой.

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
        var egor  = C(5, "Егор",  16, "Казань");   // заказов нет
        var vera  = C(6, "Вера",  42, "Москва");

        var orders = new List<Order>
        {
            O(1, ivan,  D(2026, 1, 10), (notebookPro, 1), (cover, 1)),                    // 121 500
            O(2, ivan,  D(2026, 2,  5), (headphones, 2)),                                 //  16 000
            O(3, anna,  D(2026, 2, 14), (charger, 3)),                                    //   6 000
            O(4, boris, D(2026, 3,  1), (phoneX, 1), (headphones, 1)),                    //  78 000
            O(5, boris, D(2026, 3, 20), (notebookAir, 1)),                                //  80 000
            O(6, darya, D(2026, 4,  2), (phoneMini, 1), (cover, 2)),                      //  43 000
            O(7, vera,  D(2026, 4, 15), (notebookPro, 1), (headphones, 1), (charger, 1)), // 130 000
            O(8, vera,  D(2026, 5,  1), (cover, 1)),                                      //   1 500
        };

        var customers = new List<Customer> { ivan, anna, boris, darya, egor, vera };
        var products  = new List<Product> { notebookPro, notebookAir, phoneX, phoneMini, headphones, charger, cover };

        return (customers, products, orders);
    }
}
```

### ShopContext.cs

Флаг `logSql` включает вывод SQL в консоль. Для блока 2 это главный инструмент: студент должен видеть, что именно уходит в базу.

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

// Заполнение БД для блока 2 (выполняется один раз при каждом запуске)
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

> Совет: в блоке 2 удобно временно отключить вывод SQL (`logSql: false`) для задач, где SQL смотреть не нужно, иначе консоль зарастает.

---

## 1. Разминка (0–5 мин)

Вопросы задаются устно, без кода. Ключ для ментора:

1. **`IEnumerable<T>` и `IQueryable<T>`.** `IEnumerable<T>` работает в памяти процесса, операторы принимают делегаты (`Func<T, bool>`). `IQueryable<T>` хранит дерево выражений (`Expression<Func<T, bool>>`), которое провайдер (например, EF Core) переводит в SQL и выполняет на стороне БД.
2. **Когда выполняется запрос.** Не при вызове `Where`, а при материализации: `foreach`, `ToList()`, `ToArray()`, `Count()`, `First()`, `Sum()` и т. п. Это отложенное выполнение.
3. **`First`, `FirstOrDefault`, `Single`.**
   - `First`: первый элемент, исключение, если последовательность пуста.
   - `FirstOrDefault`: первый элемент или `default` (для ссылочных типов `null`).
   - `Single`: ровно один элемент, исключение и при нуле, и при двух и более. `SingleOrDefault`: ноль или один, при двух и более исключение.

---

## 2. Блок 1. LINQ to Objects (12–22 мин)

Работаем с `customers`, `products`, `orders` из `SeedData.Build()`. На каждую задачу 2–3 минуты.

### Задача 1. Совершеннолетние клиенты по алфавиту

**Условие.** Получить имена клиентов старше 18 лет, отсортированные по алфавиту.

**Подсказка.** Три оператора: фильтр, сортировка, проекция. Порядок важен: сортируем до проекции в строки.

**Решение.**

```csharp
var names = customers
    .Where(c => c.Age > 18)
    .OrderBy(c => c.Name)
    .Select(c => c.Name);

Console.WriteLine(string.Join(", ", names));
```

**Ожидаемый результат.** `Борис, Вера, Дарья, Иван` (Анна и Егор младше 18, поэтому отсеяны).

**Обсудить: отложенное выполнение.** Покажите на живом примере:

```csharp
var adults = customers.Where(c => c.Age > 18);
Console.WriteLine(adults.Count());          // 4

customers.Add(new Customer { Id = 7, Name = "Глеб", Age = 30, City = "Москва" });
Console.WriteLine(adults.Count());          // 5: запрос выполнился заново
```

Вопрос студенту: почему результат изменился, хотя `adults` мы не трогали? Что нужно сделать, чтобы зафиксировать результат на момент вызова? (`ToList()`.)

> После демонстрации удалите добавленного клиента или перезапустите программу, чтобы он не мешал следующим задачам.

---

### Задача 2. Самый дорогой товар в каждой категории

**Условие.** Для каждой категории найти самый дорогой товар. Вывести категорию, название и цену.

**Подсказка.** Сгруппируйте по категории, внутри группы найдите максимум по цене. В .NET 6+ есть `MaxBy`.

**Решение.**

```csharp
var priciest = products
    .GroupBy(p => p.Category.Name)
    .Select(g => g.MaxBy(p => p.Price)!)
    .Select(p => new { Category = p.Category.Name, p.Name, p.Price });

foreach (var x in priciest)
    Console.WriteLine($"{x.Category}: {x.Name}, {x.Price:N0}");
```

**Ожидаемый результат.**

```
Ноутбуки: Ноутбук Pro, 120 000
Телефоны: Смартфон X, 70 000
Аксессуары: Наушники, 8 000
```

**Обсудить.** Альтернатива без `MaxBy`: `g.OrderByDescending(p => p.Price).First()`. Какой вариант читается лучше и какой делает лишнюю работу (полная сортировка ради одного элемента)?

---

### Задача 3. Сумма заказов по клиентам

**Условие.** Посчитать общую сумму заказов и количество заказов по каждому клиенту. Отсортировать по убыванию суммы.

**Подсказка.** Группировать удобно по заказам (`orders`), ключ группы это имя клиента.

**Решение.**

```csharp
var totals = orders
    .GroupBy(o => o.Customer.Name)
    .Select(g => new
    {
        Customer = g.Key,
        Total = g.Sum(o => o.Total),
        OrdersCount = g.Count()
    })
    .OrderByDescending(x => x.Total);

foreach (var x in totals)
    Console.WriteLine($"{x.Customer}: {x.Total:N0} ({x.OrdersCount} зак.)");
```

**Ожидаемый результат.**

```
Борис: 158 000 (2 зак.)
Иван: 137 500 (2 зак.)
Вера: 131 500 (2 зак.)
Дарья: 43 000 (1 зак.)
Анна: 6 000 (1 зак.)
```

**Обсудить.** Егора в списке нет, потому что у него нет заказов, а группировка идёт по заказам. Как получить всех клиентов, включая тех, у кого сумма 0? Ответ:

```csharp
var withZero = customers.Select(c => new { c.Name, Total = c.Orders.Sum(o => o.Total) });
```

Это естественная точка входа в тему `GroupJoin` и left join.

---

### Задача 4. Плоский список всех позиций

**Условие.** Получить единый плоский список всех позиций всех заказов: номер заказа, название товара, количество, сумма по позиции.

**Подсказка.** Нужен оператор, который «разворачивает» вложенные коллекции в одну. Перегрузка с `resultSelector` позволяет сохранить доступ к родительскому заказу.

**Решение.**

```csharp
var allItems = orders.SelectMany(
    o => o.Items,
    (o, i) => new
    {
        OrderId = o.Id,
        Product = i.Product.Name,
        i.Quantity,
        Sum = i.Quantity * i.UnitPrice
    });

foreach (var x in allItems)
    Console.WriteLine($"#{x.OrderId} {x.Product} x{x.Quantity} = {x.Sum:N0}");
```

**Ожидаемый результат.** 13 строк. Первые три:

```
#1 Ноутбук Pro x1 = 120 000
#1 Чехол x1 = 1 500
#2 Наушники x2 = 16 000
```

**Обсудить.** Чем `Select(o => o.Items)` отличается от `SelectMany(o => o.Items)`? Первый вернёт `IEnumerable<List<OrderItem>>` (8 вложенных списков), второй `IEnumerable<OrderItem>` (13 элементов).

---

## 3. Блок 2. EF Core и `IQueryable` (22–32 мин)

Теперь те же данные лежат в PostgreSQL. Работаем с `db` (`new ShopContext(logSql: true)`), SQL печатается в консоль. Главное правило блока: после каждой задачи смотрим на SQL.

### Задача 5. Топ-5 клиентов с проекцией в DTO

**Условие.** Получить топ-5 клиентов по сумме заказов: имя, сумма, количество заказов. Не загружать целые сущности.

**Подсказка.** Проекцию в `CustomerStatsDto` делаем через `Select`. Агрегаты по вложенной коллекции (`c.Orders.Sum(...)`) EF Core переведёт в подзапрос.

**Решение.**

```csharp
var top = await db.Customers
    .AsNoTracking()
    .Select(c => new CustomerStatsDto
    {
        Name = c.Name,
        TotalSpent = c.Orders.Sum(o => o.Total),
        OrdersCount = c.Orders.Count
    })
    .OrderByDescending(x => x.TotalSpent)
    .Take(5)
    .ToListAsync();

foreach (var x in top)
    Console.WriteLine($"{x.Name}: {x.TotalSpent:N0} ({x.OrdersCount})");
```

**Ожидаемый результат.**

```
Борис: 158 000 (2)
Иван: 137 500 (2)
Вера: 131 500 (2)
Дарья: 43 000 (1)
Анна: 6 000 (1)
```

Егор с суммой 0 шестой и в топ-5 не попал.

**Обсудить.** В SQL должно быть `LIMIT 5` и подзапросы с `SUM`/`COUNT`; в запросе нет `SELECT *` по таблицам. Спросите студента, что изменилось бы, если бы мы сначала сделали `ToListAsync()`, а потом `OrderByDescending`/`Take` (все клиенты и все их заказы в память, сортировка на клиенте).

---

### Задача 6. Постраничный вывод товаров

**Условие.** Реализовать вывод товаров постранично: размер страницы 3, показать вторую страницу, товары по возрастанию цены.

**Подсказка.** `Skip` и `Take` без явной сортировки дают недетерминированный результат: БД не гарантирует порядок строк.

**Решение.**

```csharp
const int pageSize = 3;
const int page = 2;

var pageItems = await db.Products
    .AsNoTracking()
    .OrderBy(p => p.Price)
    .ThenBy(p => p.Id)                       // тай-брейкер: при равных ценах порядок не «плавает»
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .Select(p => new { p.Id, p.Name, p.Price })
    .ToListAsync();

var totalCount = await db.Products.CountAsync();
var totalPages = (int)Math.Ceiling(totalCount / (double)pageSize);

Console.WriteLine($"Страница {page} из {totalPages}");
foreach (var p in pageItems)
    Console.WriteLine($"{p.Name}: {p.Price:N0}");
```

**Ожидаемый результат.**

```
Страница 2 из 3
Смартфон Mini: 40 000
Смартфон X: 70 000
Ноутбук Air: 80 000
```

**Обсудить.**

- Почему без `OrderBy` пагинация ломается (страницы могут пересекаться или терять строки).
- Зачем `ThenBy(p => p.Id)`: если у двух товаров одинаковая цена, порядок между ними без тай-брейкера не определён.
- В SQL ищем `OFFSET 3 LIMIT 3`. Для больших таблиц `OFFSET` деградирует, есть keyset-пагинация (на занятии просто упомянуть).

---

### Задача 7. Смотрим SQL: `Any` против `Count() > 0`

**Условие.** Проверить, есть ли заказы дороже 5000. Сделать это двумя способами и сравнить SQL.

**Подсказка.** Для обычного запроса SQL можно получить через `ToQueryString()`. Для запросов-«скаляров» (`Any`, `Count`) его покажет лог.

**Решение.**

```csharp
// 1. SQL обычного запроса без выполнения
var query = db.Orders.Where(o => o.Total > 5000);
Console.WriteLine(query.ToQueryString());

// 2. Два способа ответить на вопрос «есть ли такие заказы»
bool viaAny   = await db.Orders.AnyAsync(o => o.Total > 5000);
bool viaCount = await db.Orders.CountAsync(o => o.Total > 5000) > 0;

Console.WriteLine($"Any: {viaAny}, Count: {viaCount}");
```

**Ожидаемый результат.** Оба варианта дают `True`. В логе (вид приблизительный, зависит от версии провайдера):

```sql
-- Any
SELECT EXISTS (
    SELECT 1 FROM "Orders" AS o WHERE o."Total" > 5000.0)

-- Count
SELECT count(*)::int FROM "Orders" AS o WHERE o."Total" > 5000.0
```

**Обсудить.** `EXISTS` останавливается на первой найденной строке, `COUNT` обязан пройти по всем подходящим. На 8 строках разницы нет, на миллионе есть. Заодно закрепляем: `ToQueryString()` ничего не выполняет, а `AnyAsync` и `CountAsync` выполняют сразу.

---

### Задача 8. N+1: найти и исправить

**Условие.** Вывести для каждого заказа количество позиций. Сначала написать «наивно», посчитать количество SQL-запросов в логе, затем исправить.

**Плохой вариант.**

```csharp
var orders8 = await db.Orders.ToListAsync();                    // 1 запрос
foreach (var o in orders8)
{
    var count = await db.OrderItems.CountAsync(i => i.OrderId == o.Id);   // +1 запрос на каждый заказ
    Console.WriteLine($"Заказ {o.Id}: позиций {count}");
}
```

В логе будет **9 запросов** (1 + 8 заказов). Это и есть N+1: один запрос за списком и N запросов за связанными данными.

> Тот же эффект возникает незаметно при включённом lazy loading (`UseLazyLoadingProxies`), когда `order.Items` внутри цикла сам ходит в БД. В нашем проекте прокси выключены, поэтому проблему мы воспроизвели явным запросом.

**Исправление 1. Проекция** (лучший вариант, когда нужны только числа).

```csharp
var counts = await db.Orders
    .AsNoTracking()
    .Select(o => new { o.Id, ItemsCount = o.Items.Count })
    .ToListAsync();

foreach (var x in counts)
    Console.WriteLine($"Заказ {x.Id}: позиций {x.ItemsCount}");
```

**Исправление 2. `Include`** (когда нужны сами сущности позиций).

```csharp
var withItems = await db.Orders
    .AsNoTracking()
    .Include(o => o.Items)
    .ToListAsync();

foreach (var o in withItems)
    Console.WriteLine($"Заказ {o.Id}: позиций {o.Items.Count}");
```

**Ожидаемый результат** (одинаковый во всех вариантах).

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

**Обсудить.** После исправления в логе ровно **1 запрос**. Когда проекция, когда `Include`: если нужны только данные для показа, берём проекцию (меньше трафика, нет трекинга); если нужны сущности целиком для изменения, берём `Include`. Для очень «широких» графов упомянуть `AsSplitQuery()`.

---

## 4. Блок 3. Поиск ошибок (32–38 мин)

Студенту выдаётся код ниже. Задача: найти проблемы (их 4 основных + 2 бонусных) и переписать. Решение скрыть.

**Код с проблемами.**

```csharp
var orders = db.Orders.ToList();
var big = orders.Where(o => o.Total > 1000);
foreach (var o in big)
    Console.WriteLine(o.Customer.Name);

if (db.Orders.Count(o => o.Total > 5000) > 0)
    Console.WriteLine("Есть крупные заказы");
```

**Что не так.**

1. `ToList()` в самом начале: все заказы загружаются в память.
2. `Where` после `ToList()` работает над `IEnumerable`, то есть фильтрация идёт на клиенте, а не в SQL.
3. `o.Customer` не загружен. Если включён lazy loading, получим N+1 (запрос на клиента в каждой итерации). Если нет, получим `NullReferenceException`, потому что навигация осталась `null`.
4. `Count() > 0` вместо `Any()`: БД считает все подходящие строки ради ответа «да/нет».
5. *(бонус)* Нет `AsNoTracking()` для запроса только на чтение.
6. *(бонус)* Синхронные вызовы к БД в коде, который в реальном приложении должен быть асинхронным.

**Исправленный вариант.**

```csharp
var bigOrders = await db.Orders
    .AsNoTracking()
    .Where(o => o.Total > 1000)
    .Select(o => new { o.Id, CustomerName = o.Customer.Name })
    .ToListAsync();

foreach (var o in bigOrders)
    Console.WriteLine(o.CustomerName);

if (await db.Orders.AnyAsync(o => o.Total > 5000))
    Console.WriteLine("Есть крупные заказы");
```

Фильтрация, джойн с клиентом и выбор нужных колонок происходят в одном SQL-запросе. Проверка по логу: всего 2 запроса.

---

## 5. Итоги и домашнее задание (38–40 мин)

**Итоги.** Студент называет три главные вещи, которые запомнил. Ориентир для ментора, что должно прозвучать:

- запрос выполняется при материализации, а не при написании;
- в EF Core фильтры, сортировки и проекции должны остаться в `IQueryable`, `ToList()` как можно позже;
- SQL нужно смотреть (`ToQueryString()`, лог), а не верить на слово.

**Домашнее задание.** Взять модель из своего проекта и написать 5 запросов:

| № | Запрос | Что показать |
|---|--------|--------------|
| 1 | Фильтр + сортировка | SQL с `WHERE` и `ORDER BY` |
| 2 | Группировка с агрегатом | SQL с `GROUP BY` |
| 3 | `Join` или навигация между двумя сущностями | один запрос, а не N+1 |
| 4 | Пагинация | `OFFSET`/`LIMIT` и сортировка с тай-брейкером |
| 5 | Проекция в DTO | в SQL только нужные колонки |

Для каждого запроса приложить сгенерированный SQL и одну фразу о том, что в нём можно было бы сделать неэффективно.

**Чек-лист для проверки домашки.**

- [ ] В запросах на чтение есть `AsNoTracking()` или проекция.
- [ ] Нет `ToList()` перед `Where`/`OrderBy`/`Take`.
- [ ] Нет обращений к навигациям в цикле без `Include` или проекции.
- [ ] Пагинация с детерминированной сортировкой.
- [ ] Для проверок существования используется `Any()`.

---

## Запасные задачи (если останется время)

**A. Left join через `GroupJoin`.** Вывести всех клиентов и количество их заказов, включая тех, у кого заказов нет.

```csharp
var leftJoin = customers
    .GroupJoin(orders, c => c.Id, o => o.CustomerId,
        (c, os) => new { c.Name, OrdersCount = os.Count() });
```

Для Егора получим 0. В EF Core то же самое пишется короче: `db.Customers.Select(c => new { c.Name, Count = c.Orders.Count })`.

**B. `AsEnumerable()` как граница.** Если часть условия нельзя перевести в SQL (например, вызов собственного C#-метода), всё, что можно, оставляем до `AsEnumerable()`, а остальное делаем после:

```csharp
var result = db.Orders
    .Where(o => o.Total > 1000)          // уходит в SQL
    .AsEnumerable()                       // дальше работаем в памяти
    .Where(o => MyCustomCheck(o));        // произвольный C#-код
```

Обсудить риск: чем больше данных прошло через первый `Where`, тем дороже второй.
