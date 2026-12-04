# Разбор контрольной по C#: делегаты, события, лямбды, generic

Здесь собрано, как выглядит хорошее решение каждого задания, какие ошибки встречались чаще всего и как правильно ответить на вопросы.

| Задание | Тема | Группа |
|---|---|---|
| 1 | Заказы | 210б |
| 3 | Склад | 210б |
| 5 | Логгер | 210а |
| 8 | Датчик | 210а |
| 6 | Калькулятор | 210 |
| 10 | Повтор операции | 210 |

Код в разборе подобран как ориентир, а не как единственно верный вариант. Главное, чтобы решение выполняло требования, компилировалось и объяснялось своими словами.

> Примечание: примеры рассчитаны на .NET 8 и новее (первичные конструкторы, `ThrowIfNull` и т. п.).

---

## Что объединяет хорошие решения

1. **Одна идея вместо копий.** Два метода, которые отличаются только условием или типом, превращаются в один метод с параметром: условие приходит как делегат, тип как generic.
2. **Класс не знает, кто его слушает.** Всё, что «узнаёт о событии», подписывается снаружи через `event`. Вывод в консоль, журнал и статистика не живут внутри бизнес-класса.
3. **Поведение приходит снаружи.** Что считать опасным, как уведомить, какую операцию выполнить: это параметр, а не `if` или `switch` внутри.
4. **Старый код удалён.** Рефакторинг закончен, когда прежние методы больше не нужны.
5. **`Main` доказывает, что работает.** Каждый пункт сценария выполнен и виден в выводе, а не остался комментарием.
6. **Комментарии отвечают на вопрос «что и зачем», а не «как».**
7. **Код запускали.** Чаще всего работа не получала балл из-за опечатки, недописанного метода или лишней скобки.

---

## Задание 1. Заказы (210б)

**Требовалось:** убрать дублирование фильтров, сделать способ уведомления параметром, дать статистике и аудиту узнавать об обработанном заказе, не зная друг о друге.

### Хорошее решение

```csharp
/// <summary>Данные события: какой заказ был обработан.</summary>
public class OrderEventArgs(Order order) : EventArgs
{
    public Order Order { get; } = order;
}

/// <summary>Отбирает элементы по условию и обрабатывает заказы, сообщая о результате подписчикам.</summary>
public class OrderService
{
    /// <summary>Возникает после обработки каждого заказа.</summary>
    public event EventHandler<OrderEventArgs>? OrderProcessed;

    /// <summary>Возвращает элементы, для которых условие истинно.</summary>
    public List<T> Filter<T>(IEnumerable<T> items, Func<T, bool> condition)
    {
        var result = new List<T>();
        foreach (var item in items)
            if (condition(item)) result.Add(item);
        return result;
    }

    /// <summary>Уведомляет по каждому ещё не обработанному заказу, ставит статус "Processed" и сообщает подписчикам.</summary>
    public void Process(List<Order> orders, Action<Order> notify)
    {
        foreach (var order in orders)
        {
            if (order.Status == "Processed") continue;   // повторно не обрабатываем
            notify?.Invoke(order);
            order.Status = "Processed";
            OrderProcessed?.Invoke(this, new OrderEventArgs(order));
        }
    }
}
```

`Main` (фрагмент):

```csharp
var service = new OrderService();
var ids = new List<int>();
int processed = 0;

service.OrderProcessed += (s, e) => processed++;          // модуль статистики
service.OrderProcessed += (s, e) => ids.Add(e.Order.Id);  // модуль аудита

var bigBerlin = service.Filter(orders, o => o.Price > 5000 && o.City == "Берлин");
var gmail = service.Filter(customers, c => c.Email.EndsWith("@gmail.com"));

service.Process(bigBerlin, o => Console.WriteLine($"Console: заказ {o.Id} обработан"));
service.Process(otherOrders, o => Console.WriteLine($"Telegram: заказ {o.Id} из {o.City}"));
```

### Что смотреть в коде

