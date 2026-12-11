---
name: playwright-python-best-practices
description: Use when authoring, reviewing, or refactoring Playwright Python tests, and when creating new page objects or refactoring existing page objects. Covers locator strategy, auto-waiting, assertions, async interactions, and page object model structure.
---

# Playwright Python Best Practices

Standards for writing, reviewing, and refactoring Playwright Python tests and page objects. Apply these rules whenever creating new tests/page objects, reviewing existing ones, or migrating legacy tests (e.g. Selenium, raw CSS/XPath locators) to Playwright.

## 1. Locators

### Priority ladder

Choose a locator strategy in this order. Only drop to a lower rung when the higher strategies cannot express the element cleanly.

1. `get_by_role()` — role + accessible name
2. `get_by_label()` — label/aria-label/aria-labelledby associated text
3. `get_by_test_id()` / `get_by_text()` — data-testid or visible text
4. `get_by_placeholder()` / `get_by_title()` — placeholder or title attribute
5. `locator()` — CSS/XPath (last resort)

### Rules

- **Prefer `get_by_role` whenever possible.** It targets semantics and accessible names, so it survives CSS class churn, DOM reordering, and markup refactors. It also matches how assistive technology and accessibility tooling see the page — if a role+name query can't find it, the page has an a11y problem worth fixing.
- **Avoid CSS classes, XPaths, and DOM-hierarchy dependencies unless absolutely needed.** Resort to these only when you have no control over the DOM and other strategies can't be used easily. When you do fall back, add a brief comment explaining why the higher-priority strategies failed.
- **Disambiguate with filters, not hierarchy.** Prefer `.and_()`, `.or_()`, `.filter()`, `.first`, `.nth(n)` over chaining through parent/child structure.

```python
# Good
sign_in = page.get_by_role("button", name="Sign In")
email = page.get_by_role("textbox", name="Email")
cart_total = page.get_by_test_id("cart-total")

# Good: role + accessible name + extra constraint
save_btn = page.get_by_role("button", name="Save").filter(has_text="draft")

# Avoid: brittle CSS class, replicated elsewhere
bad = page.locator(".btn-primary.header-save")

# Avoid: XPath / DOM hierarchy
bad = page.locator("xpath=//div[contains(@class,'save-row')]//button")

# Acceptable fallback (justified): markdown-to-HTML output we don't control
widget = page.locator("[data-widget-id='price-card']")
```

- **Text locators** (`get_by_text`) match substrings by default and can match multiple elements. Prefer them for verifying visible content, not as a primary interaction locator.

### Locator strings as class variables

- **Every fixed locator string must be a class variable in the page object** — never inline in a method body. The only exception is a runtime/dynamic argument (e.g. `location` passed into `selectYourStore(location)` to fill an address search). This keeps each selector defined exactly once, in one place.
- **Name the variable by the locator kind it feeds:**
  - `get_by_test_id("cart-total")` → `cartTotalTestId` (suffix `TestId`)
  - `get_by_role(name="Sign In")`, `get_by_label("Email")`, `get_by_text("Delivery to")`, `get_by_placeholder("Search...")`, `get_by_title("...")` → `signInText`, `emailText`, `deliveryToTriggerText`, `searchBarText` (suffix `Text`)
  - CSS/XPath passed to `locator("...")` → `productCardLocator`, `sortRadioLocator` (suffix `Locator`)

```python
# Bad: locator strings inline in method bodies, duplicated everywhere
async def clickSignIn(self):
    await self.page.get_by_role("button", name="Login").click()

# Good: class variables, named by locator kind
class LoginPage(BasePage):
    signInText = "Login"
    cartTotalTestId = "cart-total"
    productCardLocator = "div[data-item-card='true']"

    async def clickSignIn(self):
        await self.page.get_by_role("button", name=self.signInText).click()
```

- **When a class variable exists for a locator string, the locator itself must be an instance property in `__init__`** — not a method that returns a locator. Methods add unnecessary indirection when there's no dynamic logic.

```python
# Bad: method returns locator — no benefit over instance property
class ProductPage(BasePage):
    productsSectionText = "Products"

    def productsSection(self) -> Locator:
        return self.page.get_by_role("button", name=self.productsSectionText)

# Good: instance property in __init__
class ProductPage(BasePage):
    productsSectionText = "Products"

    def __init__(self, page: Page) -> None:
        super().__init__(page)
        self.productsSection = page.get_by_role("button", name=self.productsSectionText)
```

- The only inline strings allowed are dynamic values resolved at call time (function parameters, values built from them).

## 2. Auto-waiting & assertions

- **Rely on Playwright auto-wait. Never `time.sleep()`.** Every action (`click`, `fill`) already waits for the element to be actionable. Sleeps mask flakiness and slow the suite.
- **Assert on state, not existence.** Prefer `expect(...).to_be_visible()`, `to_have_text()`, `to_have_value()`, `to_be_attached()` over raw boolean checks or asserting an element merely exists.

