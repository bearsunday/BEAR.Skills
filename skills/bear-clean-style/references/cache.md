# `#[Cacheable]` and cross-resource invalidation

`#[Cacheable]` resources canonicalize the default leaf and three cross-resource shapes. Anything else is an anti-pattern.

## Default — user-zero-code leaf

A read resource that does not aggregate other resources needs only `#[Cacheable]`. The framework writes the self URI tag and `CommandInterceptor` purges it on `PUT` / `POST` / `PATCH` / `DELETE` to the same URI. **Do not** touch `Header::SURROGATE_KEY`, inject `UriTagInterface`, or call `DonutRepositoryInterface::invalidateTags()` on a leaf resource. Each duplicates framework behaviour a leaf resource does not need.

## Cross-resource — declare the dependency

Pick by how the parent gets the data: by embedding it, by reading it itself, or from a set with no URI of its own. Each shape is a declaration; a hand-built `Surrogate-Key` (`fromAssoc()` included), a shared string key such as `latest_article`, or `invalidateTags()` in a write or a service is what these replace.

### Shape A — `#[Embed]` alone (automatic)

When the parent composes exactly the children it depends on via `#[Embed]`, no manual cache code is required. `CacheDependencyCollector::collect` walks the body before HAL renders, materializes each `AbstractRequest`, and merges the tags of each embedded child that returned a body (or carries a declaration, an `ETag` or a `Surrogate-Key`) into the parent.

```php
#[Cacheable]
final class AuthorProfile extends ResourceObject
{
    #[Embed(rel: 'author', src: 'app://self/cache/author')]
    public function onGet(int $id): static
    {
        $this->body['author']->addQuery(['id' => $id]);
        return $this;
    }
}
```

### Shape B — `#[DependsOn]` (what `onGet` reads itself)

When `onGet` reads the data itself (a query, a row list, a service), declare what it read on `onGet()`. `key` names the top-level body key that holds the rows; each row, an array or an object, in a list or a `Traversable` such as a `Generator`, adds the tag of the URI it expands to. A variable no row holds is read from the body's top level, then the `onGet()` arguments. An empty list adds no tag.

```php
#[Cacheable]
final class ArticleTags extends ResourceObject
{
    #[DependsOn(uri: 'app://self/cache/tag{?id}', key: 'tags')]
    public function onGet(int $articleId): static
    {
        $this->body = ['tags' => $this->articleTag->listByArticle($articleId)];
        return $this;
    }
}
```

Row tags reach only rows already in the list, so a list also depends on a list-level URI that every write that can add a row to it purges - an insert, or an update that moves a row into the list. That URI is the list's own, purged by `#[Link(rel: 'collection', href: ...)]` on the row resource's `onGet()`, or a Shape C virtual resource.

Pick A whenever the dependency set is `#[Embed]`-expressible. Reach for B when `onGet` reads the data itself. Every row adds a tag to `Surrogate-Key` (about 24 KB for 1,000 rows, beyond Fastly's 16,384-byte header limit), so a long list depends on the list-level URI alone.

### Shape C — a virtual resource for a set with no URI

A set that several resources read but that has no URI of its own (the latest articles) is named by an empty resource class with no methods. Readers of the set declare `#[DependsOn(uri: 'app://self/articles')]`, and every write to an article declares `#[Purge(uri: 'app://self/articles')]`. The class gives the URI a home, so qr-graph draws it and warns on a `#[DependsOn]` that names no resource; a misspelled `#[Purge]` is not warned about and shows only as a purge that reaches nothing. A paginated list needs no virtual resource: when `page` has a default, purging the list's own URI reaches every page through its group tag.

## Anti-patterns

The scanner flags the first three where it can see them: it matches `invalidateTags()` only when `DonutRepositoryInterface` appears in the same statement, so a call through a typed property (`$this->repository->invalidateTags(...)`) is not flagged. Confirm the rest, and any such call, by reading the resource.

- **Writing the self URI into `Header::SURROGATE_KEY`** — `CacheTags` / `ResourceStorage` already add the self URI tag automatically.
- **Calling `DonutRepositoryInterface::invalidateTags()` from `onPut` / `onDelete`** — `CommandInterceptor` already purges the self URI tag on writes to `#[Cacheable]` resources.
- **Mixing `#[Embed]` and `fromAssoc()` on the same response** — harmless (the embedded tags are merged after whatever `Header::SURROGATE_KEY` already holds), but a hand-built header next to the embeds makes the resource's actual dependency set unclear to read. Declare it with `#[DependsOn]` instead; `#[Embed]` with `#[DependsOn]` is fine, both are declarations.
- **Reaching for `fromAssoc()` when there is no cross-resource dependency** — the default `#[Cacheable]`-only leaf is the correct shape.
- **A shared string key or an interceptor-wide key** — `latest_*` keys, or one key an interceptor adds to every page. The dependency it encodes belongs in a declaration (Shape B or C) on the resources that actually read the data; a key on every page purges pages that never read it.
