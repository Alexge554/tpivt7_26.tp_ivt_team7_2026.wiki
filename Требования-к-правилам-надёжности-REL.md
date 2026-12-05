# Требования к правилам надёжности REL-001 – REL-007

Задача: #50 (Сфера tpivt7_26-132, родительская #38) · Используют: #53 (бэкенд), #51 (фронтенд), #54 (тестирование) · Основа: [Спецификация правил 1.4](Спецификация-правил-ревьюера-Java-TypeScript), раздел 5.2 · Версия 1.0 от 05.12.2026

> **Статус: предложение аналитика, ждёт согласования.** Страница сверяет спецификацию 1.4 с поведением анализатора после доработки в #53 (PR #59, слит в master). Всё, что описано в разделах «Условия срабатывания», уже выполняется при анализе Pull Request. После согласования с бэкендом, фронтендом и тестированием статус меняется на «Согласовано» и заполняется таблица в конце страницы.

## Состав спринта

| Правило | Платформы | Статус в спринте | Что доработано в #53 | Что остаётся после MVP и почему |
|---|---|---|---|---|
| REL-001 Пустой catch | Java, TS-бэкенд, React, Angular | Готово, выполняется | Ничего, поведение совпадало со спецификацией | Объяснение и патч от LLM |
| REL-002 Валидация входных данных | Java, TS-бэкенд | **LLM-правило, после MVP** | Не выполняется | Вывод о том, проверены ли поля, делает модель по контексту DTO и обработчика. В MVP LLM нет, правило показывается в каталоге недоступным и попадает в отчёте в «Не проверялись (LLM)» |
| REL-003 Неосвобождённые ресурсы | Java, TS-бэкенд | Готово, выполняется | Ресурсы, объявленные через `var` | Неочевидная передача владения (ресурс закрывается в колбэке или в другом методе) разбирается LLM |
| REL-004 Подписки без очистки | React, Angular | Готово, выполняется | Angular: поле с долгоживущим потоком, отписка засчитывается только в `ngOnDestroy`, `Subscription.add`, `ReplaySubject` | HTTP-запросы и нестандартная отписка (базовый класс с `destroy$`) разбираются LLM |
| REL-005 Забытый await | TS-бэкенд, React, Angular | Готово, выполняется | Цепочка `.then` без обработки ошибки, `Promise.all/allSettled/race/any` без `await` | Промисы из импортированных функций: нужна информация о типах (сервис типов TypeScript) |
| REL-006 Разыменование без проверки | Java, TS-бэкенд, React, Angular | Готово, выполняется | Ничего, поведение совпадало со спецификацией в пределах лексического анализа | TypeScript: оператор `!` по типу выражения, а не по списку вызовов, требует сервиса типов |
| REL-007 Сравнение строк через == | Java | Готово, выполняется | Вызов метода этого файла, который возвращает `String` | Типы из других классов и файлов |

В каталоге и настройках проверки правила REL-001, REL-003 – REL-007 отмечены как готовые к запуску (`available: true` в `GET /api/v1/rules`, `execution_available: true` в настройках проверки). REL-002 недоступно для выбора.

## Общие положения

**Платформа файла:** `.java` → Java, `.tsx` → React, `.ts` → Angular, если в ближайшем `package.json` есть `@angular/core`, иначе TS-бэкенд. Правило другой платформы к файлу не применяется.

**Пропускаются** каталоги node_modules, dist, build, target, .git, файлы `*.min.js`, `*.d.ts`. Тестовые файлы правилами надёжности проверяются.

**Формат замечания** (раздел 4 спецификации): `category: "Reliability"`, `confidence: 1.0`, `verified: null`, `suggested_fix: null`, `snippet` – первая строка места обнаружения (не длиннее 200 символов). Одно замечание на правило и строку файла.

**Подавление:** комментарий `reviewer-ignore: REL-00X причина` на строке замечания или строкой выше ставит `suppressed: true`. Причина обязательна.

**Ограничение анализатора.** Анализ лексический: нет синтаксического дерева и информации о типах. Тип переменной известен, только если она объявлена в том же файле.

## REL-001. Пустой catch или потеря исключения

**Платформы:** Java, TS-бэкенд, React, Angular.

### Условия срабатывания

