---
name: selenium-python-best-practices
description: Use when the user asks to CREATE a new Selenium Python page object, or UPDATE / REFACTOR an existing Selenium page object. Covers locator strategy, page object model structure, explicit waits, and behavior vs. assertion patterns.
---

# Selenium Python Page Object Best Practices

Standards for writing, reviewing, and refactoring **Selenium** (not Playwright) Python page objects. Apply these rules whenever creating a new page object, updating an existing one, or refactoring legacy Selenium code.

This skill is the Selenium counterpart to `playwright-python-best-practices`. It targets Selenium's `By` / `find_element` / `WebDriverWait` / `expected_conditions` API and its locator strategy guidance.

## 1. Locator strategy

Base the priority ladder on Selenium's guidance: https://www.selenium.dev/documentation/test_practices/encouraged/locators/

### Priority ladder

Choose a locator strategy in this order. Only drop to a lower rung when the higher strategies cannot express the element cleanly.

1. `By.ID` — unique, consistent, and predictable IDs
2. `By.CSS_SELECTOR` — well-written CSS when no unique ID exists
3. `By.XPATH` — flexible, but complex syntax, hard to debug, and slower (last resort)

### Rules

- **Prefer IDs when available, unique, and consistently predictable.** They work quickly and skip the expensive DOM traversal that other strategies require.
- **Prefer CSS over XPath.** Selenium's docs describe XPath as "quite slow" and "frequently difficult to debug." Use XPath only when CSS cannot express the relationship, and add a brief comment explaining why.
- **Keep locators compact and readable.** Every additional step of DOM traversal costs a round-trip; narrow the search scope to the smallest stable anchor.
- **Add comments when dropping to a lower rung.** If you fall back to XPath or a DOM-hierarchy selector, note *why* the higher-priority strategies failed.
- **Add `data-*` / test attributes when you control the DOM.** A stable `[data-testid=...]` or `[data-widget-id=...]` attribute is far more resilient than structural position. When the team owns a page, prefer adding such attributes over fighting the markup.

### Discouraged strategies

- **`By.LINK_TEXT` / `By.PARTIAL_LINK_TEXT`** — only work on link elements, and internally call down to `querySelectorAll`.
- **`By.TAG_NAME` alone** — there are frequently multiple elements of the same tag; only useful with `find_elements()` when returning a collection.
- **Brittle absolute XPaths.** Avoid long positional XPaths like `//*[@id="pageContent"]/div/div[2]/ul/li[29]/a` — they break on the smallest DOM change. Rewrite them using features or text rather than position (see the before/after below).

```python
# Bad: brittle positional XPath — breaks on any DOM reorder
videoGameCategoryXpath = (By.XPATH, '//*[@id="pageContent"]/div/div[2]/ul/li[29]/a')

# Good: feature-/text-based, stable to reordering
videoGameCategoryXpath = (By.XPATH, '//a[.//span[text()="Video Games"]]')
```

- **Disambiguate with filters / attributes, not hierarchy depth.** Prefer scoping to a stable container then narrowing with attributes or text over long parent→child chains.

## 2. Locator management in page objects

- **Every fixed locator must be a class variable** — a `(By.X, "...")` tuple declared once at class scope. Never inline a locator in a method body. The only exception is a runtime/dynamic argument (e.g. a filter name or search query passed into a method to build the locator).
- **Suffix the class variable name with the locator type it represents** — mirror the `By` strategy constant: `Id` for `By.ID`, `Selector` for `By.CSS_SELECTOR`, `Xpath` for `By.XPATH`, and the matching constant suffix for other strategies (`Class`, `Name`, `LinkText`, `Tag`). The leading part of the name is a readable description of the element:

```python
# Bad: locator string inline in a method body, duplicated everywhere
def clickAcceptCookies(self):
    btn = self.wait.until(EC.element_to_be_clickable((By.ID, "onetrust-accept-btn-handler")))
    btn.click()

# Good: class variable tuples, suffixed with the locator type
class SafewaySearch(BasePageSelenium):
    acceptCookieBtnLocatorId = (By.ID, "onetrust-accept-btn-handler")
    activePageCssSelector = (By.CSS_SELECTOR, 'button[data-active="true"][aria-current="page"]')
    shoppingListTextXpath = (By.XPATH, "//p[text()='Shopping List']")
```

- **Retrieve elements through the base `wait`, not bare `find_element`.** Use `self.wait.until(<EC>(locator))` so the element is guaranteed present/actionable before you touch it (see §4).

```python
class MainPage(BasePageSelenium):
    dealCardCssSelector = (By.CSS_SELECTOR, "[data-catalog-item='DealCard']")
    viewAllCategoriesBtnXpath = (By.XPATH, '//a[contains(@class, "slickdealsHeaderDropdownItem__link") and .//span[text()="View All Categories"]]')

    def get_deals(self):
        return self.wait.until(EC.presence_of_all_elements_located(self.dealCardCssSelector))

    def clickViewAllCategories(self):
        btn = self.wait.until(EC.element_to_be_clickable(self.viewAllCategoriesBtnXpath))
        ActionChains(self.driver).scroll_to_element(btn).perform()
        btn.click()
```