```python
# Bad: boolean check is synchronous — races with rendering, and passes
# just because the element exists, even if it's hidden or empty.
assert page.get_by_test_id("total").is_visible()
assert page.get_by_test_id("total").inner_text() == "$45.00"

# Bad: existence is not behavior. The banner may be in the DOM but hidden.
assert page.get_by_role("alert").count() > 0

# Good: web-first assertion — auto-retries until the state holds.
expect(page.get_by_role("alert")).to_be_visible()
expect(page.get_by_test_id("total")).to_have_text("$45.00")
expect(page.get_by_role("textbox", name="Email")).to_have_value("user@example.com")
```

- **`expect()` polls automatically** until the assertion passes or the timeout hits. Use it instead of hand-rolled retry loops or `wait_for_selector`.

```python
import re
from playwright.sync_api import expect

expect(page.get_by_role("heading", name="Order confirmed")).to_be_visible()
expect(page.get_by_test_id("total")).to_have_text("$45.00")
expect(page).to_have_url(re.compile(r"/checkout/success"))
```

- **Set timeouts deliberately.** Pass `timeout=` only where the default (5s) is genuinely wrong for slow interactions — not to paper over flaky selectors.

### Provable assertions (mutation check)

An assertion that has never been observed to fail provides no evidence. Tests — human- or LLM-authored — drift toward assertions that pass regardless of the underlying behavior, no better than `expect(True).to_be_truthy()`.

Before treating a new assertion as finished, prove it can go red:

1. Temporarily invert the expected condition, or break the state it depends on — intercept/alter a response with `page.route()`, remove a required fixture, or stub out the app behavior under test.
2. Run the test once and confirm it fails for the expected reason.
3. Revert the break and confirm it passes again.

This is a one-time proof during authoring, not a permanent step. Never ship a test that deliberately breaks its own app.

This matters most for negative assertions. `expect(locator).not_to_be_visible()` passes just as happily when the element is genuinely absent as when the locator itself is wrong — a typo'd role or name. A broken selector and a correct negative assertion are indistinguishable. A negative assertion is only trustworthy once you've confirmed, at least once, that the same locator resolves when the element **is** present. Otherwise the test can never catch the negative case it was written to guard — it would pass silently forever.

```python
# Mutation-checked negative assertion
# 1) Prove the locator resolves when the element IS present:
expect(page.get_by_role("dialog", name="Confirm")).to_be_visible()
# 2) Perform the action that removes it, then:
expect(page.get_by_role("dialog", name="Confirm")).not_to_be_visible()

# Mutation check during authoring: break the happy path to prove an assertion can fail
page.route("**/api/cart", lambda route: route.abort())
expect(page.get_by_test_id("cart-total")).to_have_text("$0.00")
```

## 3. Interactions & async patterns

- **Always `await`** `fill`, `click`, `goto`, `expect_popup`, etc. Forgetting `await` silently no-ops the interaction and yields brittle tests.
- **Use `async with page.expect_popup()`** for popups/windows opened by a click, and `page.expect_navigation()` (or `async with page.expect_navigation():`) when an action triggers a navigation that matters to the next step:

```python
async with page.expect_popup() as popup_info:
    await page.get_by_role("button", name="Open directions").click()
popup = await popup_info.value
```

- **Strict-mode violations** (action would match multiple elements) are a signal, not a bug to silence. Resolve them by narrowing the accessible name, adding `.filter(...)`, or choosing `.first` / `.nth(n)` deliberately — and note *why* one element is the intended target.
- **Query locators fresh.** A locator is lazily resolved on every action, so store and reuse the same locator object instead of re-finding elements. Avoid caching page objects across navigations that replace the DOM.

## 4. Page Object Model structure

- **One class per page or significant section**, exposing behaviors, not driver details.
- **Base page class owns `self.page`** (and shared helpers like `goto`). Subclasses add page-specific locators and methods.
- **Locators as attributes; behaviors as methods.** Define locators once in the constructor (or as class attributes) so a selector lives in exactly one place.
- **Locators referencing class variables must be instance properties.** When a page object has a class variable for a locator string (e.g. `signInText = "Sign In"`), the corresponding locator must be an instance property in `__init__` (e.g. `self.sign_in = page.get_by_role(...)`), not another class variable or inline reference.

```python
from playwright.async_api import Page


class BasePage:
    def __init__(self, page: Page) -> None:
        self.page = page

    async def go_to(self, url: str) -> None:
        await self.page.goto(url)


class LoginPage(BasePage):
    emailText = "Email"
    passwordText = "Password"
    signInText = "Sign In"

    def __init__(self, page: Page) -> None:
        super().__init__(page)
        self.email = page.get_by_role("textbox", name=self.emailText)
        self.password = page.get_by_role("textbox", name=self.passwordText)
        self.sign_in = page.get_by_role("button", name=self.signInText)

    async def login(self, email: str, password: str) -> None:
        await self.email.fill(email)
        await self.password.fill(password)
        await self.sign_in.click()
```