- Один `Filter<T>` работает и для заказов, и для клиентов.
- `Action<Order>` получает весь заказ, поэтому Telegram может использовать город и цену, а консоль только номер.
- Сервис не знает про статистику и аудит: они подписались снаружи.
- Повторный вызов `Process` не уведомляет по уже обработанным заказам.

### Типичные ошибки

- Остался `string mode` и добавили ещё один `else if`.
- `Filter` написали только для `List<Order>`.
- Старые `GetExpensive` и `GetAdults` не удалили.
- Событие объявили, но поднимали вручную публичным методом из `Main`.
- `Action<string>`: текст сообщения собирается внутри сервиса, и вызывающий код не может его изменить.
- `Contains("@gmail.com")` вместо `EndsWith`: подойдёт и `a@gmail.com.fake`.
- В `Main` обработали одни и те же заказы дважды, и вывод стал бессмысленным.

### Ответы на вопросы

1. **Чем `Func`, `Action` и `Predicate<T>` отличаются?** `Func<...>` возвращает значение, `Action<...>` ничего не возвращает (`void`), `Predicate<T>` принимает один аргумент и возвращает `bool`. По сигнатуре это то же, что `Func<T, bool>`, но другой тип: один в другой неявно не преобразуется.
2. **Чем `event` отличается от публичного поля-делегата?** Снаружи у `event` можно только подписаться и отписаться (`+=`, `-=`). Нельзя вызвать его и нельзя сбросить всех подписчиков присваиванием (`= null`). У публичного поля можно и то, и другое.
3. **Зачем `?.Invoke(...)`?** Пока никто не подписан, событие равно `null`, и прямой вызов даст `NullReferenceException`. Запись `?.Invoke(...)` просто ничего не делает, если подписчиков нет.

---

## Задание 3. Склад (210б)

**Требовалось:** поиск по любому признаку («первый» и «все»), тот же поиск для поставщиков и клиентов, порог «мало» задаётся снаружи, закупки и бухгалтерия узнают о нехватке через событие.

### Хорошее решение

```csharp
/// <summary>Универсальный список с поиском по любому условию.</summary>
public class Catalog<T> where T : class
{
    public List<T> Items { get; } = new();

    /// <summary>Первый подходящий элемент или null.</summary>
    public T? Find(Predicate<T> match)
    {
        foreach (var item in Items)
            if (match(item)) return item;
        return null;
    }

    /// <summary>Все подходящие элементы.</summary>
    public List<T> FindAll(Predicate<T> match)
    {
        var result = new List<T>();
        foreach (var item in Items)
            if (match(item)) result.Add(item);
        return result;
    }
}

public class LowStockEventArgs(Product product) : EventArgs
{
    public Product Product { get; } = product;
}

/// <summary>Склад товаров: списывает товар и сообщает, когда остаток ниже порога.</summary>
public class Warehouse
{
    private readonly Func<Product, int> _minStock;

    public Catalog<Product> Products { get; } = new();

    /// <summary>Возникает, когда после списания остаток ниже порога.</summary>
    public event EventHandler<LowStockEventArgs>? LowStock;

    /// <param name="minStock">Порог «мало товара» для конкретного товара (задаётся снаружи).</param>
    public Warehouse(Func<Product, int> minStock) => _minStock = minStock;

    public void Remove(Product p, int qty)
    {
        if (qty > p.Count) throw new ArgumentOutOfRangeException(nameof(qty));
        p.Count -= qty;
        if (p.Count < _minStock(p))
            LowStock?.Invoke(this, new LowStockEventArgs(p));
    }
}
```

`Main` (фрагмент):

