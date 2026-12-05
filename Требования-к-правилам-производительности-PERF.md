# Требования к правилам производительности PERF-001 – PERF-006

Задача: #46 (Сфера tpivt7_26-136, родительская #39) · Используют: #47 (бэкенд), #49 (фронтенд), #52 (тестирование) · Основа: [Спецификация правил 1.4](Спецификация-правил-ревьюера-Java-TypeScript), раздел 5.3 · Версия 1.0 от 05.12.2026

> **Статус: предложение аналитика, ждёт согласования.** Состав спринта и уточнения условий ниже предлагаются для обсуждения с бэкендом, фронтендом и тестированием. После согласования статус меняется на «Согласовано» и заполняется таблица в конце страницы.

## Решение по составу спринта

Все шесть правил предлагается взять в спринт. Правила проверяются лексическим анализатором без LLM. Пять из шести строятся на одном и том же механизме: найти цикл и его тело, затем искать вызов внутри тела. Реализовав его один раз для PERF-001, бэкенд получает основу для PERF-004, PERF-005 и PERF-006.

| Правило | Этап по спецификации | В спринте | Серьёзность | Что откладывается и почему |
|---|---|---|---|---|
| PERF-001 Запрос к БД в цикле | 1 | Да, приоритет 1 | MEDIUM; LOW, если запрос не зависит от переменной цикла | Поиск запросов в методах, вызванных из цикла (глубина 1): нужен разбор перегрузок, есть риск двойных замечаний. Распознавание пагинации через LLM заменено правилом по именам переменных |
| PERF-003 Вложенный subscribe | 1 | Да, приоритет 2 | MEDIUM; LOW без зависимости от внешнего значения | Ничего |
| PERF-002 Блокирующий вызов в async | 2 | Да, приоритет 3 | MEDIUM | Ничего |
| PERF-006 Конкатенация строк в цикле | 3 | Да, приоритет 4 | LOW | Ничего |
| PERF-005 Дорогое вычисление в цикле | 3 | Да, приоритет 5 | LOW | Настройка списка дорогих операций пользователем: API настроек принимает для правила только `enabled`. В MVP список задаётся в коде |
| PERF-004 Линейный поиск в цикле | 3 | Да, приоритет 6 | MEDIUM | Ничего, но правило срабатывает только когда тип коллекции виден в том же файле |

Если к концу спринта не хватает времени, первым переносится PERF-004 (больше всего зависит от определения типа), затем PERF-005. PERF-001 и PERF-003 входят в правила этапа 1 из плана демо (эпик Э4) и не переносятся.

Объяснение и патч от LLM (`suggested_fix`) для всех шести правил появятся после MVP. Сейчас `suggested_fix: null`.

## Общие положения

**Платформа файла:** `.java` → Java, `.tsx` → React, `.ts` → Angular, если в ближайшем `package.json` есть `@angular/core`, иначе TS-бэкенд.

**Пропускаются** node_modules, dist, build, target, .git, `*.min.js`, `*.d.ts` и тестовые файлы (`test`, `tests`, `__tests__`, `fixtures`, `*Test.java`, `*.spec.ts`, `*.test.ts`, `*.spec.tsx`, `*.test.tsx`). В спецификации тестовые каталоги исключены только для PERF-002. Здесь исключение распространено на все правила категории: производительность тестов в ревью PR не оценивается.

**Формат замечания** как у правил безопасности и надёжности: `category: "Performance"`, `confidence: 1.0`, `verified: null`, `suggested_fix: null`, `snippet` – первая строка места обнаружения. Подавление: `reviewer-ignore: PERF-00X причина` на строке замечания или строкой выше.

Спецификация для PERF-001 говорит «последовательное выполнение задокументировано комментарием». Предлагается считать таким комментарием только `reviewer-ignore: PERF-001 причина`. Свободный комментарий анализатор не может однозначно отличить от обычного пояснения.

### Что считается циклом

| Платформа | Циклы |
|---|---|
| Java | `for`, for-each, `while`, `do ... while`; `.forEach(...)` у любой переменной; операции потока `map`, `filter`, `flatMap`, `forEach`, `anyMatch`, `allMatch`, `noneMatch`, `peek`, если в той же цепочке раньше есть `.stream()`, `.parallelStream()`, `Stream.of(...)` или `IntStream.range(...)` |
| TypeScript (все платформы) | `for`, `for...of`, `for...in`, `while`, `do ... while`; методы массива `forEach`, `map`, `filter`, `flatMap`, `some`, `every`, `reduce`, `find`, `findIndex` с колбэком |

