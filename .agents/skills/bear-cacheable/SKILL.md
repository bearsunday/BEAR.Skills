---
user-invocable: true
name: bear-cacheable
description: Read an existing BEAR.Sunday application and propose where #[Cacheable], #[CacheableResponse], #[DonutCache], #[Refresh] and #[Purge] belong, with the evidence for each proposal and the write path that must invalidate it. Read-only; reports the resources it declines and every cacheable resource that has no paired invalidation. Use when user says "add cache", "キャッシュを設定", "Cacheable", "which resources should be cached", "キャッシュ戦略", "optimize caching", or asks to apply cache attributes to a project.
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
| On a `#[Cacheable]` class, `onPost`/`onPut`/`onPatch`/`onDelete` are all intercepted by `CommandInterceptor`: it purges the resource's own URI, every `#[Purge]`/`#[Refresh]` URI, and each `#[Link(rel: 'collection')]` on `onGet()` (deduplicated), then rebuilds the resource's own URI (for stored resources) and runs each `#[Refresh]` URI (`onPost` included since bear/query-repository#214) | Do not propose `#[Purge]` for the resource's own URI on its own writes — it is automatic (deduplicated before rebuild). A row resource with `#[Link(rel: 'collection', href: ...)]` on `onGet()` also purges its collection automatically on writes |
| `CommandInterceptor` matches the write's own URI query against `onGet()`'s required parameters (`MatchQuery`, excluding `#[ResourceParam]` parameters). On a stored resource, `PUT`/`PATCH`/`DELETE` missing a required `onGet()` parameter throw `UnmatchedQuery`; `POST` logs `cache_error` and skips its own key while still purging its `#[Purge]`/`#[Refresh]` targets | Before proposing `#[Cacheable]` on a class whose `PUT`/`PATCH`/`DELETE` doesn't share `onGet()`'s required parameters, check the signature — a mismatch crashes that write. A create `POST` to a collection URI won't crash, though it still needs explicit `#[Purge]`/`#[Refresh]` (or `#[Link(rel: 'collection')]`) to invalidate the collection |
| `#[Refresh]`/`#[Purge]` are method-level and repeatable; `uri` is required and takes `{param}` templates bound from the response body merged with the URI query, body taking precedence (`RefreshAnnotatedCommand::getUri()`). A template missing a required `onGet()` parameter fails fast with `TemplateLacksRequiredParameter`; exploded query variables (`{?id*}`, `?id={ids*}`) expand to one URI per element | The target URI can be spelled from a field the writer's response body carries, not only from its own method parameters, and list-valued body fields can fan out with exploded templates |
| A `final` resource class cannot be woven (Ray.Aop subclasses it); its attributes are inert and the log shows no `cache_miss` at all | `final` + any cache attribute is a finding, not a proposal |
| Embedded children (`#[Embed]`) that ran with a body, `#[DependsOn]`, `#[ResourceParam]`, `ETag`, or `Surrogate-Key` propagate their URI/group tags and `Surrogate-Key` into the parent (`CacheDependencyCollector` / `Dependencies`). This applies to `#[Cacheable]` as well as `#[CacheableResponse]`/`#[DonutCache]` (which also merge hole tags). Row-derived dependencies can be declared with `#[DependsOn(uri: '...', key: '...')]` on `onGet()` or set via `UriTagInterface::fromAssoc()` | A parent may carry a shared key and embed children at once; what matters is that every writer of the parent's data announces a tag the parent stores. An embedded child that returns no body/headers contributes no tag and needs explicit pairing. Row-derived dependency sets use `#[DependsOn]` on `onGet()` or `UriTagInterface::fromAssoc()` (`bear-clean-style/references/cache.md`) |
| `expiry` presets: `short` 60 s, `medium` 3600 s, `long` 86400 s, `never` 31 536 000 s (an app may rebind `Expiry`). `expirySecond` overrides. `expiryAt` names a body field holding a timestamp; a timestamp already in the past is not stored and answers `Cache-Control: no-store` (`put_skipped{expired}`). Default `expiry: 'never'` and class-level `#[CacheableResponse]` send `Cache-Control: max-age=0` to browsers while CDN follows `s-maxage`. Combining any cache attribute with `private` or `no-store` (`#[NoHttpCache]`, `#[HttpCache(isPrivate: true)]`, `#[HttpCache(noStore: true)]`) throws `UnstorableDeclaration` | `never` still expires after a year; "until invalidation" is a tag story, not a TTL story. Never combine a cache attribute with `#[NoHttpCache]` or `private`/`no-store` `#[HttpCache]` |
| `type: 'view'` stores the rendered representation; `value` stores the body only | `view` needs a renderer bound for the resource and a representation that is the same for every client |
| The pool is `NullAdapter` unless the app's context binds a storage module; recording is off unless a log module is installed | Nothing in this skill proves behaviour — verification needs a real store (see Storage backend below) and the log |

## Procedure

### 1. Inventory the read side

For every class under `src/Resource` that extends `ResourceObject` and has `onGet`, record:

- attributes already present (`Cacheable`, `CacheableResponse`, `DonutCache`, `HttpCache`, `Embed`), and whether the class is `final`
- what `onGet` reads besides its parameters: injected services and what they touch. Flag anything request-specific - session, authenticated user, cookies/headers, `time()`/`Clock`, random, feature flags evaluated per request, A/B assignment
- embedded children and whether each child is itself cacheable
- whether a template exists for the resource (`var/templates/**/<Name>.*`) - the precondition for `type: 'view'`
- whether the body carries its own expiry (a field like `expires_at`, `valid_until`)

### 2. Inventory the write side

For every `onPost`/`onPut`/`onPatch`/`onDelete` in the project, record what data it changes - the tables, the aggregate, the entity - and any `#[Refresh]`/`#[Purge]` it already carries with the resolved target URI. Then invert it: for each read resource, which write methods change the data its body comes from. This map is the evidence for every pairing below; a proposal without a row here is a guess.

### 3. Decide, per read resource

| Decision | Evidence that decides it |
|---|---|
| Cacheable at all | `onGet` reads nothing request-specific and embeds no non-cacheable child. One request-specific read anywhere in the body → decline, or propose `#[DonutCache]` with that part as the hole |
| `#[Cacheable]` vs `#[CacheableResponse]` vs `#[DonutCache]` | Same body for every client and no per-request part, kept as value/rendered state through `CacheInterceptor` → `#[Cacheable]`. A whole rendered page invalidated only by its writes, served through the donut interceptors → `#[CacheableResponse]`. Mixed stable/per-request page → `#[DonutCache]`. A resource another one embeds and reads as a value (a JSON page, or a parent reading its fields) → `#[Cacheable]`: a `#[CacheableResponse]` resource served from the cache has no `body`, so a JSON page embedding it renders that part as `null` |
| `type` | `view` only when a template exists and the rendered form is what every client receives; otherwise `value` |
| `expiry` / `expirySecond` / `expiryAt` | A write path exists that can announce the change → tags do the work; propose no TTL argument (default `never`, browser `max-age=0`) or a long floor, and say which. No write path but a known staleness budget → `expirySecond: N` with the budget stated. Body carries its own deadline → `expiryAt: '<field>'` (already-past timestamps are not stored and return `no-store`) |
| `#[Refresh]` vs `#[Purge]` on each paired write | The next read must be warm (a hot page, a list every request hits) → `#[Refresh]`. A bust is enough, or the re-read would be wasted (the entity may be gone) → `#[Purge]` |
| Target URI | The read resource whose body the write changes, spelled with the writer's response body or its own URI query (body wins - `RefreshAnnotatedCommand::getUri()`). If neither carries the parameter the target needs (a delete that only knows its own id, a list keyed by something else) → report: invalidation is not spellable from here |
| Dependency shape | Parent composes the children it depends on via `#[Embed]` (each returning a body or headers) → tags propagate automatically. Row-derived dependency sets → `#[DependsOn(uri: '...', key: '...')]` on `onGet()` or `UriTagInterface::fromAssoc()`. A row resource that belongs to a collection → `#[Link(rel: 'collection', href: '...')]` on `onGet()` so writes purge the collection automatically. A child that is itself cacheable must advertise the same shared key as its writers announce, or the parent rebuilds from a stale child |

### 4. Pair every cacheable with its invalidation

This is the check the issue exists for. For every `#[Cacheable]`/`#[CacheableResponse]` you propose or that already exists:

- list the write methods from step 2 that change its data
- for each, state whether invalidation already reaches this resource (same-URI automatic on `onPost`/`onPut`/`onPatch`/`onDelete` of the same class; explicit `#[Refresh]`/`#[Purge]` elsewhere; embed propagation from a child that is itself invalidated)
- a write that changes the data and reaches nothing is the finding: **unpaired cacheable**. Report it as such even when the resource already carries `#[Cacheable]` today - an existing attribute is not evidence that it is right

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

Applying the proposal changes behaviour that no unit test observes: a resource that stopped caching still answers correctly. After applying:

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
- `bear-clean-style/references/cache.md` - dependency shapes A and B and their anti-patterns