- **The only inline strings allowed** are dynamic values resolved at call time (function parameters, values built from them).

### Adding a new locator to an existing page object

Add the locator as a class variable tuple suffixed with its locator type, then use it inside methods:

```python
class ProductPage(BasePageSelenium):
    # Existing locators...
    addToCartBtnCssSelector = (By.CSS_SELECTOR, "[data-add-to-cart='true']")

    def clickAddToCart(self):
        btn = self.wait.until(EC.element_to_be_clickable(self.addToCartBtnCssSelector))
        btn.click()
```

## 3. Base page structure

- **One class per page or significant section**, exposing behaviors, not driver details.
- **The base page class owns `self.driver` and `self.wait`** and shared helpers; subclasses add page-specific locators and methods.

```python
# shared/BasePage.py
from selenium.webdriver.chrome.webdriver import WebDriver
from selenium.webdriver.remote.webelement import WebElement
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class BasePageSelenium:
    BASE_TIMEOUT = 10

    def __init__(self, driver: WebDriver):
        self.driver = driver
        self.wait = WebDriverWait(driver, self.BASE_TIMEOUT)

    def getElement(self, selector, *, condition=EC.visibility_of_element_located) -> WebElement:
        return self.wait.until(condition(selector))
```

- **When writing a new page, inherit `BasePageSelenium`** (from `shared.BasePage`) and call `super().__init__(driver)`. Do not re-create `driver`/`wait` in every page.
- **Name methods as behaviors** (`clickViewAllCategories`, `acceptCookies`, `searchForProduct`), not as raw driver operations.
- **Match the house style already in the codebase** for naming (the existing POMs use `camelCase` methods/attributes). Consistency matters more than the specific style.
- **Keep selectors out of test bodies.** Tests should read as user intent, not selector soup.

## 4. Explicit waits

- **Never use `time.sleep()`.** It masks flakiness and slows the suite. Instead use explicit `WebDriverWait` with the right `expected_condition`.
- **Choose the EC that matches your intent**, not a one-size-fits-all visibility check:

| Intent | Expected condition |
|---|---|
| Element present and rendered | `EC.visibility_of_element_located` |
| Element ready to receive a click | `EC.element_to_be_clickable` |
| Multiple elements present | `EC.presence_of_all_elements_located` |
| Any element from a list present | `EC.presence_of_any_element_located` |
| Text present in an element | `EC.text_to_be_present_in_element` |

```python
# Bad: fixed sleep — slow and flaky
time.sleep(5)
btn.click()

# Bad: no wait, may raise NoSuchElementException / not be actionable
self.driver.find_element(By.ID, "save").click()

# Good: wait for the precise state you need
self.wait.until(EC.element_to_be_clickable(self.saveBtnId)).click()
```