Телом цикла считается блок оператора или колбэк итерационного метода. Для Java `.map(...)` без `.stream()` в цепочке не считается циклом: это может быть `Optional.map` или `Mono.map`. Аналогично `pipe(map(...))` в RxJS не цикл: это функция `map`, а не метод массива.

**Переменная цикла:** переменная for-each и `for...of`, счётчик `for` (`i`), параметры колбэка итерационного метода.

**Малое фиксированное число итераций.** Цикл считается малым, если это `for (int i = 0; i < N; i++)` или `for (let i = 0; i < N; i++)` с целым литералом N, либо обход литерала массива или `List.of(...)`, `Arrays.asList(...)`, `Set.of(...)` из N элементов. Предел N: 3 для PERF-001, 10 для PERF-004, PERF-005 и PERF-006 (как в спецификации).

## PERF-001. Запрос к базе данных внутри цикла

**Платформы:** Java, TS-бэкенд.

### Условия срабатывания

1. В теле цикла есть обращение к БД:
   - Java, Spring Data: вызов у переменной, поля или параметра, чей тип в этом файле заканчивается на `Repository` или `Repo`, либо имя заканчивается на `Repository` или `Repo`, методов `find*`, `exists*`, `count*`, `getById`;
   - Java, JPA: `find`, `createQuery`, `createNativeQuery`, `createNamedQuery` у `EntityManager` (тип в файле или имя `entityManager`, `em`);
   - Java, JDBC: `query*`, `update`, `batchUpdate` у `JdbcTemplate` и `NamedParameterJdbcTemplate` (тип в файле или имя `jdbcTemplate`, `jdbc`); `execute`, `executeQuery`, `executeUpdate` у переменной типа `Statement`, `PreparedStatement`, `CallableStatement`;
   - TS-бэкенд, node-postgres: `query` у `pool`, `client`, `db`, `conn`, `connection` или у переменной, созданной через `new Pool(...)`, `new Client(...)`, `pool.connect()`.
2. Серьёзность MEDIUM, если в аргументах вызова есть переменная цикла или переменная, объявленная в теле цикла. Иначе LOW: запрос на каждой итерации возвращает одно и то же, и его можно просто вынести из цикла.

`Promise.all(ids.map((id) => pool.query(...)))` тоже даёт замечание: запросы идут параллельно, но их по-прежнему столько же, сколько элементов, и они занимают соединения пула.

### Когда не срабатывает

- Малый фиксированный цикл (не больше 3 итераций).
- Пагинация: цикл `while` или `do ... while`, у которого в аргументах запроса есть переменная с именем, содержащим `page`, `offset`, `cursor`, `after`, `pageable` или `lastId` (без учёта регистра). В спецификации это решает LLM, здесь предлагается правило по именам.
- Пакетные методы вне цикла: `findAllById`, `WHERE id = ANY($1)`.
- Запрос в методе, который вызывается из цикла (глубина 1 по спецификации). В MVP не проверяется.

### Позиция и сообщение

`line_start` – строка вызова запроса, `line_end` – конец вызова. Если в теле цикла несколько запросов, замечание на каждый.

- MEDIUM: «Запрос к БД `<вызов>` выполняется на каждой итерации цикла (строка N). Аргумент зависит от `<переменная цикла>`: для 500 элементов это 500 запросов вместо одного.»
- LOW: «Запрос к БД `<вызов>` выполняется на каждой итерации цикла (строка N), хотя его аргументы от итерации не зависят.»

**Рекомендация:** MEDIUM: «Соберите идентификаторы и выполните один запрос: findAllById в Spring Data, WHERE id = ANY($1) в node-postgres. Затем работайте с результатом через Map по идентификатору.» LOW: «Выполните запрос один раз перед циклом и используйте результат внутри цикла.»

### Примеры

**P1-1. Java, findById в for-each (срабатывает)**

```java
for (Long userId : userIds) {
    User user = userRepository.findById(userId).orElseThrow(); // ⚠ PERF-001
    names.add(user.getName());
}
```

Ожидаемо: PERF-001, MEDIUM, строка 2.

**P1-2. TS-бэкенд, pool.query в for...of (срабатывает)**