1. Блок `catch` пустой или содержит только комментарий.
2. Блок `catch`, в котором переменная исключения не используется и нет ни `throw`, ни логирования (`log.*`, `logger.*`, `LOG.*`, `console.error`, `console.warn`), ни ответа с ошибкой (`res.status(5xx)`, `sendStatus(5xx)`), ни вызова обработчика ошибки (`next(...)` или функции, в имени которой есть error, fail, reject, report, notify, alert, toast).
3. TypeScript: `.catch(() => {})`, `.catch(function () {})`, `.catch(noop)`.

### Когда не срабатывает

- В блоке есть комментарий, начинающийся с `ignore:` и содержащий причину.
- `InterruptedException` с `Thread.currentThread().interrupt()`.
- Перехвачен узкий тип исключения Java (не `Exception`, `Throwable`, `RuntimeException`, `Error`), и блок возвращает значение по умолчанию (`return 0;`).

### Серьёзность

MEDIUM. LOW, если перехвачен узкий тип исключения Java и в блоке есть комментарий без префикса `ignore:`.

### Сообщение и рекомендация

- Пустой блок: «Пустой блок catch: ошибка скрывается от вызывающего кода.»
- Блок без обработки: «Исключение перехватывается, но не логируется, не пробрасывается и не обрабатывается.»
- Рекомендация: «Логировать ошибку с контекстом и пробросить её либо преобразовать в осмысленный результат. Если игнорирование намеренное, оставить комментарий ignore: с причиной.»
- `.catch` в TypeScript: «Ошибка промиса подавляется пустым обработчиком .catch.» Рекомендация: «Логировать ошибку и сообщить пользователю либо пробросить её дальше.»

### Примеры

Номера строк считаются от первой строки фрагмента. Строка с замечанием помечена комментарием `⚠`.

**R1-1. Java, пустой catch (срабатывает)**

```java
void save(Order order) {
    try {
        orderService.save(order);
    } catch (Exception e) { // ⚠ REL-001
    }
}
```

Ожидаемо: REL-001, MEDIUM, строка 4.

**R1-2. Java, узкое исключение с комментарием (срабатывает, LOW)**

```java
void refresh() {
    try { cache.reload(); } catch (IOException e) { // ⚠ REL-001
        // кеш обновится при следующем запросе
    }
}
```

Ожидаемо: REL-001, LOW, строка 2.

**R1-3. TS-бэкенд, пустой .catch (срабатывает)**

```ts
api.save(order).catch(() => {}); // ⚠ REL-001
```

Ожидаемо: REL-001, MEDIUM, строка 1.

**R1-4. Java, логирование и проброс (не срабатывает)**

```java
void save(Order order) {
    try {
        orderService.save(order);
    } catch (Exception e) {
        log.error("Не удалось сохранить заказ {}", order.getId(), e);
        throw new IllegalStateException("Сохранение не удалось", e);
    }
}
```

Ожидаемо: замечаний нет.

**R1-5. Java, значение по умолчанию для NumberFormatException (не срабатывает)**

```java
int parse(String s) {
    try { return Integer.parseInt(s); } catch (NumberFormatException e) {
        return 0;
    }
}
```

Ожидаемо: замечаний нет.

**R1-6. Намеренное подавление с ignore: (граничный, не срабатывает)**

```java
void warmUp() {
    try { cache.preload(); } catch (Exception e) {
        // ignore: прогрев кеша необязателен
    }
}
```

Ожидаемо: замечаний нет.

## REL-002. Отсутствие валидации входных данных

**Статус: LLM-правило, выполняется после MVP.**

Правило проверяет, что данные из HTTP-запроса (`@RequestBody`, `@RequestParam`, `@PathVariable`, `req.body`, `req.query`, `req.params`) проверены на обязательность, длину, диапазон и формат до использования. Решение о том, проверено ли каждое поле по смыслу, принимает модель по контексту: DTO с аннотациями, `@Valid`, вызовы zod, Joi, express-validator, ручные проверки. Лексический анализатор надёжно этого сделать не может, поэтому в MVP правило не выполняется.

Как это видно пользователю:

- в каталоге правило есть, тип проверки «LLM», `available: false`;
- в настройках проверки правило показано, но выбрать его нельзя;
- в сводке отчёта правило попадает в `rules_not_run_llm` («Не проверялись: нужна LLM»).

Текст для карточки: «Проверка с помощью LLM. Появится после MVP: модель оценит, проверены ли все поля входных данных, которые используются в обработчике.»

## REL-003. Неосвобождённые ресурсы