```csharp
var thresholds = new Dictionary<string, int> { ["Молоко"] = 20, ["Мебель"] = 2 };
var warehouse = new Warehouse(p => thresholds[p.Category]);
warehouse.LowStock += (s, e) => Console.WriteLine($"Закупки: мало товара {e.Product.Name}");

var suppliers = new Catalog<Supplier>();     // тот же поиск для поставщиков
// ... наполнить warehouse.Products.Items и suppliers.Items

var milk = warehouse.Products.Find(p => p.Name == "Молоко 1л");

decimal limit = 500;
var cheap = warehouse.Products.FindAll(p => p.Price < limit);
limit = 50;                                   // лямбда видит новое значение:
var cheaper = warehouse.Products.FindAll(p => p.Price < limit);   // захвачена переменная, а не число
```

### Что смотреть в коде

- Универсальным сделан **поиск** (`Catalog<T>`), а не весь склад: `Remove` работает с `Product`, и у произвольного `T` нет поля `Count`.
- Порог приходит снаружи как делегат, а не зашит числом `5`.
- Склад ничего не пишет в консоль: о нехватке сообщает событие.
- В `Main` показано замыкание: изменили `limit`, и лямбда увидела новое значение.

### Типичные ошибки

- Сделали `Warehouse<T>`, но `Remove(Product …)` не использует `T`.
- Порог остался числом `5`.
- Оставили `Console.WriteLine` в `Remove` рядом с событием.
- `FindAll` с `return` внутри цикла (возвращает один элемент) или `null` вместо пустого списка.
- Не показали, как меняется поиск при смене переменной цены.

### Ответы на вопросы

1. **Чем `Predicate<T>` отличается от `Func<T, bool>`?** По смыслу ничем (принимает `T`, возвращает `bool`), но это два разных типа. `Func<T,bool>` нельзя неявно передать туда, где ждут `Predicate<T>`: либо передавать лямбду напрямую, либо создавать `new Predicate<T>(f)`.
2. **Что такое замыкание?** Лямбда «захватывает» переменную из внешней области видимости, а не её значение. Если переменная изменится после создания лямбды, при следующем вызове лямбда увидит **новое** значение.
3. **Зачем `where T : class` и что ещё бывает?** Ограничение разрешает только ссылочные типы: например, чтобы можно было вернуть `null`. Ещё бывают `struct` (значимые типы), `new()` (есть конструктор без параметров), имя базового класса или интерфейса.

---

## Задание 5. Логгер (210а)

**Требовалось:** получатели логов добавляются и убираются на лету, одно обращение обслуживает нескольких получателей, логируется объект любого типа, формат задаёт вызывающий код. В `Main`: показать, что будет, если первый получатель падает.

### Хорошее решение

```csharp
public class LogEventArgs(string message) : EventArgs
{
    public string Message { get; } = message;
}

/// <summary>Рассылает сообщения получателям; ошибка одного получателя не мешает остальным.</summary>
public class Logger
{
    /// <summary>Получатели логов (консоль, память, файл, сеть).</summary>
    public event EventHandler<LogEventArgs>? Logging;

    /// <summary>Возникает, если получатель выбросил исключение.</summary>
    public event Action<Delegate, Exception>? ReceiverFailed;

    /// <summary>Форматирует объект переданным способом и рассылает получателям.</summary>
    public void Log<T>(T item, Func<T, string> formatter)
    {
        ArgumentNullException.ThrowIfNull(formatter);
        OnLog(new LogEventArgs(formatter(item)));
    }

    protected virtual void OnLog(LogEventArgs e)
    {
        var handlers = Logging;
        if (handlers is null) return;

        foreach (EventHandler<LogEventArgs> handler in handlers.GetInvocationList())
        {
            try { handler(this, e); }
            catch (Exception ex) { ReceiverFailed?.Invoke(handler, ex); }
        }
    }
}
```

`Main` (фрагмент):

```csharp
var logger = new Logger();
var memory = new List<string>();

EventHandler<LogEventArgs> console = (s, e) => Console.WriteLine(e.Message);
EventHandler<LogEventArgs> toList = (s, e) => memory.Add(e.Message);

logger.Logging += console;
logger.Logging += toList;
logger.Log(order, o => $"Заказ {o.Id} на {o.Price}");    // придёт в оба получателя

logger.Logging -= console;                                // отписка по сохранённому обработчику
logger.Log(user, u => $"Пользователь {u.Name}");          // только в память, другой формат

// Сбой получателя
logger.Logging += (s, e) => throw new InvalidOperationException("Получатель недоступен");
logger.ReceiverFailed += (h, ex) => Console.WriteLine("Получатель упал: " + ex.Message);
logger.Log(order, o => $"Заказ {o.Id}");                 // остальные получатели всё равно получат сообщение
```