```ts
for (const id of userIds) {
  const { rows } = await pool.query("SELECT name FROM users WHERE id = $1", [id]); // ⚠ PERF-001
  names.push(rows[0].name);
}
```

Ожидаемо: PERF-001, MEDIUM, строка 2.

**P1-3. Java, запрос не зависит от элемента (срабатывает)**

```java
for (Order order : orders) {
    Settings s = settingsRepository.findByCode("DEFAULT"); // ⚠ PERF-001
    order.applyLimits(s);
}
```

Ожидаемо: PERF-001, LOW, строка 2.

**P1-4. TS-бэкенд, Promise.all с map (срабатывает)**

```ts
const users = await Promise.all(
  ids.map((id) => pool.query("SELECT * FROM users WHERE id = $1", [id])), // ⚠ PERF-001
);
```

Ожидаемо: PERF-001, MEDIUM, строка 2.

**P1-5. Java, пакетная выборка (не срабатывает)**

```java
List<User> users = userRepository.findAllById(userIds);
users.forEach(u -> names.add(u.getName()));
```

Ожидаемо: замечаний нет.

**P1-6. Java, пагинация (не срабатывает)**

```java
int page = 0;
Page<Order> batch;
do {
    batch = orderRepository.findByStatus(Status.NEW, PageRequest.of(page++, 500));
    process(batch.getContent());
} while (batch.hasNext());
```

Ожидаемо: замечаний нет.

**P1-7. Java, Optional.map (граничный, не срабатывает)**

```java
return userId.map(id -> userRepository.findById(id)).orElse(Optional.empty());
```

Ожидаемо: замечаний нет: `map` у Optional не цикл.

**P1-8. Java, фиксированные 3 итерации (граничный, не срабатывает)**

```java
for (int i = 0; i < 3; i++) {
    stats.add(statsRepository.countByLevel(i));
}
```

Ожидаемо: замечаний нет.

## PERF-002. Блокирующий вызов в асинхронном контексте

**Платформы:** Java (Spring WebFlux, CompletableFuture), TS-бэкенд.

### Условия срабатывания

1. Java, асинхронный контекст:
   - тело метода, чей тип возврата `Mono<...>`, `Flux<...>`, `Mono` или `Flux`, включая лямбды внутри него;
   - лямбды в `thenApply`, `thenAccept`, `thenCompose`, `thenRun`, `thenCombine`, `whenComplete`, `handle` у CompletableFuture.
2. Java, блокирующие вызовы: `.block()`, `.block(<таймаут>)`, `.blockFirst()`, `.blockLast()`, `.toFuture().join()`, `.join()` без аргументов, `.get()` и `.get(<таймаут>)` у переменной, объявленной в файле как `Future` или `CompletableFuture`, `Thread.sleep(...)`.
3. TS-бэкенд, асинхронный контекст: `async function`, `async`-метод, `async`-стрелочная функция, а также любой колбэк, переданный в `app.get`, `app.post`, `app.put`, `app.patch`, `app.delete`, `app.all`, `app.use` и то же у `router`.
4. TS-бэкенд, синхронные вызовы: `fs.*Sync`, `child_process.execSync`, `spawnSync`, `execFileSync`, `crypto.pbkdf2Sync`, `crypto.scryptSync`, `zlib.*Sync`, `bcrypt.hashSync`, `bcrypt.compareSync`. Распознаются обращения через модуль (`fs.readFileSync`, `cp.execSync`) и функции, импортированные из этих модулей по имени (`import { readFileSync } from "node:fs"`).

### Когда не срабатывает

- Код верхнего уровня модуля и `main`: инициализация при старте.
- Скрипты и утилиты: файлы с первой строкой `#!`, файлы в каталогах `scripts`, `bin`, `tools`, конфигурации сборки (`*.config.ts`).
- Тестовые файлы.
- Java: блокирующий код внутри `Mono.fromCallable(...)` или `Mono.fromRunnable(...)`, если в той же цепочке есть `.subscribeOn(Schedulers.boundedElastic())`. Это рекомендуемый способ вызвать блокирующую библиотеку из WebFlux.
- Java: `supplyAsync` и `runAsync` с явным пулом потоков вторым аргументом.

### Позиция и сообщение

`line_start` – строка блокирующего вызова. Одно замечание на вызов.