- **Name locators and methods consistently** — match the house style already used in the codebase (e.g. `camelCase` attributes/methods if that is the convention). Consistency matters more than the specific style.
- **Keep selectors out of test bodies.** Tests should read as user intent ("log in", "add to cart"), not as selector soup.
- **Adding new locators to existing page objects:** Add the locator string as a class variable (following `Text`/`TestId`/`Locator` naming), then add the locator as an instance property in `__init__`.

```python
# Existing page object — adding a new button locator
class ProductPage(BasePage):
    # Existing class variables...
    signInText = "Sign In"

    # New locator string
    addToListBtnText = "Add to List"

    def __init__(self, page: Page) -> None:
        super().__init__(page)
        # Existing locators...
        self.sign_in = page.get_by_role("button", name=self.signInText)

        # New locator reference
        self.addToListButton = page.get_by_role("button", name=self.addToListBtnText)
```

### Assertions in page objects: fine as intermediate steps, not as final destinations

- **The final assertion that proves a test scenario belongs in the test, not buried in a page object.** A page object method should not *be* the verification the test is trying to make.
- **Avoid one-line `verify*`/`assert*` helpers that inline an `expect`.** They couple the page object to a fixed assertion and hide the actual expectation inside a helper, so tests read as `await page.verifyCategory("Fresh Beef")` with no idea what is being checked. Callers can't reuse the same check with different expectations (visible vs. attached, text vs. count), and a `verify*` helper silently swallows the "what" of the check.
- **Return the locator or state instead, and let the test assert:**

```python
# Bad: inline expect inside the page object — test can't reuse or vary the check
async def verifyCategory(self, name: str = "Fresh Beef"):
    await expect(
        self.page.get_by_role("heading", level=1, name=name)
    ).to_be_visible()

# Good: page object returns the locator; the test owns the assertion
def category_heading(self, name: str = "Fresh Beef"):
    return self.page.get_by_role("heading", level=1, name=name)

# in the test:
await expect(page.category_heading("Fresh Beef")).to_be_visible()
```

- **It IS acceptable to `assert`/`expect` inside a page object when the check is an intermediate synchronization point, not the final destination.** Multi-step flows often need to confirm one stage completed before acting on the next — e.g. a `wait_until_loaded()`, or waiting for a confirm dialog / result list to appear inside a helper before returning its data. That's legitimately part of the page object's behavior. The line is: the page object may assert on *its own* intermediate state to keep the flow correct, but the test still owns the assertion that proves the scenario's outcome.
- **If a page object genuinely needs to report state (not assert on it), return a value or bool** — e.g. `async def is_loaded(self) -> bool: return await self.page.get_by_role("heading", level=1, name=self.name).is_visible()`. Naming such methods `is_*`/`has_*` signals "returns a bool" rather than "asserts".
- **Tests should read as user intent.** `await page.select_store("94501")` that internally waits for the store picker is fine; a test whose only meaningful step is `await page.verify_category("Fresh Beef")` hides the assertion and should be split into a locator/state method plus a real test assertion.

## 5. Review & refactor checklist

Use when reviewing new code or refactoring legacy tests (Selenium, `time.sleep`, raw CSS/XPath).

- [ ] Every locator is justified against the priority ladder (role → label → testid/text → placeholder/title → CSS/XPath).
- [ ] No CSS classes, XPaths, or DOM-hierarchy chaining without a comment explaining why the higher-priority strategies failed.
- [ ] No `time.sleep`, `wait_for_selector`, or raw Selenium-style element lookups remain.
- [ ] Every interaction is `await`-ed; async page objects are used (not sync driver calls).
- [ ] Assertions verify behavior/state (`to_be_visible`, `to_have_text`, URL), not internal markup or exact CSS classes.
- [ ] No `expect(...)` as the *final destination* inside page objects — intermediate synchronization assertions are OK; one-line `verify*`/`assert*` helpers that hide the scenario's final assertion are not (tests own those).
- [ ] No duplicated inline selectors — each locator is defined once.
- [ ] No inline locator strings in method bodies — every non-dynamic locator value is a class variable following the naming conventions (`TestId` suffix for test-ids, `Text` suffix for accessible-name/label/placeholder/title values, `Locator` suffix for CSS/XPath).
- [ ] New locators added to existing page objects follow the two-step pattern: class variable for the string + instance property in `__init__`.
- [ ] Locators referencing class variables are instance properties in `__init__`, not methods that return locators.
- [ ] Popup/navigation flows use `expect_popup` / `expect_navigation`.
- [ ] Strict-mode `?`/`.first` usages are deliberate and justified.
- [ ] New assertions have been proven to fail under a deliberate break, then confirmed to pass again (mutation check).
- [ ] Negative assertions (`.not_to_be_visible`, `to_have_count(0)`, etc.) are backed by a confirmed case where the same locator resolves when the element is present.
- [ ] Tests read as user intent through page-object methods, not selector soup.

### Refactor process

1. Inventory locators and classify each against the priority ladder.
2. Swap locators one at a time, preferring role-based queries; verify each swap against the running app before moving on.
3. Move inline selectors into page objects as class attributes following the naming conventions (`TestId`/`Text`/`Locator` suffixes).
4. Re-run the suite and remove any leftover waits/assertion shims.