**Платформы:** Java, TS-бэкенд.

### Условия срабатывания

1. Java: локальная переменная типа `Connection`, `Statement`, `PreparedStatement`, `ResultSet`, потоков ввода-вывода (`InputStream`, `FileInputStream`, `BufferedReader` и т.д.), `Reader`, `Writer`, `Scanner`, `Socket`, `ZipFile`, `RandomAccessFile`, `FileChannel` создаётся через `new` или фабрику (`getConnection`, `prepareStatement`, `createStatement`, `executeQuery`, `openStream`, `newInputStream`, `getInputStream` и др.) вне заголовка `try (...)`.
2. Переменная, объявленная через `var`, тоже проверяется, если её значение создаётся фабрикой из списка или через `new` одного из типов выше.
3. После создания нет `close()` в `finally`.
4. TS-бэкенд: `pool.connect()` без `client.release()` в `finally`; `fs.promises.open()` без `close()` в `finally`.

### Когда не срабатывает

- Ресурс создан в заголовке `try (...)` (try-with-resources).
- `close()` или `release()` вызывается в `finally`.
- Передача владения: ресурс возвращается из метода, присваивается полю или другой переменной, передаётся целиком в другой вызов.
- Ресурсом управляет контейнер: `JdbcTemplate`, `EntityManager`, `DataSource` не создаются вручную.

### Серьёзность, сообщение, рекомендация

MEDIUM.

- Java: «Ресурс `<тип>` создаётся вне try-with-resources и не закрывается в finally.» Рекомендация: «Использовать try-with-resources.»
- TS: «Клиент пула соединений не освобождается в finally.» или «Файл не закрывается в finally.» Рекомендация: «Освобождать ресурс в finally: client.release() или filehandle.close().»

### Примеры

**R3-1. Java, соединение без закрытия (срабатывает)**

```java
int countUsers() throws SQLException {
    Connection conn = dataSource.getConnection(); // ⚠ REL-003
    Statement st = conn.createStatement(); // ⚠ REL-003
    ResultSet rs = st.executeQuery("select count(*) from users"); // ⚠ REL-003
    rs.next();
    int count = rs.getInt(1);
    return count;
}
```

Ожидаемо: три замечания REL-003, MEDIUM, строки 2, 3 и 4.

**R3-2. Java, var (срабатывает)**

```java
void ping() throws Exception {
    var conn = dataSource.getConnection(); // ⚠ REL-003
    conn.prepareStatement("select 1").execute();
}
```

Ожидаемо: REL-003, MEDIUM, строка 2.

**R3-3. TS-бэкенд, клиент пула без release (срабатывает)**

```ts
async function load(id: string) {
  const client = await pool.connect(); // ⚠ REL-003
  const { rows } = await client.query("SELECT * FROM users WHERE id = $1", [id]);
  return rows[0];
}
```

Ожидаемо: REL-003, MEDIUM, строка 2.

**R3-4. Java, try-with-resources (не срабатывает)**

```java
List<String> names() throws SQLException {
    try (Connection conn = dataSource.getConnection();
         ResultSet rs = conn.createStatement().executeQuery("select name from users")) {
        return read(rs);
    }
}
```

Ожидаемо: замечаний нет.

**R3-5. TS-бэкенд, release в finally (не срабатывает)**

```ts
async function load(id: string) {
  const client = await pool.connect();
  try {
    return (await client.query("SELECT * FROM users WHERE id = $1", [id])).rows[0];
  } finally {
    client.release();
  }
}
```

Ожидаемо: замечаний нет.

**R3-6. Java, ресурс возвращается из метода (граничный, не срабатывает)**

```java
InputStream open(Path path) throws IOException {
    InputStream in = Files.newInputStream(path);
    return in;
}
```

Ожидаемо: замечаний нет: владение передаётся вызывающему коду.

## REL-004. Подписки и эффекты без очистки

**Платформы:** React, Angular.

### Условия срабатывания