- Java: «Блокирующий вызов `<вызов>` в методе `<имя>`, который возвращает `<Mono | Flux>`: поток обработки ждёт завершения операции и не может обслуживать другие запросы.»
- Java, CompletableFuture: «Блокирующий вызов `<вызов>` внутри `<thenApply ...>`: поток пула ждёт завершения операции.»
- TS: «Синхронный вызов `<вызов>` внутри `<async-функции имя | обработчика app.get("/report")>`: пока он выполняется, Node.js не обрабатывает другие запросы.»

**Рекомендация:** «Java: возвращайте Mono или Flux и комбинируйте их через flatMap, блокирующие библиотеки вызывайте через Mono.fromCallable с subscribeOn(Schedulers.boundedElastic()). TypeScript: используйте асинхронные версии API (fs.promises.*, bcrypt.hash) с await.»

### Примеры

**P2-1. Java, block() в WebFlux (срабатывает)**

```java
@GetMapping("/users/{id}")
public Mono<User> get(@PathVariable Long id) {
    User user = userClient.fetchUser(id).block(); // ⚠ PERF-002
    return Mono.just(user);
}
```

Ожидаемо: PERF-002, MEDIUM, строка 3.

**P2-2. TS-бэкенд, readFileSync в обработчике (срабатывает)**

```ts
app.get("/report", async (req, res) => {
  const data = fs.readFileSync("./big-report.json", "utf8"); // ⚠ PERF-002
  res.send(data);
});
```

Ожидаемо: PERF-002, MEDIUM, строка 2.

**P2-3. TS-бэкенд, hashSync в async-функции (срабатывает)**

```ts
import bcrypt from "bcrypt";

export async function register(email: string, password: string) {
  const hash = bcrypt.hashSync(password, 12); // ⚠ PERF-002
  await users.insert(email, hash);
}
```

Ожидаемо: PERF-002, MEDIUM, строка 4.

**P2-4. Java, join() внутри thenApply (срабатывает)**

```java
return loadOrder(id).thenApply(order -> {
    Customer c = loadCustomer(order.customerId()).join(); // ⚠ PERF-002
    return new OrderView(order, c);
});
```

Ожидаемо: PERF-002, MEDIUM, строка 2.

**P2-5. TS-бэкенд, асинхронная версия (не срабатывает)**

```ts
app.get("/report", async (req, res) => {
  const data = await fs.promises.readFile("./big-report.json", "utf8");
  res.send(data);
});
```

Ожидаемо: замечаний нет.

**P2-6. TS-бэкенд, чтение конфигурации при старте (не срабатывает)**

```ts
const config = JSON.parse(fs.readFileSync("./config.json", "utf8"));

export function port() {
  return config.port;
}
```

Ожидаемо: замечаний нет: код верхнего уровня, функция `port` не асинхронная.

**P2-7. Java, fromCallable с boundedElastic (граничный, не срабатывает)**

```java
public Mono<byte[]> pdf(Long id) {
    return Mono.fromCallable(() -> legacyPdfService.render(id).get())
               .subscribeOn(Schedulers.boundedElastic());
}
```

Ожидаемо: замечаний нет.

## PERF-003. Вложенный subscribe в RxJS

**Платформы:** Angular.

### Условия срабатывания

1. Вызов `.subscribe(...)` находится внутри колбэка другого `.subscribe(...)`: стрелочной функции, `function` или объекта наблюдателя `{ next, error, complete }`.
2. Серьёзность MEDIUM, если во внутреннем вызове (в выражении перед `.subscribe` или в его аргументах) используется параметр колбэка внешнего `subscribe` или переменная, объявленная в этом колбэке.
3. Иначе LOW.

Проверяются все файлы платформы Angular, не только компоненты: вложенные подписки встречаются и в сервисах.

### Когда не срабатывает

- Внутренний `subscribe` находится в обработчике, не связанном с потоком: колбэк `addEventListener`, `setTimeout`, `setInterval`, `requestAnimationFrame`, вложенный между внешним и внутренним `subscribe`.
- Внутренний `subscribe` в методе, который вызывается из колбэка. Такой случай лексически не виден.
- Операторы `switchMap`, `mergeMap`, `concatMap`, `exhaustMap` внутри `pipe` без вложенного `subscribe`.

### Позиция и сообщение

`line_start` – строка внутреннего `.subscribe`. При трёх уровнях вложенности замечаний два: на второй и третий уровень.

