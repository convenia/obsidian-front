# Template: Page Object Model (Playwright)

**When to use:** every feature with integration specs should have a Page Object per area/screen, reused by all specs for that area — avoids duplicating API mocks in each spec file.

Minimal structure: `mockAPIData` (loads the feature's baseline JSON fixtures via `mockFromList`), `start` (navigates + waits for the page to load), convenience methods for scenario-specific mocks (success/error variants, sub-area setup) reused by several specs, and the **interaction methods** the specs need (navigate to a sub-page, open an action, close a feedback). The spec keeps only steps and assertions; no helper function is declared at the top of a spec.

The constructor takes the `logged` and `graphQLMocker` fixtures the SPA's logged setup provides, the same pair the spec's `test.extend` fixture passes (see `references/integration-playwright-spec.md`). Every Page Object of a feature, Mirage-enabled or not, uses this constructor.

`pages/constants.js`, shared by the POM and every spec of this area:

```js
export const ITEM_ID = 'c875a1bf-4b45-473c-a1f6-af052492f9d3'
export const ITEM_CARD_TEST_ID = `item-card-${ITEM_ID}`
```

Interaction methods in `pages/MyFeaturePage.js`:

```js
import { expect } from '@playwright/test'
import { ITEM_ID } from './constants'

  async navigateToItem () {
    await this.navigateToDetail({ itemId: ITEM_ID })
  }

  async openItemAction ({ itemId, action }) {
    const option = this.page.getByTestId(`option--${itemId}`)
    await option.scrollIntoViewIfNeeded()
    await option.click()
    await this.page.getByTestId(`action-${action}`).click()
  }

  async closeFeedback ({ testId }) {
    await this.page.getByTestId(testId).getByRole('button').click()
    await expect(this.page.getByTestId(/^feedback-/)).toHaveCount(0)
  }
```

## Default: JSON fixture + `mockFromList`

This is the default for every GraphQL mock and for REST endpoints a feature already mocks through fixtures — success or error, **including POST/PUT create/edit mocks** — unless it hits the one exception below. A new REST mock prefers MirageJS: see `references/integration-mirage-mock.md` and `SKILL.md` § "Mocking backend for integration tests". Record the request/response as a small JSON array (`path`/`queryName`, `method`, `statusCode`, optional `postData`, `responseData`) under `data/`, then load it with the shared `mockFromList` helper (`@convenia/dev-utils/playwright/mock/fromList`, sometimes imported as `mockRequestsFromList` — same function).

A POST/PUT body that comes from a form is not automatically non-deterministic: a Playwright test fills the form with fixed literal values, so the real request body is the same on every run. Trace it once — component → payload-building logic → service call — and hardcode the resulting shape as the fixture's `postData` (`mockFromList` hashes it with `object-hash`, `unorderedObjects: true` by default, so JS key order in the fixture doesn't matter; array order does). Only a body that genuinely varies between runs (a generated id/timestamp, per-test-parametrized input) can't be fixture-matched this way.

`mockFromList` is synchronous: it issues the `page.route`/`graphQLMocker.setQuery` registrations and returns nothing, so there is nothing to `await` on it. Playwright sends those registrations before the `page.goto` that `start()` issues later, so the routes are in place for the first request. A hand-written `page.route` returns a promise — `await` it (see the exception below).

`pages/MyFeaturePage.js`:

```js
import mockFromList from '@convenia/dev-utils/playwright/mock/fromList'

import GetItems from '@tests/specs/MyFeature/data/GetItems.json'
import GetItemsError from '@tests/specs/MyFeature/data/GetItemsError.json'
import GetItemDetail from '@tests/specs/MyFeature/data/GetItemDetail.json'

export default class MyFeaturePage {
  constructor (logged, graphQLMocker) {
    this.logged = logged
    this.page = logged.page
    this.graphQLMocker = graphQLMocker
  }

  async mockAPIData () {
    await this.logged.mockAPIData()
    mockFromList(GetItems, this.page, this.graphQLMocker)
  }

  mockItemsListError () {
    mockFromList(GetItemsError, this.page, this.graphQLMocker)
  }

  async start () {
    await this.page.goto('/my-feature')
    await this.page.getByTestId('my-feature-header').waitFor()
  }
}
```

`mockItemsListError` is a scenario-specific override: still a JSON fixture + `mockFromList`, registered on top of the base mock, and the last-registered handler wins for that route.

`data/GetItemsError.json`:

```json
[
  {
    "path": "**/*/api/my-feature/items",
    "method": "GET",
    "statusCode": 500,
    "responseData": {}
  }
]
```

### Overriding a route another mock already serves (e.g. a POST create mock on the same path as the base GET list mock)

Don't register a second, narrower `mockFromList` call for the same route pattern — it replaces the whole handler, so the earlier method's mock (the base GET) stops firing entirely (`mockFromList`'s handler never falls back to a previously-registered one, unlike a hand-written `page.route` with an explicit `route.fallback()`). Instead spread the base fixture's array together with the new one into a single call:

```js
  mockCreateItem ({ status = 200 } = {}) {
    const fixture = status === 200 ? CreateItemSuccess : CreateItemError

    mockFromList([ ...GetItems, ...fixture ], this.page, this.graphQLMocker)
  }
```

`data/CreateItemSuccess.json`, whose `postData` is the exact body the form always sends in this test:

```json
[
  {
    "path": "**/*/api/my-feature/items",
    "method": "POST",
    "statusCode": 200,
    "postData": { "name": "New item from test" },
    "responseData": { "data": { "id": "new-item-id" } }
  }
]
```

## Exception: custom `page.route`, still centralized in the Page Object

Only reach for a hand-written `page.route(...).fulfill(...)` for a list/search endpoint whose response depends on a URL query string — `mockFromList` never inspects query params, so no fixture shape can match it. Keep it as a named, awaited method here instead of inlining it in the spec:

```js
  async mockFilteredItems ({ status = 200, query } = {}) {
    const filteredRoute = `**/*/api/my-feature/items?filter=${query}`

    await this.page.route(filteredRoute, (route) => {
      if (route.request().method() !== 'GET') return route.fallback()
      if (status !== 200) return route.fulfill({ status })

      return route.fulfill({ status, json: { data: [] } })
    })
  }
```

`route.fallback()` for every other method is what makes this safe to layer on top of a route another mock already serves.

**Rule:** if several specs of the same feature repeat the same mock block in `beforeEach`, add a convenience method to the Page Object (like `mockItemDetailPageSetup` below) that aggregates the base setup and the sub-area mocks, instead of duplicating the block in each spec. When it takes a domain record, it serves that record everywhere the spec reaches it — the list row the spec clicks and the detail route keyed by the record's id — by wrapping it into each fixture entry's `responseData` and deriving the detail `path` from `item.id`. `mockFromList` only understands fixture entries (`path`, `method`, `statusCode`, `responseData`), never a bare record:

```js
  async mockItemDetailPageSetup ({ item } = {}) {
    await this.logged.mockAPIData()

    const [ list ] = GetItems
    const [ detail ] = GetItemDetail
    const fixtures = item
      ? [
        { ...list, responseData: { data: [ item ] } },
        { ...detail, path: `**/*/api/my-feature/items/${item.id}`, responseData: { data: item } }
      ]
      : [ ...GetItems, ...GetItemDetail ]

    mockFromList(fixtures, this.page, this.graphQLMocker)
  }
```