1. React: в колбэке `useEffect` или `useLayoutEffect` есть `setInterval`, `addEventListener`, `new WebSocket`, `new EventSource`, `.subscribe(`, `.observe(`, и колбэк не возвращает функцию очистки с парной операцией (`clearInterval`, `removeEventListener`, `close`, `unsubscribe`, `disconnect` или `unobserve`).
2. Angular: в классе с `@Component` или `@Directive` вызывается `.subscribe(` на долгоживущем потоке: `interval(...)`, `timer(...)`, `fromEvent(...)`, `new Subject/BehaviorSubject/ReplaySubject`, `store.select(...)`, `valueChanges`, `router.events`, либо на поле, которому в этом файле присвоен такой поток (`tick$ = interval(1000)`).
3. Angular: в цепочке нет `takeUntil`, `takeUntilDestroyed`, `take(...)`, `first(...)`, и подписка не отменяется в `ngOnDestroy`.

### Когда не срабатывает

- React: эффект возвращает функцию очистки с парной операцией.
- React: эффект возвращает переменную (`return unsubscribe;`). Что в ней, анализатор не знает, поэтому замечания нет.
- Angular: подписка сохранена в поле (`this.sub = ...subscribe(...)`) или добавлена в `Subscription` (`this.subs.add(...)`), и в `ngOnDestroy` вызывается `unsubscribe()` у этого поля.
- Angular: HTTP-запросы (`this.http.get(...)`): они завершаются сами.
- Angular: сервисы (классы без `@Component`/`@Directive`).

### Серьёзность, сообщение, рекомендация

MEDIUM.

- React: «`<Таймер setInterval | Слушатель события | WebSocket | EventSource | Подписка | Наблюдатель>` в эффекте не отменяется при размонтировании компонента.» Рекомендация: «Вернуть из эффекта функцию очистки с `<clearInterval | removeEventListener | close | unsubscribe | disconnect>`.»
- Angular: «Подписка на долгоживущий поток не отменяется при уничтожении компонента.» Рекомендация: «Использовать takeUntilDestroyed(this.destroyRef), async-пайп или отписку в ngOnDestroy.»

### Примеры

**R4-1. React, setInterval без очистки (срабатывает)**

```tsx
export function Clock() {
  const [now, setNow] = useState(Date.now());
  useEffect(() => {
    setInterval(() => setNow(Date.now()), 1000); // ⚠ REL-004
  }, []);
  return <span>{new Date(now).toLocaleTimeString()}</span>;
}
```

Ожидаемо: REL-004, MEDIUM, строка 4.

**R4-2. Angular, interval в ngOnInit (срабатывает)**

```ts
@Component({ selector: "app-timer", template: "{{ counter }}" })
export class TimerComponent implements OnInit {
  counter = 0;
  ngOnInit(): void {
    interval(1000).subscribe((n) => (this.counter = n)); // ⚠ REL-004
  }
}
```

Ожидаемо: REL-004, MEDIUM, строка 5.

**R4-3. Angular, поле-поток и отписка не в ngOnDestroy (срабатывает)**

```ts
@Component({ selector: "app-feed", template: "" })
export class FeedComponent implements OnInit {
  private tick$ = interval(5000);
  private sub?: Subscription;
  ngOnInit(): void {
    this.sub = this.tick$.subscribe(() => this.reload()); // ⚠ REL-004
  }
  stop(): void {
    this.sub?.unsubscribe();
  }
}
```

Ожидаемо: REL-004, MEDIUM, строка 6. Отписка в методе `stop` не гарантирует отмену при уничтожении компонента.

**R4-4. React, очистка в эффекте (не срабатывает)**

```tsx
export function Clock() {
  const [now, setNow] = useState(Date.now());
  useEffect(() => {
    const id = setInterval(() => setNow(Date.now()), 1000);
    return () => clearInterval(id);
  }, []);
  return <span>{new Date(now).toLocaleTimeString()}</span>;
}
```

Ожидаемо: замечаний нет.

**R4-5. Angular, takeUntilDestroyed (не срабатывает)**

```ts
@Component({ selector: "app-timer", template: "{{ counter }}" })
export class TimerComponent implements OnInit {
  private destroyRef = inject(DestroyRef);
  counter = 0;
  ngOnInit(): void {
    interval(1000).pipe(takeUntilDestroyed(this.destroyRef)).subscribe((n) => (this.counter = n));
  }
}
```

Ожидаемо: замечаний нет.

**R4-6. Angular, Subscription.add и ngOnDestroy (не срабатывает)**

```ts
@Component({ selector: "app-form", template: "" })
export class FormComponent implements OnInit, OnDestroy {
  private subs = new Subscription();
  ngOnInit(): void {
    this.subs.add(this.form.valueChanges.subscribe((v) => this.save(v)));
  }
  ngOnDestroy(): void {
    this.subs.unsubscribe();
  }
}
```