- MEDIUM: «Вложенный subscribe: подписка внутри колбэка внешнего subscribe (строка N) использует `<параметр>`. При новом значении внешнего потока старый запрос не отменяется, и его ответ может перезаписать актуальные данные.»
- LOW: «Вложенный subscribe: подписка внутри колбэка внешнего subscribe (строка N). Вложенные подписки сложнее отменять и обрабатывать в них ошибки.»

**Рекомендация:** «Объедините потоки операторами в pipe: switchMap отменяет предыдущий запрос, mergeMap выполняет параллельно, concatMap по очереди; для независимых потоков используйте forkJoin или combineLatest. Подписывайтесь один раз.»

### Примеры

**P3-1. Параметр маршрута во внутреннем запросе (срабатывает)**

```ts
ngOnInit(): void {
  this.route.params.subscribe((params) => {
    this.userService.getUser(params["id"]).subscribe((user) => { // ⚠ PERF-003
      this.user = user;
    });
  });
}
```

Ожидаемо: PERF-003, MEDIUM, строка 3.

**P3-2. Внутренний поток не зависит от внешнего (срабатывает)**

```ts
this.auth.user$.subscribe(() => {
  this.settings.load().subscribe((s) => (this.settings = s)); // ⚠ PERF-003
});
```

Ожидаемо: PERF-003, LOW, строка 2.

**P3-3. Объект наблюдателя (срабатывает)**

```ts
this.orders$.subscribe({
  next: (orders) => {
    this.api.stats(orders.map((o) => o.id)).subscribe((s) => (this.stats = s)); // ⚠ PERF-003
  },
  error: (e) => this.toast.error(e),
});
```

Ожидаемо: PERF-003, MEDIUM, строка 3.

**P3-4. switchMap (не срабатывает)**

```ts
this.route.params
  .pipe(switchMap((params) => this.userService.getUser(params["id"])))
  .subscribe((user) => (this.user = user));
```

Ожидаемо: замечаний нет.

**P3-5. Подписка в обработчике таймера (граничный, не срабатывает)**

```ts
this.config$.subscribe((cfg) => {
  setTimeout(() => this.api.ping(cfg.url).subscribe(), 5000);
});
```

Ожидаемо: замечаний нет.

## PERF-004. Линейный поиск по коллекции внутри цикла

**Платформы:** Java, TS-бэкенд, React, Angular.

### Условия срабатывания

1. В теле цикла, включая колбэк итерационного метода, вызывается линейный поиск:
   - Java: `contains`, `indexOf`, `lastIndexOf`, `remove(<объект>)` у списка; `Collections.frequency(<список>, ...)`;
   - TypeScript: `includes`, `indexOf`, `lastIndexOf`, `find`, `findIndex`, `some` у массива.
2. Коллекция, по которой идёт поиск, – список или массив, и это видно в том же файле:
   - Java: объявление с типом `List<...>`, `ArrayList<...>`, `LinkedList<...>` или инициализатор `new ArrayList<>(...)`, `new LinkedList<>(...)`, `Arrays.asList(...)`, `List.of(...)`, `.toList()`, `.collect(Collectors.toList())`;
   - TypeScript: тип `T[]`, `Array<T>`, `ReadonlyArray<T>` или инициализатор `[...]`, `Array.from(...)`, `Object.keys(...)`, `Object.values(...)`, результат `.map(...)`, `.filter(...)`, `.slice(...)`.
3. Коллекция объявлена вне цикла и не является коллекцией, которую этот цикл обходит.

Если тип коллекции определить нельзя (поле из другого класса, результат метода без объявленного типа, `var` с неизвестным инициализатором), правило не срабатывает. Так исключаются ложные срабатывания на строках: `name.includes("x")` и `text.indexOf(":")` у строки не являются поиском по коллекции.

### Когда не срабатывает

- Коллекция поиска – литерал не больше чем из 10 элементов: `["draft", "review"].includes(status)`, `List.of("A", "B").contains(x)`, а также переменная, объявленная таким литералом.
- Малый фиксированный цикл (не больше 10 итераций).
- Поиск по `Set` или `Map` (`contains`, `has`, `get`, `containsKey`).

### Позиция и сообщение

`line_start` – строка вызова поиска.

Сообщение: «Линейный поиск `<коллекция>.<метод>(...)` по списку выполняется на каждой итерации цикла (строка N). Время работы растёт как произведение размеров коллекций: для 10 000 × 10 000 элементов это до 100 млн сравнений.»

