# Framework Best Practices

## React / Next.js

### Core Rules
- Server Components by default, Client Components (`'use client'`) only when needed (hooks, events, browser APIs)
- App Router with file-based routing and layouts
- Server Actions for mutations
- `next/image` for automatic image optimization
- `next/link` for client-side navigation

### Performance (40+ Rules Summary)
- Avoid unnecessary `'use client'` — push interactivity to leaf components
- Memoize expensive computations with `useMemo`, callbacks with `useCallback`
- Use `React.lazy()` and `Suspense` for code splitting
- Avoid prop drilling — use composition or context
- Key arrays properly (never use index as key for dynamic lists)
- Debounce search inputs, throttle scroll handlers
- Use `loading.tsx` and `error.tsx` for streaming

### Patterns
```tsx
// Server Component (default)
async function UserList() {
  const users = await db.users.findMany();
  return <ul>{users.map(u => <UserCard key={u.id} user={u} />)}</ul>;
}

// Client Component (interactive)
'use client';
function SearchInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('');
  const debouncedSearch = useMemo(() => debounce(onSearch, 300), [onSearch]);
  return <input value={query} onChange={e => { setQuery(e.target.value); debouncedSearch(e.target.value); }} />;
}

// Server Action
async function createUser(formData: FormData) {
  'use server';
  const name = formData.get('name') as string;
  await db.users.create({ data: { name } });
  revalidatePath('/users');
}
```

### Anti-Patterns
- `useEffect` for data fetching (use Server Components or React Query)
- State for derived data (compute inline or useMemo)
- Putting everything in `'use client'`
- Giant components (split into smaller, focused components)

---

## FastAPI

### Core Rules
- `Depends()` for dependency injection
- Pydantic models for request/response validation
- Async handlers for I/O-bound operations
- Automatic OpenAPI documentation
- Background tasks for non-blocking operations

### Patterns
```python
# Dependency injection
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with async_session() as session:
        yield session

@router.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int, db: AsyncSession = Depends(get_db)):
    user = await db.get(User, user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

# Pydantic model with validation
class CreateUserRequest(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    email: EmailStr

    model_config = ConfigDict(str_strip_whitespace=True)

# Error handling middleware
@app.exception_handler(DomainError)
async def domain_error_handler(request: Request, exc: DomainError):
    return JSONResponse(status_code=exc.status_code, content={"detail": exc.message})
```

---

## Express.js

### Core Rules
- Middleware chain: auth → validation → handler → error
- Router modules for route organization
- Error middleware last (4 params: err, req, res, next)
- Use `express-async-errors` or wrap async handlers

### Patterns
```javascript
// Router module
const router = express.Router();
router.use(authenticate);
router.get('/:id', validate(getSchema), getUser);
router.post('/', validate(createSchema), createUser);

// Error middleware (must be last)
app.use((err, req, res, next) => {
  logger.error(err);
  res.status(err.status || 500).json({ error: err.message });
});
```

---

## NestJS

### Core Rules
- Module architecture with clear boundaries
- Dependency injection via decorators (`@Injectable`)
- Guards for authentication, Pipes for validation
- Interceptors for cross-cutting concerns
- DTOs with class-validator for validation

### Patterns
```typescript
@Module({
  imports: [DatabaseModule],
  controllers: [UserController],
  providers: [UserService, UserRepository],
  exports: [UserService],
})
export class UserModule {}

@Injectable()
export class UserService {
  constructor(private readonly userRepo: UserRepository) {}

  async findOne(id: string): Promise<User> {
    const user = await this.userRepo.findById(id);
    if (!user) throw new NotFoundException(`User ${id} not found`);
    return user;
  }
}
```

---

## Spring Boot

### Core Rules
- Layered architecture: Controller → Service → Repository
- `@ControllerAdvice` for global exception handling
- Constructor injection (not field injection)
- Bean validation with `@Valid`
- Profiles for environment-specific config

### Patterns
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(@PathVariable Long id) {
        return ResponseEntity.ok(userService.findById(id));
    }
}

@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(NotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(NotFoundException ex) {
        return ResponseEntity.status(404).body(new ErrorResponse(ex.getMessage()));
    }
}
```

---

## Vue.js

### Core Rules
- Composition API with `<script setup>`
- Composables for reusable logic (prefix with `use`)
- `ref` for primitives, `reactive` for objects
- `computed` for derived state
- `watch` / `watchEffect` for side effects

### Patterns
```vue
<script setup lang="ts">
import { ref, computed } from 'vue';
import { useUsers } from '@/composables/useUsers';

const { users, loading, fetchUsers } = useUsers();
const searchQuery = ref('');
const filteredUsers = computed(() =>
  users.value.filter(u => u.name.includes(searchQuery.value))
);

onMounted(() => fetchUsers());
</script>
```

---

## Svelte

### Core Rules
- Reactive declarations with `$:` (Svelte 4) or `$state` (Svelte 5)
- Stores for shared state
- SvelteKit for routing and SSR
- Component composition over inheritance

---

## Supabase

### Core Rules
- Row Level Security (RLS) policies on all tables
- Use PostgreSQL functions for complex operations
- Real-time subscriptions for live data
- Edge functions for serverless logic
- Never expose service_role key to client

### Patterns
```sql
-- RLS policy
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can read own posts"
  ON posts FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own posts"
  ON posts FOR INSERT
  WITH CHECK (auth.uid() = user_id);
```