Ожидаемо: замечаний нет.

**R4-7. Angular, HTTP-запрос (граничный, не срабатывает)**

```ts
@Component({ selector: "app-orders", template: "" })
export class OrdersComponent implements OnInit {
  ngOnInit(): void {
    this.http.get<Order[]>("/api/orders").subscribe((o) => (this.orders = o));
  }
}
```

Ожидаемо: замечаний нет.

## REL-005. Забытый await (floating promise)

**Платформы:** TS-бэкенд, React, Angular.

### Условия срабатывания

1. Отдельным оператором (не в выражении) вызывается:
   - функция или метод, объявленные `async` в этом же файле (в том числе `this.method()`);
   - `fetch(...)`;
   - `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`.
2. Вызов не ожидается через `await`, не возвращается, не присваивается, не помечен `void`, и в цепочке после него нет обработки ошибки.
3. Цепочка только из `.then(onFulfilled)` и `.finally(...)` ошибку не обрабатывает: замечание остаётся.
4. Отдельный случай: `array.forEach(async ...)`.

### Когда не срабатывает

- `await`, `return`, присваивание (`const p = save()`), передача аргументом (`Promise.all([save()])`).
- `void fireAndForget()`: явное намерение.
- В цепочке есть `.catch(...)` или `.then(onFulfilled, onRejected)`.
- Angular: `this.router.navigate(...)`, `navigateByUrl(...)`. Это методы из импортированного класса, анализатор их не проверяет.
- Промисы из функций, импортированных из других файлов: без информации о типах они не распознаются.

### Серьёзность, сообщение, рекомендация

MEDIUM.

- «Промис из `<имя>`() не ожидается: ошибка останется необработанной.»
- Для цепочки: «Цепочка `<имя>`().then(...) не обрабатывает ошибку и не ожидается: отказ промиса останется необработанным.»
- Для forEach: «forEach не ожидает асинхронные колбэки: ошибки и порядок теряются.» Рекомендация: «Использовать await Promise.all(items.map(...)) или цикл for...of с await.»
- Рекомендация для остальных: «Добавить await, вернуть промис или явно обработать ошибку через .catch; для явного «запустить и забыть» — void.»

### Примеры

**R5-1. TS-бэкенд, async-функция без await (срабатывает)**

```ts
async function audit(event: AuditEvent) {
  await db.insert("audit", event);
}
export async function deleteUser(id: string) {
  await users.remove(id);
  audit({ type: "user_deleted", id }); // ⚠ REL-005
}
```

Ожидаемо: REL-005, MEDIUM, строка 6.

**R5-2. React, then без catch (срабатывает)**

```tsx
export function Orders() {
  const [orders, setOrders] = useState<Order[]>([]);
  useEffect(() => {
    fetch("/api/orders").then((r) => r.json()).then(setOrders); // ⚠ REL-005
  }, []);
  return <OrderList orders={orders} />;
}
```

Ожидаемо: REL-005, MEDIUM, строка 4.

**R5-3. TS-бэкенд, forEach(async) (срабатывает)**

```ts
export async function saveAll(items: Item[]) {
  items.forEach(async (item) => { // ⚠ REL-005
    await repository.save(item);
  });
}
```

Ожидаемо: REL-005, MEDIUM, строка 2.

**R5-4. TS-бэкенд, Promise.all без await (срабатывает)**

```ts
export async function notifyAll(users: User[]) {
  Promise.all(users.map((u) => mailer.send(u.email))); // ⚠ REL-005
}
```

Ожидаемо: REL-005, MEDIUM, строка 2.

**R5-5. Ожидание, void и обработка ошибки (не срабатывает)**

```ts
async function audit(event: AuditEvent) {
  await db.insert("audit", event);
}
export async function deleteUser(id: string) {
  await audit({ type: "delete_requested", id });
  void audit({ type: "background", id });
  fetch("/api/ping").catch((e) => logger.warn("ping failed", e));
  return audit({ type: "user_deleted", id });
}
```

Ожидаемо: замечаний нет.

**R5-6. Angular, навигация роутера (граничный, не срабатывает)**

```ts
@Component({ selector: "app-login", template: "" })
export class LoginComponent {
  onLoggedIn(): void {
    this.router.navigate(["/projects"]);
  }
}
```

Ожидаемо: замечаний нет.