**Рекомендация:** «Перед циклом постройте Set (для проверки наличия) или Map по ключу (для поиска объекта) и используйте внутри цикла contains, has или get.»

### Примеры

**P4-1. Java, List.contains в for-each (срабатывает)**

```java
List<Long> blockedIds = blockedUserRepository.findAllIds();
for (Order order : orders) {
    if (blockedIds.contains(order.getUserId())) { // ⚠ PERF-004
        order.reject();
    }
}
```

Ожидаемо: PERF-004, MEDIUM, строка 3.

**P4-2. TypeScript, includes в filter (срабатывает)**

```ts
const blockedIds: string[] = await loadBlocked();
const rejected = orders.filter((o) => blockedIds.includes(o.userId)); // ⚠ PERF-004
```

Ожидаемо: PERF-004, MEDIUM, строка 2.

**P4-3. React, find внутри map при отрисовке (срабатывает)**

```tsx
export function OrderList({ orders, users }: { orders: Order[]; users: User[] }) {
  return (
    <ul>
      {orders.map((o) => (
        <li key={o.id}>{users.find((u) => u.id === o.userId)?.name}</li> // ⚠ PERF-004
      ))}
    </ul>
  );
}
```

Ожидаемо: PERF-004, MEDIUM, строка 5.

**P4-4. Java, поиск по Set (не срабатывает)**

```java
Set<Long> blockedIds = new HashSet<>(blockedUserRepository.findAllIds());
for (Order order : orders) {
    if (blockedIds.contains(order.getUserId())) order.reject();
}
```

Ожидаемо: замечаний нет.

**P4-5. TypeScript, маленький литерал (не срабатывает)**

```ts
for (const doc of docs) {
  if (["draft", "review"].includes(doc.status)) pending.push(doc);
}
```

Ожидаемо: замечаний нет.

**P4-6. TypeScript, тип неизвестен (граничный, не срабатывает)**

```ts
for (const row of rows) {
  if (this.cache.includes(row.key)) hits++;
}
```

Ожидаемо: замечаний нет: тип `this.cache` в файле не виден (это может быть строка или Set).

## PERF-005. Повторное дорогое вычисление внутри цикла

**Платформы:** Java, TS-бэкенд, React, Angular.

### Условия срабатывания

1. В теле цикла вызывается дорогая операция:

| Платформа | Операция | Аргумент, от которого зависит стоимость |
|---|---|---|
| Java | `Pattern.compile(p)` | `p` |
| Java | `s.matches(p)`, `s.replaceAll(p, r)`, `s.replaceFirst(p, r)` | `p` |
| Java | `s.split(p)`, если `p` – литерал длиннее одного символа | `p` |
| Java | `DateTimeFormatter.ofPattern(f)`, `new SimpleDateFormat(f)`, `new DecimalFormat(f)` | `f` |
| Java | `new ObjectMapper()`, `new Gson()` | без аргументов, всегда одинаковы |
| Java | `MessageDigest.getInstance(a)`, `Cipher.getInstance(a)` | `a` |
| TypeScript | `new RegExp(p, flags)` | `p` |
| TypeScript | `JSON.parse(x)`, `JSON.stringify(x)`, `structuredClone(x)` | `x` |
| TypeScript | `arr.sort(...)`, `arr.toSorted(...)` | `arr` |
| TypeScript | `new Intl.NumberFormat(...)`, `new Intl.DateTimeFormat(...)`, `new Intl.Collator(...)` | все аргументы |

2. Аргумент из третьего столбца не зависит от итерации: это литерал, константа или переменная, объявленная вне цикла и не изменяемая в нём. Изменением считается присваивание (`=`, `+=`), `++`/`--`, а для массивов и объектов также `push`, `pop`, `splice`, `shift`, `unshift`, присваивание элементу или свойству (`arr[i] =`, `obj.x =`).
3. Список операций хранится в коде анализатора одной константой. Дополнение списка пользователем откладывается: API настроек проверки принимает для правила только `enabled`.

### Когда не срабатывает

- Аргумент зависит от итерации: переменная цикла, переменная из тела цикла или изменяемая в цикле.
- Малый фиксированный цикл (не больше 10 итераций).
- `Matcher.matches()` без аргументов, `Pattern` из поля: уже скомпилированный шаблон.
- Литерал регулярного выражения `/.../` в TypeScript: движок компилирует его один раз.

