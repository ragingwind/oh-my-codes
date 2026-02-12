# Language Best Practices

## TypeScript

### Core Rules
- Strict mode always enabled (`"strict": true` in tsconfig)
- `import type` for type-only imports, `export type` for type-only exports
- Explicit return types on public functions, inferred for private
- `const` over `let`, never `var`
- `unknown` with type guards over `any`
- Prefer `satisfies` for type checking without widening

### Patterns
```typescript
// Discriminated unions over type assertions
type Result<T> = { ok: true; value: T } | { ok: false; error: Error };

// Exhaustive switch with never
function handle(action: Action): void {
  switch (action.type) {
    case 'create': return handleCreate(action);
    case 'delete': return handleDelete(action);
    default: const _: never = action; // compile error if cases missed
  }
}

// Branded types for type safety
type UserId = string & { readonly __brand: 'UserId' };
```

### Anti-Patterns
- `as any` — use `unknown` + type guard
- `!` non-null assertion — handle null case explicitly
- `enum` — use `as const` objects or union types
- Barrel files (`index.ts` re-exports) — cause circular deps and tree-shaking issues

### Verify
```bash
npx tsc --noEmit && npx eslint .
```

---

## Python

### Core Rules
- PEP 8 formatting (use ruff or black)
- Type hints on all public functions (PEP 484)
- `@dataclass` or `pydantic.BaseModel` for data containers
- Specific exceptions over bare `except`
- Context managers (`with`) for resource management
- List comprehensions over `map`/`filter` for simple transforms

### Patterns
```python
# Dataclass with validation
@dataclass(frozen=True)
class Config:
    host: str
    port: int = 8080

    def __post_init__(self):
        if self.port < 0 or self.port > 65535:
            raise ValueError(f"Invalid port: {self.port}")

# Protocol for structural typing
class Repository(Protocol):
    def get(self, id: str) -> Model | None: ...
    def save(self, model: Model) -> None: ...

# Context manager pattern
@contextmanager
def database_transaction(conn):
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
```

### Anti-Patterns
- Mutable default arguments (`def f(items=[])`)
- Bare `except:` — always catch specific exceptions
- Global state — use dependency injection
- `type: ignore` without justification

### Verify
```bash
ruff check . && mypy .
```

---

## Go

### Core Rules
- Follow Effective Go and Go Code Review Comments
- Check every error — no `_` for error returns (except proven-safe cases)
- Small interfaces (1-3 methods), implicit satisfaction
- `defer` for cleanup, no `panic` for control flow
- Context propagation for cancellation and deadlines
- Table-driven tests

### Patterns
```go
// Error wrapping with context
if err := doSomething(); err != nil {
    return fmt.Errorf("doing something: %w", err)
}

// Functional options
type Option func(*Server)

func WithPort(port int) Option {
    return func(s *Server) { s.port = port }
}

func NewServer(opts ...Option) *Server {
    s := &Server{port: 8080}
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// Graceful shutdown
ctx, cancel := signal.NotifyContext(context.Background(), os.Interrupt)
defer cancel()
```

### Anti-Patterns
- `init()` functions with side effects
- Package-level mutable state
- Overly broad interfaces
- Panic in library code

### Verify
```bash
golangci-lint run
```

---

## Rust

### Core Rules
- Ownership and borrowing — understand move semantics
- `Result<T, E>` and `Option<T>` — no `unwrap()` in production
- Zero-cost abstractions — iterators over manual loops
- Proper lifetime annotations when compiler can't infer
- `clippy` for idiomatic patterns

### Patterns
```rust
// Error type with thiserror
#[derive(Debug, thiserror::Error)]
enum AppError {
    #[error("not found: {0}")]
    NotFound(String),
    #[error("database error")]
    Database(#[from] sqlx::Error),
}

// Builder pattern
struct ServerBuilder {
    port: u16,
    host: String,
}

impl ServerBuilder {
    fn new() -> Self { Self { port: 8080, host: "localhost".into() } }
    fn port(mut self, port: u16) -> Self { self.port = port; self }
    fn build(self) -> Server { Server { port: self.port, host: self.host } }
}

// Iterator chains
let total: u64 = items.iter()
    .filter(|item| item.is_active())
    .map(|item| item.value())
    .sum();
```

### Anti-Patterns
- `unwrap()` / `expect()` in production code
- `clone()` to avoid borrow checker — understand lifetimes instead
- `unsafe` without documented invariants
- Overly complex lifetime annotations — simplify the API

### Verify
```bash
cargo clippy -- -D warnings && cargo test
```

---

## Kotlin

### Core Rules
- Null safety: `?` types, `?.let {}`, `?:` elvis operator
- Data classes for value types
- Extension functions for clean APIs
- Coroutines for async (not callbacks)
- `when` expressions over if/else chains
- Scope functions: `let`, `run`, `with`, `apply`, `also`

### Patterns
```kotlin
// Sealed class hierarchy
sealed class Result<out T> {
    data class Success<T>(val value: T) : Result<T>()
    data class Failure(val error: Throwable) : Result<Nothing>()
}

// Extension function
fun String.toSlug(): String = this
    .lowercase()
    .replace(Regex("[^a-z0-9]+"), "-")
    .trim('-')

// Coroutine with structured concurrency
suspend fun fetchAll(): List<Item> = coroutineScope {
    val items = async { api.getItems() }
    val metadata = async { api.getMetadata() }
    merge(items.await(), metadata.await())
}
```

### Verify
```bash
./gradlew ktlintCheck
```

---

## Java 21

### Core Rules
- Records for immutable data carriers
- Pattern matching with `instanceof` and `switch`
- Sealed classes for closed hierarchies
- `var` for local type inference
- Virtual threads for concurrent I/O
- `Optional<T>` for nullable returns (never for fields/parameters)

### Patterns
```java
// Record with validation
record User(String name, String email) {
    User {
        Objects.requireNonNull(name);
        Objects.requireNonNull(email);
    }
}

// Pattern matching switch
String describe(Shape shape) {
    return switch (shape) {
        case Circle c -> "Circle with radius " + c.radius();
        case Rectangle r -> "Rectangle %dx%d".formatted(r.width(), r.height());
        case null -> "No shape";
    };
}

// Virtual threads
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    var futures = tasks.stream()
        .map(task -> executor.submit(task::execute))
        .toList();
    futures.forEach(f -> f.get());
}
```

### Verify
```bash
./gradlew checkstyleMain
```