## REL-006. Небезопасное разыменование значения, которого может не быть

**Платформы:** Java, TS-бэкенд, React, Angular.

### Условия срабатывания

1. Java: `.get()`, `.getAsInt()`, `.getAsLong()`, `.getAsDouble()` сразу после вызова `find...(...)`, `max`, `min`, `average`, `reduce`, `Optional.ofNullable(...)`.
2. Java: `.get()` у переменной, объявленной в файле как `Optional`, `OptionalInt`, `OptionalLong`, `OptionalDouble`, если выше в методе нет `isPresent()` или `isEmpty()` у этой переменной.
3. TypeScript: оператор `!` сразу после `map.get(key)`, `find(...)`, `findLast(...)`, `querySelector(...)`, `getElementById(...)`, `getItem(...)`, `closest(...)`.

### Когда не срабатывает

- Java: `get()` после проверки `isPresent()` / `isEmpty()`; `get()` у `AtomicReference`, `ThreadLocal`, `Supplier`, `Map` и других не-Optional.
- TypeScript: точка входа React `createRoot(document.getElementById("root")!)`.
- TypeScript: объявление `@ViewChild(...) el!: ElementRef` (это не оператор `!`); сравнения `!=`, `!==`.
- TypeScript: значения типа `any` без вызова из списка (например, `req.body.x!`): это зона REL-002.

### Серьёзность, сообщение, рекомендация

MEDIUM.

- Java: «Optional.get() без проверки наличия значения.» Рекомендация: «Использовать orElseThrow с осмысленным исключением, orElse или ifPresent.»
- TypeScript: «Оператор ! отключает проверку на отсутствие значения из `<метод>`().» Рекомендация: «Проверить значение явно и вернуть осмысленную ошибку (например, ответ 4xx) вместо !.»

### Примеры

**R6-1. Java, findById().get() (срабатывает)**

```java
UserView view(Long id) {
    User user = userRepository.findById(id).get(); // ⚠ REL-006
    return UserView.of(user);
}
```

Ожидаемо: REL-006, MEDIUM, строка 2.

**R6-2. TS-бэкенд, Map.get с ! (срабатывает)**

```ts
app.get("/me", (req, res) => {
  const session = sessions.get(req.cookies.sid)!; // ⚠ REL-006
  res.json({ userId: session.userId });
});
```

Ожидаемо: REL-006, MEDIUM, строка 2.

**R6-3. Java, orElseThrow (не срабатывает)**

```java
UserView view(Long id) {
    User user = userRepository.findById(id)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    return UserView.of(user);
}
```

Ожидаемо: замечаний нет.

**R6-4. Java, проверка isPresent (не срабатывает)**

```java
class UserService {
    void touch(Long id) {
        Optional<User> user = userRepository.findById(id);
        if (user.isPresent()) {
            user.get().touch();
        }
    }
}
```

Ожидаемо: замечаний нет.

**R6-5. React, точка входа (граничный, не срабатывает)**

```tsx
createRoot(document.getElementById("root")!).render(<App />);
```

Ожидаемо: замечаний нет.

## REL-007. Сравнение строк через == (Java)

**Платформы:** Java.

### Условия срабатывания

1. Оператор `==` или `!=`, где хотя бы один операнд:
   - строковый литерал в двойных кавычках;
   - переменная, параметр или поле, объявленные в этом файле с типом `String`;
   - вызов метода этого файла с возвращаемым типом `String` (`role() == ADMIN`, `x == this.role()`).

### Когда не срабатывает

- Сравнение с `null`.
- `char`-литералы (`c == 'a'`), числа, значения enum.
- Строки из полей и методов других классов, если второй операнд не строковый литерал: их тип в файле не виден.

### Серьёзность, сообщение, рекомендация

MEDIUM. «Строки сравниваются оператором `<== | !=>`: сравниваются ссылки, а не содержимое.» Рекомендация: «Использовать .equals(): "ADMIN".equals(role) или Objects.equals(a, b).»

### Примеры

**R7-1. Параметр и литерал (срабатывает)**

```java
boolean isAdmin(String role) {
    return role == "ADMIN"; // ⚠ REL-007
}
```

Ожидаемо: REL-007, MEDIUM, строка 2.

**R7-2. Метод файла, возвращающий String (срабатывает)**