- **Assert on state, not existence.** Prefer an EC that confirms the element is actually usable (`element_to_be_clickable`, `visibility_of_element_located`) over a bare `presence_of_element_located`, which passes as soon as the element is in the DOM even if hidden or disabled.
- **Do not mix `implicitly_wait` with explicit `WebDriverWait`** in the same page object unless intended — implicit waits apply globally to every `find_element` and can interact badly with explicit-EC retries. Rely on the explicit `WebDriverWait` from the base page.
- **Only pass a custom `WebDriverWait` timeout where a non-default value is genuinely warranted** (e.g. a slow third-party platform like Grocery Outlet's Instacart), not to paper over a bad selector.

## 5. Behavior vs. assertion

- **Page objects expose behavior and return state; the test owns the final assertion.** A page object method should not *be* the verification the test is trying to make.
- **Return elements, texts, or parsed data** and let the test assert:

```python
# Good: page object returns elements; the test decides what to assert
def get_deals(self):
    return self.wait.until(EC.presence_of_all_elements_located(self.dealCardCssSelector))

# Good: returns a bool for a state query
def is_loaded(self) -> bool:
    return self.wait.until(EC.presence_of_element_located(self.headingCssSelector)).is_displayed()
```

- **Avoid one-line `verify*`/`assert*` helpers** that hard-code an assertion. They hide the expectation inside the helper so tests read as `page.verifyCategory("Fresh Beef")` with no idea what's being checked, and callers can't vary the check.
- **It IS acceptable to `assert`/`wait` inside a page object when it's an intermediate synchronization point**, not the final destination. Multi-step flows often need to confirm one stage completed before acting on the next — e.g. a `wait_until_loaded()`, or waiting for a confirm dialog / result list before returning data. The line: the page object may wait on *its own* intermediate state to keep the flow correct, but the test owns the assertion that proves the scenario's outcome.

```python
def applyFilter(self, filter_name: str):
    checkbox = self.wait.until(EC.element_to_be_clickable(self.filterCheckboxLocatorId))
    checkbox.click()
    # wait for the applied-filters container to render before returning (intermediate sync)
    self.wait.until(EC.visibility_of_element_located(self.appliedFiltersCssSelector))
    return AppliedList(self.driver)
```

## 6. Verify a new page object against the live page

After creating (or updating) a page object, **prove the locators actually resolve before moving on.** A page object that reads cleanly but times out on `NoSuchElementException` is unverified code. Every locator must be validated against the real page it targets.

- **Exercise every locator and method against the live page** promptly — navigate with the driver, then confirm each locator resolves and each method performs its behavior without raising `TimeoutException` / `NoSuchElementException`. Do not wait until the full suite runs.
- **Drive the page object directly** in a quick throwaway check (or a new test) to smoke-test it:

```python
from selenium import webdriver
from pages.ProductPage import ProductPage

driver = webdriver.Chrome()
try:
    driver.get("https://www.example.com/deals")
    page = ProductPage(driver)

    # Locator sanity: each resolves to a real element
    assert page.wait.until(EC.presence_of_element_located(page.addToCartBtnCssSelector))

    # Method sanity: each behavior performs against the real DOM
    page.clickAddToCart()
    assert page.wait.until(EC.visibility_of_element_located(page.cartBadgeId))
finally:
    driver.quit()
```

- **Prove each locator uniquely matches the intended element.** A locator that resolves to multiple elements (e.g. a class selector matching related cards) will silently interact with the wrong one. Confirm the match count and that the returned element is the target.
- **Verify state-returning methods return what the page shows** — parsed price/deal data, visible text, selected state — not just that a method ran without error.
- **Re-verify after leaving and re-entering the page.** Stale-element and re-render issues only surface when the DOM is rebuilt; a locator validated once may still go stale on re-navigation (see §5 on re-querying elements).
- **Fix broken locators against the ladder, not with sleeps.** If a locator times out, inspect the live DOM and rewrite the selector per §1 (stable ID / data attribute first). Do not paper over a failing locator with `time.sleep` or a longer timeout.
- **When asserting during verification, mirror the behavior/assertion split in §5:** the throwaway check may assert as an intermediate step, but the locators and methods you keep should still return state for the real tests to assert against.

### Verifying locators before keeping them

- Use DevTools to confirm the locator resolves **once** and matches the intended element in the live DOM (right-click → Copy selector, or `$` in the console) before committing it to the class variable.
- For dynamic/parameterized locators (built from a method argument like a filter name), verify the resolved locator against a couple of representative values, not just one.

## 7. Review & refactor checklist

Use when reviewing new code or refactoring legacy tests / page objects.

- [ ] Every locator is justified against the priority ladder (ID → CSS → XPath).
- [ ] Every locator has been exercised against the live page and resolves to the intended element (uniquely — not matching multiple unrelated elements).
- [ ] Every page-object method has been smoke-tested on the live page (navigating + calling each one) and performs its behavior without `TimeoutException` / `NoSuchElementException`.
- [ ] State-returning methods were checked against real page content, not just confirmed to run without error.
- [ ] No long positional/absolute XPaths without a comment explaining why a stable alternative failed.
- [ ] No `By.LINK_TEXT` / `By.PARTIAL_LINK_TEXT` / bare `By.TAG_NAME` without justification.
- [ ] No `time.sleep`; interactions use explicit `WebDriverWait` with an intent-appropriate EC.
- [ ] No bare `find_element` without an explicit wait where the element must be present/actionable.
- [ ] No inline locator strings in method bodies — every non-dynamic locator is a class variable tuple suffixed with its locator type (`Id` / `Selector` / `Xpath` / other `By` constant suffix).
- [ ] No duplicated inline selectors — each locator is defined exactly once.
- [ ] New locators added to existing page objects follow the class-variable pattern (tuple + locator-type suffix), not inline definitions.
- [ ] Page inherits the existing `BasePageSelenium` and reuses `self.driver` / `self.wait` rather than recreating them.
- [ ] Page objects expose behaviors and return state; the test owns the final assertion. No `verify*`/`assert*` helpers that hide the scenario's final assertion.
- [ ] Naming matches the codebase house style (camelCase methods/attributes like the existing POMs).
- [ ] Tests read as user intent through page-object methods, not selector soup.

### Refactor process

1. **Inventory** existing inline selectors / bare `find_element` calls across the page object.
2. **Classify** each against the priority ladder — promote to a stable ID/data attribute where possible, scoped CSS next, avoid XPath unless necessary.
3. **Move** the selectors into class variables as `(By.X, "...")` tuples with locator-type suffixes (`Id` / `Selector` / `Xpath`), and route retrieval through `self.wait.until(...)`.
4. **Swap one at a time** and verify each against the running application before moving on.
5. **Re-run** the suite and remove any leftover sleeps, duplicate selectors, or assertion shims.