### Что смотреть в коде

- Нет `target` и цепочки `if/else`: получатели подписываются сами, класс `Logger` не меняется.
- `Log<T>` принимает форматтер, поэтому логировать можно что угодно.
- Для отписки обработчик сохранён в переменную: «такая же» лямбда, написанная заново, это другой объект и не отпишется.
- Рассылка идёт через `GetInvocationList()`, и каждый вызов обёрнут в `try/catch`.

### Типичные ошибки

- Оставили старые `Log(string, string)`, `LogOrder`, `LogUser` с проверкой `target`.
- Объявили событие, но не использовали.
- Не показали сбой получателя или написали `try/catch` только вокруг вызова `Log` в `Main` (цепочка уже прервана, остальные получатели ничего не получили).
- Вывод ошибки в консоль прямо из логгера (логгер не должен знать про консоль).
- В `catch` вывели только `ex.Message`: теряются тип исключения и стек.

### Ответы на вопросы

1. **Что такое multicast-делегат и в каком порядке вызываются подписчики?** Это делегат, хранящий список из нескольких методов. Вызываются по порядку подписки (`+=`).
2. **Если первый подписчик выбросит исключение, будет ли вызван второй?** Нет, цепочка прервётся, и исключение уйдёт вызывающему коду. Чтобы обойти, перебирают `GetInvocationList()` и оборачивают каждый вызов в `try/catch`.
3. **Чем `event Action<string>` лучше открытого поля?** Снаружи можно только подписаться и отписаться. Нельзя вызвать событие и нельзя затереть список подписчиков через `=`.

---

## Задание 8. Датчик (210а)

**Требовалось:** датчик не знает, кто его читает; один и тот же датчик для `double` и `int`; что считать опасным, решается снаружи; сообщать только о **изменившемся** значении.

### Хорошее решение

```csharp
public class ValueEventArgs<T>(T value) : EventArgs
{
    public T Value { get; } = value;
}

/// <summary>Датчик любого типа: сообщает об изменении показания и о том, что оно опасно.</summary>
public class Sensor<T>
{
    private readonly Func<T, bool> _isDangerous;
    private T? _last;
    private bool _hasValue;

    public event EventHandler<ValueEventArgs<T>>? ValueChanged;
    public event EventHandler<ValueEventArgs<T>>? DangerDetected;

    /// <param name="isDangerous">Что считать опасным (задаётся снаружи).</param>
    public Sensor(Func<T, bool> isDangerous)
        => _isDangerous = isDangerous ?? throw new ArgumentNullException(nameof(isDangerous));

    public void SetValue(T value)
    {
        if (_hasValue && EqualityComparer<T>.Default.Equals(_last, value)) return;

        _last = value;
        _hasValue = true;

        var args = new ValueEventArgs<T>(value);
        ValueChanged?.Invoke(this, args);
        if (_isDangerous(value)) DangerDetected?.Invoke(this, args);
    }
}
```

`Main` (фрагмент):

```csharp
var temperature = new Sensor<double>(t => t > 30);
var humidity    = new Sensor<int>(h => h > 80);
var journal = new List<string>();

temperature.SetValue(25);                                   // получателей нет, исключения нет

temperature.ValueChanged   += (s, e) => Console.WriteLine($"[Экран] {e.Value}");
temperature.DangerDetected += (s, e) => Console.WriteLine($"[Тревога] {e.Value}!");
temperature.SetValue(35);

temperature.ValueChanged += (s, e) => journal.Add($"Температура: {e.Value}");   // журнал подключили позже
temperature.SetValue(36);
temperature.SetValue(36);                                   // то же значение: уведомлений нет

humidity.ValueChanged += (s, e) => Console.WriteLine($"[Экран] влажность {e.Value}");
humidity.SetValue(85);
```

