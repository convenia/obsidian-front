# Template: integration spec (Playwright)

**When to use:** a full flow (real navigation, multiple chained API mocks, multi-step modal, real data rendered from mocks) — consumes the feature's Page Object (see `references/integration-page-object.md`).

```js
import { expect } from '@playwright/test'
import { test as testBase } from '@tests:setups/logged'
import MyFeaturePage from '@tests/specs/MyFeature/pages/MyFeaturePage'

const test = testBase.extend({
  myFeaturePage: async ({ logged, graphQLMocker }, use) => {
    await use(new MyFeaturePage(logged, graphQLMocker))
  }
})

test.describe('MyFeature - Item detail', { tag: '@MyFeature' }, () => {
  test.beforeEach(async ({ myFeaturePage }) => {
    await myFeaturePage.mockItemDetailPageSetup({ item: { id: 'x', name: 'Test item' } })
    await myFeaturePage.start()
  })

  test('should show the item details after selecting it from the list', async ({ page }) => {
    await page.getByTestId('item-row-x').click()

    await expect(page.getByTestId('item-detail-name')).toHaveText('Test item')
  })
})
```

## Rules

- The spec builds its Page Object through a `test.extend` fixture on top of the SPA's logged setup (`@tests:setups/logged` or the alias that SPA uses), which provides the `logged` and `graphQLMocker` fixtures the POM constructor takes. Never `new` the Page Object by hand in a `beforeEach`.
- Selectors: new code locates elements with `getByTestId`. When the element has no `data-testid`, add one — on a native element or a wrapper when the target is a Vue 2 functional component such as `CTypo`, which drops unknown attributes. `getByRole` is a fallback only; CSS and text locators stay in legacy code. Confirm the current rule through the `playbook` skill, topic front-end integration tests.
- Never `page.waitForTimeout()`/manual `setTimeout`. Use `expect(locator)` with auto-wait (`expect.timeout` is already configured in the project's `playwright.config.js`; read the actual local and CI values there, or from `TEST_EXPECT_TIMEOUT`, instead of assuming one).
- Reuse existing Page Object methods (`mockAPIData`, `start`, `mockPageSetup`) instead of duplicating mocks in each spec.
- **Never register a `page.route(...)` directly in a spec file.** A scenario-specific mock (error variant, success variant with a different id) is a Page Object method backed by a JSON fixture + `mockFromList` — see `references/integration-page-object.md`'s "Default" and "Exception" sections. If a spec needs `page.route`, that's a signal the mock belongs in the Page Object, not that a JSON fixture is the wrong shape for it.
- Every top-level `describe()` carries the `{ tag: '@Feature' }` tag and has a unique text within the entire feature (never duplicate the same text between two files — e.g., two specs covering different views of the same screen use `'Feature - View A'` / `'Feature - View B'`, not `'Feature'` twice).
- One spec file per functional area, not per whole page. When a file passes ~300-400 lines or gets slow, it's a candidate for a split — name files by area (`<Feature><Area>.spec.js`).
