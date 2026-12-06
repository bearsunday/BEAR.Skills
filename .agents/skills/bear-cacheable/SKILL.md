---
user-invocable: true
name: bear-cacheable
description: Read an existing BEAR.Sunday application and propose where #[Cacheable], #[CacheableResponse], #[DonutCache], #[DependsOn], #[Refresh] and #[Purge] belong, with the evidence for each proposal and the write path that must invalidate it. Read-only; reports the resources it declines, every cacheable resource that has no paired invalidation, and every handwritten invalidation a declaration should replace. Use when user says "add cache", "キャッシュを設定", "Cacheable", "which resources should be cached", "キャッシュ戦略", "optimize caching", or asks to apply cache attributes to a project.
---

# Cache attributes for an existing project

Getting the attributes wrong is silent in both directions. A `#[Cacheable]` resource whose writes
carry no invalidation serves stale content until its TTL; a resource with no attribute just costs
origin work. Neither fails a test. So this skill does not grep for missing attributes and add them -
it reads the write paths and the read paths together, and proposes only what the code gives evidence
for. It runs read-only: the output is a proposal, applying it is a separate step, and the proof that
the pairing works is the log (`bear-cache-gate`), not an assertion here.

## What the library does, verified in `bear/query-repository` 1.x

Every proposal below rests on these. Do not propose anything that contradicts them.