### Что смотреть в коде

- Один `Sensor<T>` для `int` и `double`.
- Условие опасности приходит как `Func<T,bool>`: у каждого датчика своё и не обязательно «больше порога».
- Датчик не содержит `Display` и `Alarm`: экран, тревога и журнал подписываются снаружи.
- Показания и тревога это **разные события**: журнал получает все значения, а не только опасные.
- Проверка «значение не изменилось» стоит в начале `SetValue`.

### Типичные ошибки

- Тревога срабатывала в обратную сторону (`CompareTo(...) < 0` при пороге «выше 30»).
- Датчик по-прежнему содержал поле `Display`, то есть знал своего читателя.
- Одно событие на всё: журнал видел только тревоги.
- Датчик влажности создан, но в `Main` не использован.
- Метод для `int` скопирован отдельно (`SetHumidity` рядом с `SetTemperature`).
- Условие «сообщать только при изменении» не реализовано.
- Классы `Display` и `Alarm` остались мёртвым кодом.

### Ответы на вопросы

1. **Что такое слабая связность и как событие её обеспечивает?** Классы знают друг о друге как можно меньше. Издатель события не знает подписчиков и не зависит от них: подписчиков можно добавлять и убирать без изменения кода датчика.
2. **Почему забытый подписчик может не собираться сборщиком мусора?** Ссылка на подписчика хранится в списке вызова события **у издателя** (датчика), а не наоборот. Пока жив издатель и подписчик не отписался, сборщик считает подписчика используемым.
3. **Что будет, если вызвать событие без подписчиков и без проверки на `null`?** Исключение `NullReferenceException`, поэтому пишут `?.Invoke(...)`.

---

## Задание 6. Калькулятор (210)

**Требовалось:** вычисления для `int` и `double` без копирования класса, новые операции добавляются снаружи, отдельный модуль собирает историю, калькулятор про него не знает.

### Хорошее решение

```csharp
public class CalculatedEventArgs<T>(string operation, T left, T right, T result) : EventArgs
{
    public string Operation { get; } = operation;
    public T Left { get; } = left;
    public T Right { get; } = right;
    public T Result { get; } = result;
}

/// <summary>Калькулятор, у которого набор операций задаётся снаружи.</summary>
public class Calculator<T>
{
    private readonly Dictionary<string, Func<T, T, T>> _operations = new();

    /// <summary>Возникает после каждого вычисления.</summary>
    public event EventHandler<CalculatedEventArgs<T>>? Calculated;

    /// <summary>Добавляет или заменяет операцию.</summary>
    public void Register(string name, Func<T, T, T> operation)
    {
        ArgumentException.ThrowIfNullOrEmpty(name);
        ArgumentNullException.ThrowIfNull(operation);
        _operations[name] = operation;
    }

    /// <summary>Выполняет операцию над двумя значениями.</summary>
    public T Calc(T a, T b, string op)
    {
        if (!_operations.TryGetValue(op, out var operation))
            throw new InvalidOperationException($"Неизвестная операция: {op}");

        var result = operation(a, b);
        Calculated?.Invoke(this, new CalculatedEventArgs<T>(op, a, b, result));
        return result;
    }
}
```

`Main` (фрагмент):

```csharp
var ints = new Calculator<int>();
ints.Register("+", (a, b) => a + b);

var doubles = new Calculator<double>();
doubles.Register("/", (a, b) => b == 0 ? throw new DivideByZeroException() : a / b);

var history = new List<string>();                             // «отдельный модуль»
doubles.Calculated += (s, e) => history.Add($"{e.Left} {e.Operation} {e.Right} = {e.Result}");

Console.WriteLine(ints.Calc(7, 3, "+"));                      // 10
Console.WriteLine(doubles.Calc(7.5, 2, "/"));                 // 3,75

doubles.Register("^", Math.Pow);                              // новая операция добавлена снаружи
Console.WriteLine(doubles.Calc(2, 10, "^"));

try { doubles.Calc(1, 2, "%"); }                              // неизвестная операция
catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); }

foreach (var line in history) Console.WriteLine(line);
```

