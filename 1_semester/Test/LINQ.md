# Контрольная работа по LINQ:

## Общие условия

- Модель данных и данные берутся из заготовки. В `Program.cs` задана культура `CultureInfo.InvariantCulture`.
- Каждая задача оформляется в **отдельной функции** с заданной сигнатурой. Функция **возвращает** `IEnumerable<КлассРезультата>` и ничего не печатает.
- Класс результата содержит заданные поля, в нём **необходимо переопределить `ToString()`** по шаблону.
- Пишется одна универсальная функция `static void Print<T>(string title, IEnumerable<T> items)`, которая использует только `ToString()`.
- **Задача 1** решается в синтаксисе методов, **Задача 2** в синтаксисе запросов (`from ... select`) с обязательными `let` и `select new КлассРезультата { ... }`.
- Формат `F0` означает вывод без дробной части, `F2` означает два знака после точки.

---
## Вариант 7

**Задача 1 (синтаксис методов).** Сгруппировать клиентов по городу. Оставить города, где есть хотя бы один совершеннолетний клиент (возраст не менее 18). Для каждого города вывести название и список имён всех его клиентов через запятую (имена по алфавиту, использовать `string.Join`). Города отсортировать по названию.

- Функция: `static IEnumerable<CityRoster> GetCityRoster(List<Customer> customers)`
- Класс `CityRoster`: `City` (string), `Names` (string)
- `ToString()`: `$"{City}: {Names}"`

**Задача 2 (синтаксис запросов).** Для каждого заказа найти имя клиента (через `join`). Вычислить через `let` позиции заказа из категории «Аксессуары», затем (вторым `let`) сумму по этим позициям. Оставить заказы, где сумма по аксессуарам не менее 5 000. Отсортировать по этой сумме по убыванию.

- Функция: `static IEnumerable<AccessoryOrder> GetAccessoryOrders(List<Order> orders, List<Customer> customers)`
- Класс `AccessoryOrder`: `OrderId` (int), `Customer` (string), `AccessoriesSum` (decimal)
- `ToString()`: `$"Заказ {OrderId}, {Customer}: аксессуаров на {AccessoriesSum:F0}"`
---


## Вариант 9

**Задача 1 (синтаксис методов).** Сгруппировать заказы по имени клиента. Оставить клиентов, у которых больше одного заказа. Для каждого найти дату первого и последнего заказа и число дней между ними. Отсортировать по дате первого заказа по возрастанию.

- Функция: `static IEnumerable<RepeatCustomer> GetRepeatCustomers(List<Order> orders)`
- Класс `RepeatCustomer`: `Customer` (string), `OrdersCount` (int), `FirstOrder` (DateTime), `LastOrder` (DateTime), `DaysBetween` (int)
- `ToString()`: `$"{Customer}: заказов {OrdersCount}, с {FirstOrder:dd.MM.yyyy} по {LastOrder:dd.MM.yyyy} ({DaysBetween} дн.)"`

**Задача 2 (синтаксис запросов).** Для товаров дороже 5 000 вычислить через `let` цену со скидкой 15% (цена × `0.85m`) и (вторым `let`) размер скидки в рублях. Отсортировать по размеру скидки по убыванию.

- Функция: `static IEnumerable<DiscountInfo> GetDiscountedProducts(List<Product> products)`
- Класс `DiscountInfo`: `Product` (string), `Category` (string), `Discounted` (decimal), `Discount` (decimal)
- `ToString()`: `$"{Product} ({Category}): со скидкой {Discounted:F0}, скидка {Discount:F0}"`

---


```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Linq;

// ============================================================================
//  КОНТРОЛЬНАЯ РАБОТА ПО LINQ
//  Проект: консольное приложение .NET 8 или новее (dotnet new console).
//  Все модели и тестовые данные уже в этом файле. Менять их нельзя.
// ============================================================================

// Единые настройки форматирования, чтобы вывод не зависел от региона (не менять)
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

// Данные для задач (не менять)
var (customers, products, orders) = SeedData.Build();

// ----------------------------------------------------------------------------
//  1. ВЫЗОВЫ ЗАДАЧ: пишите здесь, например:
//     Print("Задача 1", GetXxx(products));
//     Print("Задача 2", GetYyy(customers));
// ----------------------------------------------------------------------------



// ----------------------------------------------------------------------------
//  2. ФУНКЦИИ ЗАДАЧ И ФУНКЦИЯ Print: пишите здесь как static-функции,
//     ниже вызовов и выше строки "МОДЕЛЬ ДАННЫХ".
// ----------------------------------------------------------------------------




// ============================================================================
//  МОДЕЛЬ ДАННЫХ (не менять)
// ============================================================================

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

// ============================================================================
//  ТЕСТОВЫЕ ДАННЫЕ (не менять)
//
//  Клиенты:  Иван 25 Москва | Анна 17 Казань | Борис 34 Москва |
//            Дарья 19 Новосибирск | Егор 16 Казань (заказов нет) | Вера 42 Москва
//  Товары:   Ноутбук Pro 120000, Ноутбук Air 80000 (Ноутбуки);
//            Смартфон X 70000, Смартфон Mini 40000 (Телефоны);
//            Наушники 8000, Зарядка 2000, Чехол 1500 (Аксессуары)
//  Заказы:   8 штук, 10.01.2026 .. 01.05.2026, у каждого от 1 до 3 позиций
// ============================================================================

public static class SeedData
{
    public static (List<Customer> Customers, List<Product> Products, List<Order> Orders) Build()
    {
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

// ============================================================================
//  3. КЛАССЫ РЕЗУЛЬТАТОВ: пишите здесь, ниже этой строки
// ============================================================================

```