| Fact | Consequence for a proposal |
|---|---|
| `#[Cacheable]` is class-level (`TARGET_CLASS`); `#[DonutCache]`/`#[CacheableResponse]` allow class or method | Put `#[Cacheable]` on the class, never on `onGet` |
| `#[Cacheable]` and `#[CacheableResponse]` are exclusive: the first is woven by `CacheInterceptor` (TTL / tag), the second by the donut interceptors (event-driven) | Never propose both on one class |
| On a `#[Cacheable]` class, `onPost`/`onPut`/`onPatch`/`onDelete` are all intercepted by `CommandInterceptor`: it purges the resource's own URI, every `#[Purge]`/`#[Refresh]` URI, and each `#[Link(rel: 'collection')]` on `onGet()` (deduplicated), then rebuilds the resource's own URI (for stored resources) and GETs each `#[Refresh]` URI, inside the write's request (`onPost` included since bear/query-repository#214) | Do not propose `#[Purge]` for the resource's own URI on its own writes — it is automatic (deduplicated before rebuild). A row resource with `#[Link(rel: 'collection', href: ...)]` on `onGet()` also purges its collection automatically on writes. Each `#[Refresh]` costs the writer a GET; with Ray.AuraSqlModule replication the connection is chosen by the HTTP method, so that GET reads the master |
| `CommandInterceptor` matches the write's own URI query against `onGet()`'s required parameters (`MatchQuery`, excluding `#[ResourceParam]` parameters). On a stored resource, `PUT`/`PATCH`/`DELETE` missing a required `onGet()` parameter throw `UnmatchedQuery`; `POST` logs `cache_error` and skips its own key while still purging its `#[Purge]`/`#[Refresh]` targets | Before proposing `#[Cacheable]` on a class whose `PUT`/`PATCH`/`DELETE` doesn't share `onGet()`'s required parameters, check the signature — a mismatch crashes that write. A create `POST` to a collection URI won't crash, though it still needs explicit `#[Purge]`/`#[Refresh]` (or `#[Link(rel: 'collection')]`) to invalidate the collection |
| `#[Refresh]`/`#[Purge]` are method-level and repeatable; `uri` is required and takes `{param}` templates bound from the response body merged with the URI query, body taking precedence (`RefreshAnnotatedCommand::declared()`). A template missing a required `onGet()` parameter fails fast with `TemplateLacksRequiredParameter`; exploded query variables (`{?id*}`, `?id={ids*}`) expand to one URI per element | The target URI can be spelled from a field the writer's response body carries, not only from its own method parameters, and list-valued body fields can fan out with exploded templates |
| A `final` resource class cannot be woven (Ray.Aop subclasses it); its attributes are inert and the log shows no `cache_miss` at all | `final` + any cache attribute is a finding, not a proposal |
| An embedded child (`#[Embed]`) that ran and returned a body, or carries a `#[DependsOn]`, what its `#[ResourceParam]` reads, an `ETag` or a `Surrogate-Key`, passes its own URI tags and those into the parent (`Dependencies`). The test is the same for a `#[Cacheable]` parent and a donut page, which also merges its holes' tags | A purge of the child's URI reaches the parent. A write that changes what the child reads but purges nothing the child carries leaves both stale: declare what the child reads with `#[DependsOn]` on its `onGet()`, or render it as a hole. A child that changes only with time is frozen instead (next rows) |
| `#[DependsOn(uri: ..., key: ...)]` is method-level, on `onGet()` only, and tags the stored entry with each URI it expands to. `key` names the top-level body key that holds the rows - array or object rows, in a list or a `Traversable` such as a `Generator`; without `key` the body itself is read, a list as rows and anything else as one row. Each variable is read from the row, then the body's top level, then the `onGet()` arguments rebuilt from the request query and the defaults; a parameter `#[ResourceParam]` binds is not read back. No row able to expand it throws `DependsOnNotExpandable`; an empty list adds no tag (`DependsOnExpansion`) | A read inside `onGet` (a query, a row list, a `resource->get()` in a service it calls) is declared with `#[DependsOn]`, not with a handwritten `Surrogate-Key`, `fromAssoc()` or `invalidateTags()` |
| A set with no URI of its own that several resources read (the latest articles) can be named by an empty resource class with no methods - a virtual resource: its readers declare `#[DependsOn]` on it, and every write to that kind of item declares `#[Purge]` on it. A paginated list does not need one: when `page` has a default, purging the list's own URI reaches every page through its group tag (`BaseUriTag`) | Prefer a virtual resource over a shared string key such as `latest_article`: the dependency becomes a declaration that qr-graph draws, and qr-graph warns on a `#[DependsOn]` URI that names no resource. A misspelled `#[Purge]` URI is not warned about; it shows only as a purge line that reaches nothing in `impact`/`snapshot` |
| A `#[Cacheable]` resource, and a class-level `#[CacheableResponse]` page with its holes, is stored with what it embeds and what `#[ResourceParam]` reads as they were when stored, and serves that until a dependency is invalidated or it expires. A `#[DonutCache]` page runs its holes on every request; its own template is kept the same way | Freezing a value that is the same for everyone but not cached (a random pick, an external API, an expensive aggregate) is legitimate, but no write invalidates it: freeze it only in a `#[Cacheable]` resource and state a freshness budget with `expirySecond` - `#[CacheableResponse]` and `#[DonutCache]` take no TTL argument, so on those pages such a value goes in a `#[DonutCache]` hole. A per-user value is never frozen: it belongs in a `#[DonutCache]` hole or an uncached page |
| A stored entry is rebuilt at any time - after a deploy, an eviction or its expiry - from what its sources hold then | The cache is not storage. A value that must be kept (a record, the day's highest temperature) is saved by a write |
| `expiry` presets: `short` 60 s, `medium` 3600 s, `long` 86400 s, `never` 31 536 000 s (an app may rebind `Expiry`). `expirySecond` overrides. `expiryAt` names a body field holding a timestamp; a timestamp already in the past is not stored and answers `Cache-Control: no-store` (`put_skipped{expired}`). Default `expiry: 'never'` and class-level `#[CacheableResponse]` send `Cache-Control: max-age=0` to browsers while CDN follows `s-maxage`. Combining any cache attribute with `private` or `no-store` (`#[NoHttpCache]`, `#[HttpCache(isPrivate: true)]`, `#[HttpCache(noStore: true)]`) throws `UnstorableDeclaration` | `never` still expires after a year; "until invalidation" is a tag story, not a TTL story. Never combine a cache attribute with `#[NoHttpCache]` or `private`/`no-store` `#[HttpCache]` |
| `type: 'view'` stores the rendered representation; `value` stores the body only | `view` needs a renderer bound for the resource and a representation that is the same for every client |
| The pool is `NullAdapter` unless the app's context binds a storage module; recording is off unless a log module is installed | Nothing in this skill proves behaviour — verification needs a real store (see Storage backend below) and the log |

## Procedure

### 1. Inventory the read side

For every class under `src/Resource` that extends `ResourceObject` and has `onGet`, record:

- attributes already present (`Cacheable`, `CacheableResponse`, `DonutCache`, `HttpCache`, `Embed`, and `DependsOn` or `Link(rel: 'collection')` on `onGet`), and whether the class is `final`
- what `onGet` reads besides its parameters: injected services and what they touch, and the resources `#[ResourceParam]` reads. Flag what differs per user (session, authenticated user, cookies/headers, A/B assignment, feature flags evaluated per user) and what changes with time for everyone (`time()`/`Clock`, random, an external API)
- embedded children and whether each carries a tag (returns a body, declares `#[DependsOn]`, or reads through `#[ResourceParam]`)
- whether a template exists for the resource (`var/templates/**/<Name>.*`) - the precondition for `type: 'view'`
- whether the body carries its own expiry (a field like `expires_at`, `valid_until`)

### 2. Inventory the write side

For every `onPost`/`onPut`/`onPatch`/`onDelete` in the project, record what data it changes - the tables, the aggregate, the entity - and any `#[Refresh]`/`#[Purge]` it already carries with the resolved target URI. Then invert it: for each read resource, which write methods change the data its body comes from. This map is the evidence for every pairing below; a proposal without a row here is a guess.

### 3. Decide, per read resource

| Decision | Evidence that decides it |
|---|---|
| Cacheable at all | Per user: `onGet` reads nothing that differs per user, directly or through what it embeds and what `#[ResourceParam]` reads. One per-user read anywhere in the body → decline, or propose `#[DonutCache]` with that part as the hole. Same for everyone but changing with time and not invalidated by a write (a random pick, an external API, `time()`) → freeze it in a `#[Cacheable]` resource with an `expirySecond` freshness budget and say so in the proposal. The budget bounds the age of the parent's entry only: a cached child it embeds may already be old when the parent stores it, so count that age in the budget or give the child an `expirySecond` no longer than the budget. A `#[Cacheable]` parent stores the child inside its own entry, so the child cannot be a hole there. On a rendered page, which takes no TTL argument, make the page `#[DonutCache]` with the value as a hole: holes run on every request. Data a write changes → pair it with tags (the dependency-shape row), not a TTL |
| `#[Cacheable]` vs `#[CacheableResponse]` vs `#[DonutCache]` | Same body for every client and no per-user part, kept as value/rendered state through `CacheInterceptor` → `#[Cacheable]`. A whole rendered page invalidated only by its writes, served through the donut interceptors → `#[CacheableResponse]`. Page shared by everyone with a per-user part → `#[DonutCache]` with that part as the hole. A resource another one embeds and reads as a value (a JSON page, or a parent reading its fields) → `#[Cacheable]`: a `#[CacheableResponse]` resource served from the cache has no `body`, so a JSON page embedding it renders that part as `null` |
| `type` | `view` only when a template exists and the rendered form is what every client receives; otherwise `value` |
| `expiry` / `expirySecond` / `expiryAt` (`#[Cacheable]` only) | Every value in the body is announced by a write path → tags do the work; propose no TTL argument (default `never`, browser `max-age=0`) or a long floor, and say which. The body also freezes a value that changes only with time (the cacheable-at-all row), or no write path exists but a known staleness budget does → `expirySecond: N` with the budget stated, even when other parts are tagged. Body carries its own deadline → `expiryAt: '<field>'` (already-past timestamps are not stored and return `no-store`) |
| `#[Refresh]` vs `#[Purge]` on each paired write | The target is one URI the writer can spell, the next read must be warm (the writer reads it back, a hot page), and rebuilding it is cheap → `#[Refresh]`. A broad target (a list, a virtual resource, many pages), a bust that is enough, or a re-read that would be wasted (the entity may be gone) → `#[Purge]` |
| Target URI | The read resource whose body the write changes, spelled with the writer's response body or its own URI query (body wins - `RefreshAnnotatedCommand::declared()`). If neither carries the parameter the target needs (a delete that only knows its own id, a list keyed by something else) → report: invalidation is not spellable from here |
| Dependency shape | Parent composes the children it depends on via `#[Embed]`, and each carries a tag (see the facts table) → nothing to add. `onGet` reads data itself → `#[DependsOn]` on `onGet()`, with `key` naming the body key that holds the rows. Row tags reach only the rows already in the list: an empty list carries none, and an insert names a row no list holds yet, so a list also depends on a list-level URI that every write that can add a row to it purges - an insert, and an update that moves a row into the list (a draft published). That URI is the list's own, purged by `#[Link(rel: 'collection', href: ...)]` on the row resource's `onGet()`, or a virtual resource. Every row adds a tag (about 24 KB for 1,000 rows, beyond Fastly's 16,384-byte header limit), so a long list depends on the list-level URI alone. Never a shared string key such as `latest_*`, or `invalidateTags()` in a write |

### 4. Pair every cacheable with its invalidation

This is the check the issue exists for. For every `#[Cacheable]`/`#[CacheableResponse]` you propose or that already exists:

- list the write methods from step 2 that change its data
- for each, state whether invalidation already reaches this resource (same-URI automatic on `onPost`/`onPut`/`onPatch`/`onDelete` of the same class; explicit `#[Refresh]`/`#[Purge]` elsewhere, reaching it directly or through a `#[DependsOn]` it or a child declares; a `#[Link(rel: 'collection')]` on the written row; embed propagation from a child that is itself invalidated)
- a write that changes the data and reaches nothing is the finding: **unpaired cacheable**. Report it as such even when the resource already carries `#[Cacheable]` today - an existing attribute is not evidence that it is right
- a handwritten invalidation is a finding even when it works: a shared string key (`latest_*`), a `Surrogate-Key` built by hand (`UriTagInterface::fromAssoc()` included) for what `#[DependsOn]` can say, `invalidateTags()` in a write or a service, or an interceptor that adds one key to every page. Propose the declaration that replaces it, and check that the replacement reaches every resource the key reached
- a purge whose target nothing caches or reads is a finding too: it changes nothing, and it draws a dependency that does not exist

### 5. Report

One block per resource. The confidence is about the evidence, not about the attribute:

- **high** - `onGet` reads only its parameters and one repository; every writer of that data is in the project and paired
- **medium** - the body is pure but some writers live outside the project (another service writes the table, a cron job), so invalidation cannot be complete from here; say what is missing
- **low** - the body depends on a service whose purity you could not establish; propose nothing and say what to check

```markdown
## Cache proposal — <project>

### src/Resource/App/Article.php
- Propose: `#[Cacheable]` on the class (type value, no TTL argument)
- Evidence: onGet(id) → ArticleQuery::item(id) only; no session/clock/random. Embeds app://self/author{?id}, itself #[Cacheable].
- Pairing: onPut/onDelete on this class → automatic same-URI refresh. App\Comment::onPost changes articles.comment_count → propose `#[Refresh(uri: 'app://self/article?id={articleId}')]` on it - a write on a different resource, so the invalidation has to be placed there explicitly.
- Confidence: high

### src/Resource/Page/Dashboard.php
- Decline: onGet reads SessionInterface::userId(); the whole body is per user.
- Alternative: `#[DonutCache]` with app://self/user/menu as the hole, if the rest of the page is shared. Not proposed until the shared part is confirmed.

### src/Resource/App/Product/Stock.php
- Finding: already `#[Cacheable(expirySecond: 30)]`; Admin\Inventory::onPost changes the stock table and reaches nothing (onPost on a non-cacheable class, no attribute). The 30 s TTL is what hides it.
- Propose: `#[Purge(uri: 'app://self/product/stock?productCode={productCode}')]` on Admin\Inventory::onPost, then decide whether the TTL was a design choice or a patch.

### src/Resource/App/Articles/Latest.php
- Finding: handwritten invalidation. onGet adds `latest_article` to Surrogate-Key; ArticleService::publish() calls `invalidateTags(['latest_article'])`.
- Propose: an empty `App\Articles` resource class (a virtual resource); `#[DependsOn(uri: 'app://self/articles')]` on this onGet and on every other reader of `latest_article`; `#[Purge(uri: 'app://self/articles')]` on every write that called the service; remove the key and the call.
- Check: every resource that carried `latest_article` now carries `_articles_`.

### Unpaired cacheables
| resource | writer that reaches nothing | why |
|---|---|---|
| App\Product\Stock | Admin\Inventory::onPost | no attribute |

### Declined
| resource | reason |
|---|---|
| Page\Dashboard | reads session |
| App\Search | body depends on a ranking service whose determinism is unknown (low) |
```

## Storage backend and CDN topology (`bear/query-repository` 1.21+)

Attributes alone store nothing until the production context binds a storage module. Choose the store by how much origin cache traffic remains after the CDN — classified by CDN purge API throttling, not vendor name:

| Topology | Examples | Recommended origin store |
|---|---|---|
| **EDC CDN** (unthrottled tag purge at edge) | Fastly, Cloudflare Enterprise (Cache-Tag), Akamai EdgeGrid | `StoragePdoModule` (no dedicated cache server needed) or `StorageRedisEnvModule` |
| **Conventional CDN** (throttled or no tag purge) | CloudFront, Cloudflare Free/Pro | `StorageRedisEnvModule` (or `StorageMemcachedEnvModule`), or `StoragePdoModule` when cache traffic fits the DB |
| **No CDN** | Direct origin | `StorageRedisEnvModule` (or `StorageMemcachedEnvModule`), or `StoragePdoModule` for small single-DB deployments |

Always bind the `EnvProvider`-based modules so DSNs and credentials are read from environment variables at runtime and never baked into AOT-compiled DI bindings (`bear.compile`):

- **`StoragePdoModule('CACHE_PDO_DSN', 'CACHE_PDO_USER', 'CACHE_PDO_PASS')`**: backed by Symfony 8.2 `PdoTagAwareAdapter`. Single primary-key `SELECT` on read, physical row deletion on tag invalidation; schedule periodic `prune()` (e.g. via cron) to reclaim orphaned `cache_tags` rows.
- **`StorageRedisEnvModule('CACHE_DSN')`**: lazy connection and deflate compression by default; configure Redis `maxmemory` with `maxmemory-policy volatile-lru` or `allkeys-lru`. Replaces deprecated `StorageRedisDsnModule`.
- **`StorageMemcachedEnvModule('MEMCACHED_SERVERS')`**: uses the Memcached binary protocol. Replaces deprecated `StorageMemcachedModule`.

## Verification is not in this skill

Applying the proposal changes behaviour that no unit test observes: a resource that stopped caching still answers correctly.

Before running anything, [qr-graph](https://github.com/bearsunday/BEAR.QueryRepositoryGraph) reads the declarations statically: `qr-graph impact <uri> --method=onPut` lists what a write reaches, its warnings name a `#[DependsOn]` that names no resource, that no write refreshes or purges, or whose tag differs from what the writes purge, and a committed `qr-graph snapshot` shows every change to the graph in review.

A test pins one declaration: cache the reader, check that its `Surrogate-Key` carries the tag, and check that removing the declaration fails the test. When the same tag also reaches the reader by another path, removing one declaration fails nothing; check each reader on its own, not only the page.

A `#[Purge]`/`#[Refresh]` template takes its variables from the write's response body and the request URI's query. The method's arguments are used only when the write is called without a URI (an object taken from the injector and called directly). So a caller that requests the write with `content_type` leaves `{contentType}` empty, and the purge expands to `app://self/contents?type=`, which meets no reader. qr-graph does not see this, and a test that calls the write with the template's own spelling, or directly on the object, does not either. Test each write the way its real callers call it (a batch, a page, a form), and check the expanded URI, not only that a purge ran.

After applying:

1. bind a real store and turn recording on ([bear-observe](https://github.com/bearsunday/BEAR.EventSourcing/blob/1.x/skills/bear-observe/SKILL.md), sections 1-2)
2. run the flow read → write → read and apply the tag-intersection rule from
   `docs/reading-the-log.md`: the write's `invalidate` tags must meet the parent's `save_*` tags,
   and the second read must be a `cache_miss`
3. `bear-cache-gate` does exactly that per flow and names the first broken link; use it when the
   project has more than a handful of resources

A proposal that cannot be paired must not be applied with a short TTL "for now": the TTL hides the
missing invalidation, and the gate then passes vacuously (`bear-cache-gate`, "TTL kills the judgement").

## References

- [BEAR.Sunday Cache manual](https://bearsunday.github.io/manuals/1.0/en/cache.html)
- [docs/reading-the-log.md](https://github.com/bearsunday/BEAR.QueryRepository/blob/1.x/docs/reading-the-log.md) - the tag-intersection rule
- `bear-clean-style/references/cache.md` - dependency shapes and their anti-patterns
- [docs/llms-full.txt](https://github.com/bearsunday/BEAR.QueryRepository/blob/1.x/docs/llms-full.txt), "Cache Dependencies" and "Donut Caching" - what the attributes do