```java
class Access {
    private String currentRole() { return session.role(); }
    boolean canEdit(String required) {
        return currentRole() != required; // ⚠ REL-007
    }
}
```

Ожидаемо: REL-007, MEDIUM, строка 4.

**R7-3. equals и null (не срабатывает)**

```java
boolean isAdmin(String role) {
    return role != null && "ADMIN".equals(role);
}
```

Ожидаемо: замечаний нет.

**R7-4. enum и char (граничный, не срабатывает)**

```java
boolean check(Role role, char grade) {
    return role == Role.ADMIN || grade == 'A';
}
```

Ожидаемо: замечаний нет.

## Описания для каталога и карточек (для #51)

| Правило | Кратко | Когда срабатывает | Как исправить | Ограничения MVP |
|---|---|---|---|---|
| REL-001 | Исключение перехватывается и теряется | Пустой `catch`, `catch` без логирования, проброса или обработки, `.catch(() => {})` | Логировать с контекстом и пробросить или вернуть осмысленный результат; намеренное подавление пометить `// ignore: причина` | – |
| REL-002 | Входные данные запроса не проверяются | Проверка с помощью LLM | Ограничения в DTO (`@NotNull`, `@Size`), `@Valid`, схемы zod или Joi | Выполняется после MVP |
| REL-003 | Ресурс не закрывается на всех путях | Соединение, поток, файл созданы вне try-with-resources и не закрыты в `finally`; `pool.connect()` без `release()` | try-with-resources; `release()` или `close()` в `finally` | Передача ресурса в другой метод считается сменой владельца |
| REL-004 | Подписка или таймер живут дольше компонента | Таймер, слушатель, подписка в `useEffect` без очистки; Angular-подписка на бесконечный поток без отписки в `ngOnDestroy` | Функция очистки в эффекте; `takeUntilDestroyed`, async-пайп, отписка в `ngOnDestroy` | Нестандартная отписка (базовый класс) не распознаётся |
| REL-005 | Промис запущен, но не ожидается | Вызов async-функции этого файла, `fetch`, `Promise.all` без `await` и без `.catch`; `forEach(async ...)` | `await`, `return`, `.catch`; `void` для «запустить и забыть»; `for...of` или `Promise.all(map(...))` | Промисы из импортированных функций не находятся |
| REL-006 | Значение используется без проверки на отсутствие | `Optional.get()` без `isPresent()`; оператор `!` после `map.get`, `find`, `querySelector`, `getItem` | `orElseThrow`, `orElse`; явная проверка вместо `!` | TypeScript проверяется по списку вызовов, а не по типу |
| REL-007 | Строки сравниваются по ссылке | `==` или `!=` со строковым литералом или `String`-переменной этого файла | `.equals()` или `Objects.equals` | Типы из других файлов не видны |

Все правила, кроме REL-002, находятся в категории «Надёжность» настроек проверки, включены по умолчанию и отмечены как готовые к запуску.

## Для тестирования (#54)

- Примеры R1-1…R7-4 – готовые тест-кейсы с правилом, серьёзностью и строкой либо «замечаний нет». Все они проверены прогоном текущего анализатора. Для набора `dataset/` (Приложение А спецификации): с `⚠` – `pos_*`, без замечаний – `neg_*`, «граничный» – `edge_*`.
- Проверить подавление `reviewer-ignore: REL-00X причина` и что подавленное замечание скрыто в интерфейсе, но остаётся в `report.json` с `suppressed: true`.
- Проверить сквозной сценарий: PR с нарушениями → замечания надёжности в отчёте, фильтр по категории «Надёжность», счётчик в сводке, `report.json`.
- Проверить, что выключенное в настройках правило не выполняется и попадает в `rules_disabled`, а REL-002 – в `rules_not_run_llm`.
- Проверить каталог и карточки: тексты из таблицы выше, у REL-002 пометка «LLM, после MVP».

## Открытые вопросы

1. REL-001: `console.warn` сейчас считается логированием, хотя в спецификации назван только `console.error`. Оставить?
2. Исключать ли тестовые файлы из правил надёжности, как это предложено для производительности?

## Согласование

| Роль | Что проверить | Статус |
|---|---|---|
| Бэкенд (#53) | Описание совпадает с реализацией из PR #59 | ожидает |
| Фронтенд (#51) | Тексты каталога и карточек, статус REL-002 | ожидает |
| Тестирование (#54) | Примеры и ожидаемые результаты | ожидает |
