# laravel-api-types

An Artisan command that reads your Laravel API routes, their FormRequests, API Resources and PHP enums, and generates TypeScript types from them.

```bash
php artisan api-types:generate
php artisan api-types:generate --path=frontend/src/api --enum-style=const
php artisan api-types:generate --check   # for CI: fails if the generated types are out of date
```

## Requirements

- PHP 8.1+
- Laravel 10, 11, 12 or 13
- `nikic/php-parser` ^5.0 (installed automatically)

## Installation

```bash
composer require rippera/laravel-api-types --dev
php artisan vendor:publish --tag=api-types-config
```

With Sail: `./vendor/bin/sail composer require ...` and `./vendor/bin/sail artisan api-types:generate`.

### Without adding it to composer.json (cpx)

The package also ships a standalone `api-types` binary. It boots the Laravel project in the current directory and runs the generator, so you can use it through [cpx](https://github.com/imliam/cpx) without touching the project's `composer.json` / `composer.lock`:

```bash
cd my-laravel-app
cpx rippera/laravel-api-types                      # same as php artisan api-types:generate
cpx rippera/laravel-api-types --path=frontend/src/api --enum-style=const
cpx rippera/laravel-api-types --check
cpx rippera/laravel-api-types:^0.2 --project=../my-laravel-app
```

A global Composer install works the same way: `composer global require rippera/laravel-api-types`, then run `api-types` inside the project.

- The project is found by walking up from the current directory (or `--project=`) to the first folder with `artisan` and `bootstrap/app.php`. Relative paths such as `--path` are resolved from that folder, as with `php artisan`.
- The project's own `vendor/` must be installed. Its Laravel version is the one that runs. Only this package's classes and, if the project doesn't already have it, `nikic/php-parser` are loaded from the cpx installation.
- `vendor:publish` is not available in this mode. To change settings, copy [`config/api-types.php`](config/api-types.php) into the project's `config/` folder. It is picked up automatically, otherwise the defaults are used.
- If the package is also installed in the project, the project's copy is used.

## What it generates

| File           | Contents                                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------------- |
| `enums.ts`     | Every enum in `app/Enums` and every enum used via `Rule::enum()`                                                 |
| `requests.ts`  | One `interface` per FormRequest                                                                                  |
| `resources.ts` | Interfaces for API Resources and models, plus response wrappers (`ResourceResponse`, `PaginatedResponse`, ...)   |
| `endpoints.ts` | The `Endpoints` type (method / params / query / body / **response**), the `endpoints` const and a `url()` helper |
| `client.ts`    | `api()` — a typed `fetch` wrapper over the endpoints, plus `configureApi()` and `ApiError` (`'client' => false` to skip) |
| `index.ts`     | Re-exports everything                                                                                            |

## Using the generated client

`client.ts` exports `api()`, a typed `fetch` wrapper. Pass it a route name. The route params, query, body and response are all typed from your routes, FormRequests and Resources:

```ts
import { api, ApiError } from '@/types/api';

const user = await api('users.show', { params: { user: 5 } });          // ResourceResponse<UserResource>
const page = await api('users.index', { query: { search: 'gio' } });    // PaginatedResponse<UserResource>
await api('users.store', { body: { name: 'Gio', email: 'g@x.ge' } });   // body: StoreUserRequest
await api('users.update', { params: { user: 5 }, body: { name: 'X' }, method: 'PATCH' });
await api('users.avatar', { params: { user: 5 }, body: { avatar: file } }); // File → multipart FormData

api('users.show');                            // ✗ missing params.user
api('users.store', { body: { name: 'G' } });  // ✗ email is required
```

- Bodies are sent as JSON. A body that contains a `File` / `Blob` is sent as `FormData` in Laravel's bracket notation (`items[0][id]`, booleans as `1` / `0`). For PUT / PATCH / DELETE the method is spoofed as `POST` + `_method`, as PHP requires.
- Query objects use the same notation: `{ filter: { status: ['a', 'b'] } }` → `filter[status][0]=a&filter[status][1]=b`.
- Every non-2xx response throws an `ApiError` with `status`, `data` (the parsed body) and `response`. `204` and empty responses resolve to `undefined`.
- If an `XSRF-TOKEN` cookie exists, it is sent back as `X-XSRF-TOKEN` (Sanctum SPA auth).

```ts
try {
  await api('users.store', { body: form });
} catch (e) {
  if (e instanceof ApiError && e.isValidationError()) {
    e.data.errors.email; // string[] — Laravel's 422 error bag
  }
}
```

Configure the client once, at app start:

```ts
import { configureApi } from '@/types/api';

configureApi({
  baseUrl: import.meta.env.VITE_API_URL,  // default ''
  init: { credentials: 'include' },       // default 'same-origin'
  xsrf: true,                             // default true
  fetch: myFetch,                         // e.g. for SSR or tests
});
```

### Headers: token, locale and the rest

`headers` can be an object or a function. The function runs before **every** request, so a token or locale that changes later is picked up without calling `configureApi()` again. It may also be async:

```ts
configureApi({
  headers: () => ({
    Authorization: auth.token ? `Bearer ${auth.token}` : undefined, // null / undefined → not sent
    'Accept-Language': i18n.locale,
    'X-Timezone': Intl.DateTimeFormat().resolvedOptions().timeZone,
  }),
});

configureApi({ headers: async () => ({ Authorization: `Bearer ${await getToken()}` }) });
```

Headers are merged in this order, and each layer overrides the one before it. Names are case-insensitive:

1. Built-in: `Accept: application/json`, `X-Requested-With: XMLHttpRequest`
2. `configureApi({ headers })`
3. The per-request `headers` option

A `null` / `undefined` value removes the header, including a built-in one:

```ts
await api('public.stats', { headers: { Authorization: null, 'Accept-Language': 'en' } });
```

Laravel does not read `Accept-Language` by itself. Add a middleware that sets the locale from it:

```php
// app/Http/Middleware/SetLocale.php
public function handle(Request $request, Closure $next)
{
    app()->setLocale($request->getPreferredLanguage(['ka', 'en']) ?? config('app.locale'));

    return $next($request);
}

// bootstrap/app.php (Laravel 11+)
->withMiddleware(fn (Middleware $middleware) => $middleware->api(append: [SetLocale::class]))
```

### Handling errors globally

`onError` receives every `ApiError` before it is thrown. Use it to log out on 401, show a toast, report to Sentry, and so on. The error is still thrown afterwards. If the hook throws its own error, that error replaces the original.

```ts
configureApi({
  onError: (error, { name, method, url }) => {
    if (error.status === 401) auth.logout();
  },
});
```

Network failures (when `fetch` itself rejects) are not `ApiError`s. They reach your code unchanged.

### Per request

Each call can also pass `headers`, `signal` and `init`. `signal` works with TanStack Query: `queryFn: ({ signal }) => api('users.index', { signal })`.

### Building URLs

`url()` builds a URL without making a request, for links, downloads or redirects. The third argument is the query, typed and serialized the same way as `api()`'s `query`:

```ts
import { url, queryString } from '@/types/api';

url('users.show', { user: 5 });                          // '/api/users/5'
url('users.show', { user: 5 }, { tab: 'posts' });        // '/api/users/5?tab=posts'
url('users.index', {}, { filter: { status: ['a', 'b'] } });
// '/api/users?filter[status][0]=a&filter[status][1]=b' (brackets percent-encoded)

queryString({ page: 2, active: true });                  // 'page=2&active=1'
```

Pass `{}` (or `undefined`) as the params of a route that has none. `url()` returns a path only and does not add `baseUrl`. Prepend it yourself if the API runs on a different domain.

### Writing your own wrapper

If you'd rather use axios or ky, turn the client off (`'client' => false`) and build your own wrapper on the exported types:

```ts
import { url, endpoints, type EndpointName, type EndpointParams,
         type EndpointBody, type EndpointResponse } from '@/types/api';

export async function request<N extends EndpointName>(
  name: N,
  opts: { params?: EndpointParams<N>; body?: EndpointBody<N> } = {},
): Promise<EndpointResponse<N>> {
  const res = await fetch((url as any)(name, opts.params), {
    method: endpoints[name].methods[0],
    headers: { 'Content-Type': 'application/json', Accept: 'application/json' },
    body: opts.body ? JSON.stringify(opts.body) : undefined,
  });
  return res.json();
}
```

## How it works

1. `RouteCollector` iterates over `Route::getRoutes()`, filters routes by prefix and name, and collects HTTP methods and `{param}` / `{param?}` parameters.
2. It inspects the controller method via Reflection to find a FormRequest-typed parameter.
3. `RulesExtractor` instantiates the FormRequest without the container (so validation doesn't run) and calls `rules()`.
4. `TypeMapper` turns the rules into TypeScript types (`required` → required property, `nullable` → `| null`, `items.*.id` → `Array<{ id: number }>`, `Rule::enum` → enum, `in:` → literal union).
5. `TypeScriptWriter` writes the files.

## Response types

What an action returns is determined in this order:

1. An `#[ApiResponse(...)]` attribute on the controller method
2. The native return type: `): UserResource`, `): PostCollection`, `): User`
3. The method body: `UserResource::collection(...)`, `UserResource::make(...)`, `new UserResource(...)`, `return $user` (a type-hinted model), `noContent()`
   - `->paginate()` / `->simplePaginate()` / `->cursorPaginate()` → the matching paginated wrapper

The shape of a resource is inferred by statically analysing its `toArray()` method (using nikic/php-parser):

- `$this->id` → type taken from the DB schema and `$casts` (enum cast → TS enum, nullable column → `| null`)
- `XResource::collection($this->whenLoaded('x'))` → `x?: XResource[]`
- `$this->when(...)`, `whenLoaded`, `whenCounted`, `mergeWhen` → optional properties
- `parent::toArray($request)` or no `toArray()` at all → all model attributes (excluding `$hidden`, including `$appends`)
- The model is resolved from a `@mixin \App\Models\User` docblock, or by convention (`UserResource` → `App\Models\User`)

Anything that can't be inferred becomes `unknown`. You can fix such properties by hand:

```php
#[TsProperty('settings', 'Record<string, boolean>')]
class UserResource extends JsonResource { ... }

#[ApiResponse(UserResource::class, paginated: true)]
public function index() { ... }

#[ApiResponse('{ ok: boolean; message: string }')]
public function ping() { ... }
```

> Reading column types requires a database connection (`Schema::getColumns`). Without one, only `$casts` are used.

## Limitations / roadmap

- Inline `$request->validate([...])` calls in controllers are not read — only FormRequests.
- A `rules()` method that uses `$this->route('user')->id` may fail without route model binding — the command prints a warning and leaves that type empty.
- Hand-built arrays in `response()->json([...])` are not analysed — use `#[ApiResponse('...')]` instead.
- Types of `Attribute::make(get: ...)` accessors are not read (only `getXAttribute(): string`).
- A resource's `with()` / `additional()` meta fields are not included.

## License

MIT