### Позиция и сообщение

`line_start` – строка дорогой операции.

Сообщение: «`<операция>` выполняется на каждой итерации цикла (строка N), хотя `<аргумент>` не меняется между итерациями. Результат можно вычислить один раз перед циклом.» Для `String.matches`, `replaceAll`, `split`: «`<операция>` компилирует регулярное выражение при каждом вызове ...».

**Рекомендация:** «Выполните вычисление один раз перед циклом и переиспользуйте результат: скомпилированный Pattern, готовый форматтер, разобранный объект, отсортированный массив. В Java неизменяемые значения уровня класса вынесите в поля private static final.»

### Примеры

**P5-1. Java, String.matches с литералом (срабатывает)**

```java
for (String line : lines) {
    if (line.matches("\\d{4}-\\d{2}-\\d{2}")) { // ⚠ PERF-005
        dates.add(line);
    }
}
```

Ожидаемо: PERF-005, LOW, строка 2.

**P5-2. TypeScript, JSON.parse одной и той же строки (срабатывает)**

```ts
for (const row of rows) {
  const config = JSON.parse(configText); // ⚠ PERF-005
  row.currency = config.currency;
}
```

Ожидаемо: PERF-005, LOW, строка 2.

**P5-3. Java, форматтер в stream (срабатывает)**

```java
List<String> dates = orders.stream()
        .map(o -> o.createdAt().format(DateTimeFormatter.ofPattern("dd.MM.yyyy"))) // ⚠ PERF-005
        .toList();
```

Ожидаемо: PERF-005, LOW, строка 2.

**P5-4. Java, скомпилированный Pattern (не срабатывает)**

```java
Pattern datePattern = Pattern.compile("\\d{4}-\\d{2}-\\d{2}");
for (String line : lines) {
    if (datePattern.matcher(line).matches()) dates.add(line);
}
```

Ожидаемо: замечаний нет.

**P5-5. TypeScript, разбирается строка из итерации (не срабатывает)**

```ts
for (const msg of messages) {
  handle(JSON.parse(msg.body));
}
```

Ожидаемо: замечаний нет.

**P5-6. TypeScript, массив меняется в цикле (граничный, не срабатывает)**

```ts
for (const job of incoming) {
  queue.push(job);
  queue.sort((a, b) => a.priority - b.priority);
}
```

Ожидаемо: замечаний нет: `queue` изменяется в цикле.

## PERF-006. Конкатенация строк в цикле

**Платформы:** Java. TypeScript не проверяется: движки JavaScript склеивают строки без копирования.

### Условия срабатывания

1. Переменная объявлена с типом `String` вне цикла: локальная переменная того же метода или поле класса.
2. В теле цикла ей присваивается результат конкатенации с её же значением: `s += ...` или `s = s + ...`.

### Когда не срабатывает

- Малый фиксированный цикл (не больше 10 итераций).
- Переменная объявлена внутри цикла.
- Используется `StringBuilder`, `StringJoiner`, `String.join`, `Collectors.joining`.

### Позиция и сообщение

`line_start` – строка первой конкатенации в цикле, `line_end` – строка последней конкатенации той же переменной в этом цикле. Одно замечание на пару «переменная, самый внешний цикл, вне которого она объявлена».

Сообщение: «Строка `<имя>` накапливается через `<+= | s = s + ...>` в цикле (строка N). Каждая итерация создаёт новую строку и копирует всё накопленное: время растёт квадратично от длины результата.»

**Рекомендация:** «Используйте StringBuilder; для объединения коллекции через разделитель – String.join или Collectors.joining.»

Пересечение: это же находят SpotBugs (SBSC_USE_STRINGBUFFER_CONCATENATION) и Sonar. Правило оставлено ради единого отчёта.

### Примеры

**P6-1. += в for-each (срабатывает)**

```java
String csv = "";
for (User user : users) {
    csv += user.getName() + ";"; // ⚠ PERF-006
}
```

Ожидаемо: PERF-006, LOW, строка 3.

**P6-2. s = s + ... в while, две строки (срабатывает)**

```java
String report = header;
while (it.hasNext()) {
    Row r = it.next();
    report = report + r.title(); // ⚠ PERF-006
    report += "\n";
}
```

Ожидаемо: PERF-006, LOW, строки 4–5, одно замечание.

