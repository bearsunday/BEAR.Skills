---
user-invocable: true
name: bear-hypermedia
description: >-
  Add #[Link] attributes to resource classes. Use when user says "add links",
  "ハイパーメディア", "HATEOAS", "API transitions", "workflow test",
  "ワークフローテスト", "hypermedia story", "story test", "flow tags", or asks to add
  hypermedia links or add state transitions to responses.
---

# BEAR.Sunday Hypermedia Implementation Skill

## Purpose

Add `#[Link]` to resource classes to declare navigable actions.

User stories are selected from ALPS `flow-*` tags and written as story rows
that follow links from one URI. Workflow tests follow the links of one feature
area and read back what it changes. Smoke tests check endpoint liveness.

## Procedure

### 1. Analyze Resource Classes

Read the resource and identify possible actions:

- Can be edited -> `rel: 'edit'`
- Has details -> `rel: 'item'`
- Can return to list -> `rel: 'collection'`
- Has next/previous -> `rel: 'next'` / `rel: 'prev'`

Plain, generic rel names — use these unless the project follows the
clean-style/ALPS convention below.

### 2. Add #[Link]

```php
use BEAR\Resource\Annotation\Link;

#[Link(rel: 'edit', href: '/article/{id}/edit')]
#[Link(rel: 'comments', href: '/article/{id}/comments')]
public function onGet(int $id): static
```

**Rel naming on clean-style / ALPS projects:** name safe (GET) transitions
with `go*` choreography IDs (`goEdit`, `goComments`) instead of the plain
rels above; `bear-to-alps` "Add Attributes" mode renames plain rels to
these IDs. PUT/DELETE are unsafe transitions invoked directly by HTTP
method on the resource's own URI — they are not advertised as `_links`
rels at all, so no `do*` rel-naming decision applies to them (see
`bear-clean-style/references/hypermedia.md` rule 8).

## ALPS Tags Before Stories

Before writing stories or workflow tests, inspect the ALPS profile. If the
project has `docs/tag.md`, read it first and follow that tag taxonomy.

- Add or verify `tag` on State (Taxonomy) descriptors and Transition
  (Choreography) descriptors.
- Do not add workflow-selection tags to atomic Ontology descriptors such as
  `id`, `title`, or `email`.
- Keep `tag` as an ASD-compatible space-delimited string, not a JSON array.
- Use `flow-*` tags for user journeys, such as `flow-browse` or
  `flow-publish`.
- Use `actor-*` tags for the user role, such as `actor-reader` or
  `actor-editor`.
- Treat `flow-browse actor-reader` as a reader story candidate and
  `flow-publish actor-editor` as an editor story candidate.
- A `flow-*` tag is one actor reaching for one goal. Tag the transitions
  passed on the way to that goal, including where the attempt fails (a
  declined payment, an item out of stock). Success and failure of the same
  goal are one story with different outcomes, not two flows.
- Do not add `flow-*` to a transition only because it changes state. Tag a
  delete, a password change or an uninstall when the story's goal needs it
  (a member withdrawing, an editor removing an article); otherwise leave it
  out of every flow. If the project requires every state-changing
  transition to be tagged, use an area tag such as `feature-*` for that,
  not `flow-*`.

If the tags are missing or unclear, update and validate the ALPS profile with
the `bear-to-alps` skill before writing stories.

## Write Stories

Write each selected user story (one per `flow-*` tag) as rows in
`tests/Story/Stories.php`, run by BEAR.DevTools `AbstractStoryTest` (see
[Story Testing](https://bearsunday.github.io/BEAR.DevTools/story-testing)).
A row is one URI whose `#link=` fragment lists the rels to follow, the status,
path and body it must end at, and the `flow` it walks. The same rows can run
in process, over HTTP, and over HTML by extending the test class and
overriding `newResource()` (see `vendor/bear/devtools/template/tests/Story/`).

```php
'reader opens an article from the list' => [
    'uri' => 'page://self/index#link=self:articles,self:item?id=1',
    'code' => 200,
    'path' => '/article',
    'body' => ['id' => 1],
    'description' => 'Reader opens an article from the list.',
    'flow' => 'flow-browse',
],
```

A user story can take several rows: one that walks it from its start to its
goal, and one for each failure outcome, all with the same `flow`. A row that
walks two user stories lists both tags. Leave `flow` out of a row whose
transitions belong to no user story.

## Write Workflow Tests

Write one test class per feature area (`feature-*`) in `tests/Hypermedia/`.
A workflow test does not stand for a user story; do not name it after a
`flow-*` tag. Chain the steps with `#[Depends]`: each step takes its URI from
the response the previous step returned. Follow a safe rel with
`$this->follow()`. For a POST transition, resolve the URI with
`$this->linkHref($response, 'doCreateArticle')`, call
`$this->resource->post()`, and follow the `Location` it returns with
`$this->followLocation()`. PUT and DELETE go to the resource's own URI; they
have no rel. Prove what the area changes by reading it back through a public
resource (create, read back, update, read back, delete, read back a 404),
against a real database. Smoke tests (`bear-smoke-test`) remain the liveness
layer.

```php
namespace MyVendor\MyProject\Hypermedia;

use BEAR\Dev\Http\AbstractWorkflowTest;
use BEAR\Resource\ResourceInterface;
use BEAR\Resource\ResourceObject;
use MyVendor\MyProject\Injector;
use PHPUnit\Framework\Attributes\Depends;

use function assert;

class ArticleWorkflowTest extends AbstractWorkflowTest // one class per feature-* area
{
    protected function newResource(): ResourceInterface
    {
        $resource = Injector::getInstance('app')->getInstance(ResourceInterface::class);
        assert($resource instanceof ResourceInterface);

        return $resource;
    }

    public function testIndex(): ResourceObject
    {
        $index = $this->resource->get('/index');
        $this->assertSame(200, $index->code);

        return $index;
    }

    #[Depends('testIndex')]
    public function testFollowArticles(ResourceObject $response): ResourceObject
    {
        return $this->follow($response, 'articles');
    }
}
```

To run the same workflow over HTTP, extend the class in `tests/Http/` and
override only `newResource()` with `HttpResource::create()`.

Assert what a failure outcome must leave intact (the cart still holds its
items) in the workflow test, against data the failure could have changed; a
fixed fixture shows the page, not that the state survived.

## Generate ALPS from Resource Classes

Generating an ALPS profile from resource classes (mapping resource → state,
`#[Link]`/`#[Embed]` → transitions/embedded references, method arguments →
semantic descriptors, with `go*`/`do*` choreography ID inference) is owned by
the **`bear-to-alps`** skill. Use `bear-to-alps` for the full extraction,
validation (`asd --validate`), and diagram generation (`asd`), and to add
`#[Alps]` attributes to the resources.

This skill focuses on adding `#[Link]` attributes and the hypermedia workflow
tests that follow them.

## References

- [BEAR.Sunday Resource](https://bearsunday.github.io/manuals/1.0/en/resource.html)
- [BEAR.Sunday Testing](https://bearsunday.github.io/manuals/1.0/en/test.html)
- [ALPS Specification](https://alps-io.github.io/spec/)