**Бонус (для сильных):** на .NET 7+ можно написать `Calculator<T> where T : INumber<T>` и зарегистрировать стандартные `+ - * /` лямбдами в конструкторе (`a + b` для `T` тогда компилируется). Но и без этого решение через словарь делегатов полностью верно.

### Что смотреть в коде

- Один класс `Calculator<T>` для `int` и `double`.
- Операции хранятся в словаре, а не в `switch`: новая операция добавляется вызовом `Register`.
- Поиск через `TryGetValue` (один обход словаря).
- История собирается подписчиком снаружи.

### Типичные ошибки

- Проверка `TryGetValue` перевёрнута: исключение бросается, когда операция **найдена**.
- Словарь объявлен `static` и общий для всех калькуляторов.
- `where T : struct` плюс проверка `a is int || a is double` в рантайме: теряется смысл generic.
- Операция передаётся в каждый вызов `Calc`, регистрации нет.
- Событие не объявлено, но используется, или передаёт `op.ToString()` (имя типа делегата вместо операции).
- В `Main` степень зарегистрирована, но не вызвана; `int`-калькулятор не показан; история не выведена.
- Исключения `ArgumentNullException` для деления на ноль.

### Ответы на вопросы

1. **Почему для типа-параметра нельзя написать `a + b` и как обойти?** Компилятор не знает, какие операторы есть у `T`: `T` может быть чем угодно. Обойти можно двумя способами: ограничением `where T : INumber<T>` (современные .NET) или передачей операции снаружи как делегата `Func<T,T,T>`.
2. **Чем анонимный метод (`delegate { }`), лямбда и именованный метод отличаются?** У именованного метода есть имя, и он объявлен отдельно в классе. Анонимный метод (`delegate (int a) { … }`) и лямбда (`a => …`) имени не имеют и пишутся прямо в месте использования. Лямбда это более короткая и современная запись анонимного метода.
3. **Какой принцип SOLID нарушал `switch`?** Принцип открытости/закрытости (Open/Closed): чтобы добавить операцию, приходилось менять существующий код. Со словарём делегатов новые операции добавляются снаружи, а класс остаётся неизменным.

---

## Задание 10. Повтор операции (210)

**Требовалось:** любую ненадёжную операцию можно повторить несколько раз, операции возвращают разные типы, каждая неудачная попытка видна внешнему коду.

### Хорошее решение

```csharp
public class AttemptFailedEventArgs(int attempt, Exception error) : EventArgs
{
    public int Attempt { get; } = attempt;
    public Exception Error { get; } = error;
}

/// <summary>Повторяет ненадёжные операции.</summary>
public class Runner
{
    /// <summary>Возникает при каждой неудачной попытке.</summary>
    public event EventHandler<AttemptFailedEventArgs>? AttemptFailed;

    /// <summary>Выполняет операцию до maxAttempts раз; если все попытки неудачны, выбрасывает исключение.</summary>
    public T Execute<T>(Func<T> operation, int maxAttempts = 3)
    {
        ArgumentNullException.ThrowIfNull(operation);
        if (maxAttempts < 1) throw new ArgumentOutOfRangeException(nameof(maxAttempts));

        Exception? last = null;
        for (int attempt = 1; attempt <= maxAttempts; attempt++)
        {
            try { return operation(); }
            catch (Exception ex)
            {
                last = ex;
                AttemptFailed?.Invoke(this, new AttemptFailedEventArgs(attempt, ex));
            }
        }
        throw new InvalidOperationException($"Операция не выполнена за {maxAttempts} попыток", last);
    }
}
```

`Main` (фрагмент):

