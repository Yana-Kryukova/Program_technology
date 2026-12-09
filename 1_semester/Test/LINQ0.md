Контрольная работа по LINQ (пример)
---
Время выполнения: 20 минут

Вариант: 0
Условия выполнения
Проект-заготовка содержит файлы `Models.cs` и `SeedData.cs`. 

Каждая задача оформляется в отдельной функции с заданным именем и сигнатурой. Функция возвращает результат и ничего не печатает.

Результат функции это коллекция объектов собственного класса (не анонимного типа). 

В каждом классе результата нужно переопределить `ToString()` в заданном формате.

Нужно написать универсальную функцию вывода `Print<T>`, которая печатает заголовок и элементы коллекции. 

Форматировать элементы внутри `Print` нельзя: она должна опираться на `ToString()`.

В задаче 1 обязателен синтаксис методов (extension methods). В задачe 2 обязателен синтаксис запросов (`from ... select`) с вспомогательными переменными `let` и возвратом нового объекта через `select new КлассРезультата { ... }`.

Пользоваться ничем нельзя.

Заготовка `Program.cs`
Эти строки уже есть в проекте. Всё остальное (функции задач, функция `Print`, классы результатов) нужно написать самостоятельно.
```csharp
var (customers, products, orders) = SeedData.Build();

Print("Задача 1", GetCityStats(customers));
Print("Задача 2", GetTopProducts(orders));
Print("Задача 3", GetBigCustomers(customers));
Print("Задача 4", GetOrderReport(orders, customers));

// ===== сюда: функции GetCityStats, GetTopProducts, GetBigCustomers, GetOrderReport, Print =====
// ===== классы результатов можно разместить после всех операторов верхнего уровня или в отдельном файле =====
```
Модель данных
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

```
Исходные данные (для справки)

Клиенты
```
Id	Имя	Возраст	Город
1	Иван	25	Москва
2	Анна	17	Казань
3	Борис	34	Москва
4	Дарья	19	Новосибирск
5	Егор	16	Казань
6	Вера	42	Москва
```
Товары
```
Id	Название	Цена	Категория
1	Ноутбук Pro	120 000	Ноутбуки
2	Ноутбук Air	80 000	Ноутбуки
3	Смартфон X	70 000	Телефоны
4	Смартфон Mini	40 000	Телефоны
5	Наушники	8 000	Аксессуары
6	Зарядка	2 000	Аксессуары
7	Чехол	1 500	Аксессуары
```
Заказы
```
Id	Клиент	Дата	Позиции (товар × количество)	Сумма
1	Иван	10.01.2026	Ноутбук Pro × 1, Чехол × 1	121 500
2	Иван	05.02.2026	Наушники × 2	16 000
3	Анна	14.02.2026	Зарядка × 3	6 000
4	Борис	01.03.2026	Смартфон X × 1, Наушники × 1	78 000
5	Борис	20.03.2026	Ноутбук Air × 1	80 000
6	Дарья	02.04.2026	Смартфон Mini × 1, Чехол × 2	43 000
7	Вера	15.04.2026	Ноутбук Pro × 1, Наушники × 1, Зарядка × 1	130 000
8	Вера	01.05.2026	Чехол × 1	1 500
```

Требования к функции вывода

```csharp
static void Print<T>(string title, IEnumerable<T> items)
```

Функция печатает строку `=== {title} ===`, затем каждый элемент коллекции в отдельной строке и в конце пустую строку.

Задания

Задача 1. Синтаксис методов
Для каждого города вывести город, количество клиентов и средний возраст клиентов. Оставить только города, в которых больше одного клиента. Отсортировать по количеству клиентов по убыванию.

Функция: `static IEnumerable<CityStat> GetCityStats(List<Customer> customers)`

Класс результата `CityStat`:

Поле	Тип
`City`	`string`
`CustomersCount`	`int`
`AverageAge`	`double`
Формат `ToString()`: `Москва: клиентов 3, средний возраст 33.67` (возраст с двумя знаками после точки, формат `F2`).

Задача 2. Синтаксис запросов, `join`, `let`, `select new`
Для заказов, созданных с 1 марта 2026 года, вывести номер заказа, имя клиента (получить через `join`), общее количество единиц товара в заказе и признак крупного заказа (сумма больше 50 000). Количество единиц и признак вычислить через `let`. Отсортировать по номеру заказа.

Функция: `static IEnumerable<OrderReport> GetOrderReport(List<Order> orders, List<Customer> customers)`

Класс результата `OrderReport`:

Поле	Тип
`OrderId`	`int`
`Customer`	`string`
`ItemsCount`	`int`
`IsBig`	`bool`

Формат `ToString()`: `Заказ 4, Борис: единиц 2, крупный: да` (для `false` выводится `нет`).

Бонус (+3 балла, не входит в основные 20)
Напишите функцию `GetBigCustomersByMethods` с той же сигнатурой, что у `GetBigCustomers`, но в синтаксисе методов. Кратко (1–2 предложения, в комментарии над функцией) объясните, во что компилятор превращает `let`.