**P6-3. StringBuilder (не срабатывает)**

```java
StringBuilder csv = new StringBuilder();
for (User user : users) {
    csv.append(user.getName()).append(';');
}
```

Ожидаемо: замечаний нет.

**P6-4. Переменная внутри цикла (не срабатывает)**

```java
for (User user : users) {
    String line = user.getFirstName();
    line += " " + user.getLastName();
    lines.add(line);
}
```

Ожидаемо: замечаний нет.

**P6-5. Фиксированные 5 итераций (граничный, не срабатывает)**

```java
String stars = "";
for (int i = 0; i < 5; i++) {
    stars += "*";
}
```

Ожидаемо: замечаний нет.

## Описания для каталога и карточек правил (для #49)

Правила находятся в категории «Производительность» настроек проверки, все включены по умолчанию. После реализации правило получает `available=true`.

| Правило | Кратко | Когда срабатывает | Как исправить | Ограничения MVP |
|---|---|---|---|---|
| PERF-001 | Отдельный запрос к БД для каждого элемента цикла (N+1) | В цикле вызывается репозиторий Spring Data, EntityManager, JdbcTemplate, Statement или `pool.query`. MEDIUM, если запрос зависит от элемента, LOW, если нет | Один пакетный запрос (findAllById, `WHERE id = ANY($1)`) и Map по идентификатору | Запросы в методах, вызванных из цикла, не находятся. Пагинация распознаётся по именам переменных |
| PERF-002 | Блокирующий вызов там, где поток не должен ждать | `.block()`, `.join()`, `Future.get()`, `Thread.sleep` в методах WebFlux и колбэках CompletableFuture; `fs.*Sync`, `execSync`, `hashSync` в async-функциях и обработчиках Express | Mono/Flux и flatMap; асинхронные версии API с await | Код запуска и скрипты сборки не проверяются |
| PERF-003 | Подписка внутри подписки RxJS | `.subscribe` внутри колбэка другого `.subscribe` в Angular. MEDIUM, если внутренний поток зависит от внешнего значения | switchMap, mergeMap, concatMap, forkJoin в pipe и одна подписка | Подписки в методах, вызванных из колбэка, не находятся |
| PERF-004 | Поиск по списку на каждой итерации цикла | `contains`, `indexOf`, `includes`, `find`, `some` по списку или массиву внутри цикла | Set или Map перед циклом | Тип коллекции должен быть виден в том же файле |
| PERF-005 | Одинаковое дорогое вычисление на каждой итерации | Компиляция регулярного выражения, создание форматтера, `JSON.parse` одной строки, сортировка неизменного массива в цикле | Вычислить один раз перед циклом | Список операций фиксирован, пользователь его не меняет |
| PERF-006 | Строка накапливается через += в цикле (Java) | `s += ...` или `s = s + ...` для String, объявленной вне цикла | StringBuilder, String.join, Collectors.joining | Только Java |

## Для тестирования (#52)

- Примеры P1-1…P6-5 – готовые тест-кейсы с правилом, серьёзностью и строкой либо «замечаний нет». Для набора `dataset/` (Приложение А спецификации): с `⚠` – `pos_*`, без замечаний – `neg_*`, «граничный» – `edge_*`.
- Проверить, что правило не срабатывает в тестовых файлах, и подавление `reviewer-ignore: PERF-00X причина`.
- Проверить карточки и каталог: название, описание, «Ограничения MVP», включение и выключение правил категории «Производительность» в настройках.
- Проверить, что выключенное в настройках правило попадает в «Не проверялись» отчёта.

## Открытые вопросы

1. PERF-001: считать ли операции записи в цикле (`save`, `delete`, `INSERT`) тем же нарушением? В спецификации только чтение. Предлагается добавить после MVP с серьёзностью LOW.
2. PERF-004 для React и Angular: оставить MEDIUM, как в спецификации, или понизить до LOW? В интерфейсе списки обычно короткие.
3. PERF-002: считать ли асинхронным контекстом методы с `@Async` в Spring MVC?

## Согласование

| Роль | Что проверить | Статус |
|---|---|---|
| Бэкенд (#47) | Состав спринта, порядок, сужения, распознавание циклов | ожидает |
| Фронтенд (#49) | Тексты каталога и карточек, категория в настройках | ожидает |
| Тестирование (#52) | Примеры и ожидаемые результаты | ожидает |