```csharp
var runner = new Runner();
int failures = 0;
runner.AttemptFailed += (s, e) =>
{
    failures++;
    Console.WriteLine($"Попытка {e.Attempt}: {e.Error.Message}");
};

string text = runner.Execute(() => File.ReadAllText("a.txt"));
int number  = runner.Execute(() => int.Parse(File.ReadAllText("n.txt")));

int calls = 0;                                                // «капризная» операция
string flaky = runner.Execute(() =>
{
    calls++;
    if (calls < 3) throw new IOException("временный сбой");
    return "готово";
});

try { runner.Execute<int>(() => throw new IOException("всегда падает")); }   // не срабатывает никогда
catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); }

Console.WriteLine($"Неудачных попыток всего: {failures}");
```

### Что смотреть в коде

- Один `Execute<T>` заменяет оба старых метода: тип результата параметризован, операция приходит как `Func<T>`.
- Метод не пишет в консоль: о каждой неудаче сообщает событие, а решает внешний код.
- Попыток ровно столько, сколько заказано (`<=` при отсчёте с `1`).
- Если все попытки провалились, выбрасывается исключение с исходной ошибкой внутри.
- Операции с аргументами передаются лямбдой: `() => Метод(x)`.

### Типичные ошибки

- Старые `LoadText` и `LoadNumber` остались рядом с новым методом.
- Цикл `for (int i = 0; i <= max; i++)` даёт на одну попытку больше.
- После цикла нет `return` или `throw`, поэтому метод не компилируется.
- Счётчик неудач объявлен локальной переменной внутри метода, а не подсчитан снаружи подписчиком.
- `Console.WriteLine` остался внутри класса.
- Возвращают `null` или `default`: это неотличимо от настоящего результата.
- Метод для чтения числа читал не тот файл.
- Не показали операцию, которая не срабатывает никогда.

### Ответы на вопросы

1. **Как передать в параметр-операцию метод, которому нужны аргументы?** Обернуть вызов в лямбду без параметров: `() => Метод(a, b)`. Лямбда «запомнит» `a` и `b`, а `Func<T>` вызовет её без аргументов.
2. **Что вернуть, если все попытки провалились?** Лучше выбросить исключение. `null` и `default` (например, `0`) неотличимы от настоящего результата и прячут ошибку; к тому же метод «обещает» вернуть значение типа `T`. Исключение прямо говорит, что значения нет. Допустимая альтернатива: объект результата с флагом `Success`, если вызывающий код должен разбирать оба случая.
3. **Когда удобнее передать обработчик ошибки параметром, а когда лучше событие?** Параметр удобен, когда реакция на ошибку своя для каждого конкретного вызова. Событие лучше, когда класс живёт долго и о сбоях должны узнавать сразу несколько независимых подписчиков (журнал, статистика, мониторинг).

---

## Частые ошибки в ответах на вопросы

- **Направление ссылки.** Событие хранит ссылку на подписчика (в списке вызова у издателя), а не подписчик на издателя.
- **`Predicate` и `Func`.** Это разные типы с одинаковой сигнатурой, а не «одно и то же».
- **Замыкание.** Захватывается переменная, а не её значение.
- **«Что вернуть при провале».** `null` и `default` скрывают ошибку, лучше исключение.
- **Пустые ответы.** Блок ответов нужно заполнить своими словами, даже если сомневаетесь: частичный ответ лучше пустого.

## Чек-лист самопроверки перед сдачей

1. Код компилируется и запускается без ошибок.
2. Старые методы, ставшие ненужными, удалены.
3. В классе нет `Console.WriteLine` там, где вывод должен решать вызывающий код.
4. Каждый пункт сценария в `Main` выполнен и виден в выводе.
5. У класса, методов и событий есть XML-комментарии: они говорят, что и зачем делает код.
6. События вызываются через `?.Invoke(...)`, объявлены как `event`.
7. Обработчики, от которых планируется отписываться, сохранены в переменные.
8. Все три ответа заполнены своими словами.
