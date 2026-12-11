---
name: create-appium-po
description: Use when the user asks to CREATE a new Appium Python page object, or UPDATE / REFACTOR an existing Appium page object, POM, or screen object. Covers AppiumBy locator strategy, Android UiAutomator / iOS predicate & class chain, explicit waits, mobile gestures, context switching, and behavior vs. assertion patterns.
---

# Creating Appium Python Page Objects

Standards for writing, reviewing, and refactoring **Appium** (Python client, Appium 2.x) page objects. Apply these rules whenever creating a new page object, updating an existing one, or refactoring legacy Appium code.

This skill is the Appium counterpart to `selenium-python-best-practices`. Appium drives the Selenium WebDriver protocol, so the wait and page-object fundamentals carry over — but **native apps are not the DOM**. There is no CSS selector, `AppiumBy` replaces the removed `MobileBy`, and locator strategy is platform-specific. Use the Appium-specific guidance below, not the browser guidance.

## 1. Locator strategy

Appium's native locator guidance: https://appium.io/docs/en/latest/guides/locators/

### Priority ladder

Choose a locator strategy in this order. Only drop to a lower rung when the higher strategies cannot express the element cleanly. The top of the ladder differs by platform.

**Android** — inspect the element's XML first and use its `resource-id` when present:

1. **`AppiumBy.ID`** — use the XML element's `resource-id` attribute whenever it exists, is non-empty, and is not auto-generated. This is the **first choice on Android**.
2. **`AppiumBy.ACCESSIBILITY_ID`** — Android `content-desc`. Use when the element has no usable `resource-id`.
3. **`AppiumBy.ANDROID_UIAUTOMATOR`** (`new UiSelector()...`) — native selector for text/attribute matching when neither ID nor accessibility ID is usable.
4. **`AppiumBy.XPATH`** — flexible but slow, brittle, and hard to debug. Last resort. Use only when the strategies above cannot express the relationship, and add a comment explaining why.
5. **`AppiumBy.CLASS_NAME`** — rarely unique; only useful with `find_elements()` for a collection (e.g. all cells in a table).

**iOS** — no `resource-id`; start with the accessibility identifier:

1. **`AppiumBy.ACCESSIBILITY_ID`** — iOS accessibility identifier/label; the closest thing to a stable test ID.
2. **`AppiumBy.ID`** — iOS `name`. Fast and stable when unique and not auto-generated.
3. **Platform-native selectors** — `AppiumBy.IOS_PREDICATE` (`label == "..."`) or `AppiumBy.IOS_CLASS_CHAIN` (`**/XCUIElementTypeButton[...]`). Powerful and fast; keep selectors text/attribute-based.
4. **`AppiumBy.XPATH`** — last resort, as above.
5. **`AppiumBy.CLASS_NAME`** — collection-only, as above.

### Rules

- **On Android, check for `resource-id` first.** If the XML element exposes a usable `resource-id`, use `AppiumBy.ID` before any other strategy. Fall back to `content-desc` / accessibility ID only when `resource-id` is missing, empty, or generated.
- **On iOS, prefer the accessibility identifier over `name`.** Use `AppiumBy.ID` when the accessibility identifier is not available.
- **Prefer stable IDs / accessibility IDs over text and XPath.** They survive layout and copy changes and are usually the intended automation hooks.
- **Prefer native selectors over XPath.** UiAutomator and iOS predicate/class-chain are evaluated on-device, are far faster, and produce clearer failures than XPath.
- **Match text exactly, then fall back to `contains`.** Prefer `new UiSelector().text("Sign In")` / `label == "Sign In"`; only use `textContains` / `CONTAINS` when the text is dynamic.
- **Do not hardcode coordinates.** `tap([x, y])` and absolute screen positions break across devices, densities, and OS versions. Dismiss the keyboard and scroll with the driver instead (see §6).
- **Add `accessibilityIdentifier` / `contentDescription` / `testTag` when you own the app.** A stable test attribute is far more resilient than fighting generated IDs or structural hierarchy.
- **No CSS selectors on native views.** CSS only works inside a webview after switching context (see §6). If you find yourself reaching for CSS, you are probably interacting with a hybrid/webview screen.
- **Avoid long absolute XPaths.** `//android.widget.FrameLayout[1]/android.widget.LinearLayout[2]/...` breaks on the smallest layout change. Rewrite using accessibility labels, resource IDs, text, or a native selector.

```python
# Bad: brittle positional XPath and hardcoded coordinates
settingsItemXpath = (AppiumBy.XPATH, '//android.widget.FrameLayout[1]/android.widget.LinearLayout[2]/android.widget.TextView[4]')
driver.tap([(120, 480)])

# Good: Android resource-id from the XML element is the first choice
settingsItemId = (AppiumBy.ID, "com.example.app:id/settings_item")

# Fallbacks when no usable resource-id exists
settingsItemAccessibilityId = (AppiumBy.ACCESSIBILITY_ID, "Settings")
settingsItemUiAutomator = (AppiumBy.ANDROID_UIAUTOMATOR, 'new UiSelector().text("Settings")')
```

### Android vs iOS

Locators are not shared between platforms. If a page object targets both, either:

- define per-platform locator sets and choose based on `driver.capabilities["platformName"]`, or
- define a platform-neutral base page object and Android/iOS subclasses that override the locators.

Do not mix `ANDROID_UIAUTOMATOR` and `IOS_PREDICATE` in one flat class without a platform branch — it hides which platform each locator belongs to and the wrong strategy fails at runtime.

## 2. Locator management in page objects

- **Every fixed locator must be a class variable** — an `(AppiumBy.X, "...")` tuple declared once at class scope. Never inline a locator in a method body. The only exception is a runtime/dynamic argument (e.g. a product name or search query passed into a method to build the locator).
- **Suffix the class variable name with the locator type it represents.** Mirror the `AppiumBy` strategy constant: `AccessibilityId`, `Id`, `UiAutomator`, `IosPredicate`, `IosClassChain`, `Xpath`, `ClassName`, `Locator`. The leading part is a readable description of the element:

```python
# Bad: locator string inline in a method body, duplicated everywhere
def clickSignIn(self):
    btn = self.wait.until(EC.element_to_be_clickable((AppiumBy.ANDROID_UIAUTOMATOR, 'new UiSelector().text("Sign In")')))
    btn.click()

# Good: class-variable tuples, suffixed with the locator type
class LuckyLoginPage:
    signInButtonUiAutomator = (AppiumBy.ANDROID_UIAUTOMATOR, 'new UiSelector().text("Sign In")')
    emailFieldId = (AppiumBy.ID, "email")
    passwordFieldId = (AppiumBy.ID, "password")
    acceptAllCookiesId = (AppiumBy.ID, "truste-consent-button")
```

- **Retrieve elements through the base wait, not bare `find_element`.** Use `self.wait.until(<EC>(locator))` so the element is guaranteed present/actionable before you touch it (see §4).
- **The only inline strings allowed** are dynamic values resolved at call time (function parameters, or values built from them).

```python
class ProductsPage:
    productCellUiAutomator = (AppiumBy.ANDROID_UIAUTOMATOR, 'new UiSelector().text("Products")')

    def openProduct(self, product_name: str):
        # dynamic query built from the argument is acceptable
        locator = (AppiumBy.ANDROID_UIAUTOMATOR, f'new UiSelector().text("{product_name}")')
        self.wait.until(EC.element_to_be_clickable(locator)).click()
```

### Adding a new locator to an existing page object

Add the locator as a class-variable tuple suffixed with its locator type, then use it inside methods:

```python
class ProductPage:
    # Existing locators...
    addToCartButtonAccessibilityId = (AppiumBy.ACCESSIBILITY_ID, "Add to cart")

    def addToCart(self):
        self.wait.until(EC.element_to_be_clickable(self.addToCartButtonAccessibilityId)).click()
```

## 3. Base page structure

- **One class per screen or significant section**, exposing behaviors, not driver details.
- **A shared base page owns `self.driver` and `self.wait`** and shared helpers; subclasses add screen-specific locators and methods. If the project already injects a pre-built wait (e.g. an `android_web_driver_wait` fixture), match that house style instead of creating a second wait.

```python
# shared/BasePageAppium.py
from appium.webdriver.webdriver import WebDriver
from appium.webdriver.webelement import WebElement
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC


class BasePageAppium:
    BASE_TIMEOUT = 15

    def __init__(self, driver: WebDriver):
        self.driver = driver
        self.wait = WebDriverWait(driver, self.BASE_TIMEOUT)

    def getElement(self, locator, *, condition=EC.visibility_of_element_located) -> WebElement:
        return self.wait.until(condition(locator))
```

- **When writing a new page, inherit the existing base class** and call `super().__init__(driver)`. Do not recreate `driver`/`wait` in every page.
- **If the codebase injects the wait** (common with Appium fixtures), accept `(driver, wait)` in `__init__` and store them — do not instantiate a new `WebDriverWait` per page.
- **Name methods as behaviors** (`clickSignIn`, `acceptCookies`, `searchForProduct`, `openProduct`), not raw driver operations.
- **Match the house style already in the codebase** for naming (existing POMs use `camelCase` methods/attributes). Consistency matters more than the specific style.
- **Keep locators out of test bodies.** Tests should read as user intent, not selector soup.

## 4. Explicit waits

- **Never use `time.sleep()`.** It masks flakiness, slows the suite, and is the most common Appium code smell. Use explicit `WebDriverWait` with the right `expected_condition`.
- **Appium drives the Selenium wait machinery**, so `EC.*` works against the Appium driver — but conditions operate on the *native* element tree. Choose the condition that matches your intent:

| Intent | Expected condition |
|---|---|
| Element present and rendered | `EC.visibility_of_element_located` |
| Element ready to receive a click/tap | `EC.element_to_be_clickable` |
| Multiple elements present | `EC.presence_of_all_elements_located` |
| Text present in an element | `EC.text_to_be_present_in_element` |
| Element goes away (spinner/dialog) | `EC.invisibility_of_element_located` |

```python
# Bad: fixed sleep — slow and flaky
time.sleep(5)
btn.click()

# Bad: no wait, may raise NoSuchElementException / not be actionable
self.driver.find_element(AppiumBy.ID, "save").click()

# Good: wait for the precise state you need
self.wait.until(EC.element_to_be_clickable(self.saveButtonId)).click()
```

- **Assert on state, not existence.** Prefer `element_to_be_clickable` / `visibility_of_element_located` over bare `presence_of_element_located`, which passes as soon as the element is in the hierarchy even if hidden, off-screen, or disabled.
- **Do not mix `implicitly_wait` with explicit `WebDriverWait`.** Implicit waits apply globally to every `find_element` and interact badly with explicit-EC retries. Rely on the explicit wait from the base page.
- **Only pass a custom `WebDriverWait` timeout where a non-default value is genuinely warranted** (e.g. a slow cold start or a media-heavy screen), not to paper over a bad locator.
- **Wait for the app/screen, not just the first element.** After `activate_app` / `start_activity`, wait for a screen-defining element before interacting.

## 5. Behavior vs. assertion

- **Page objects expose behavior and return state; the test owns the final assertion.** A page-object method should not *be* the verification the test is trying to make.
- **Return elements, texts, or parsed data** and let the test assert:

```python
# Good: page object returns elements; the test decides what to assert
def getProductNames(self):
    cells = self.wait.until(EC.presence_of_all_elements_located(self.productCellUiAutomator))
    return [cell.text for cell in cells]

# Good: returns a bool for a state query
def isLoaded(self) -> bool:
    return self.wait.until(EC.presence_of_element_located(self.headingAccessibilityId)).is_displayed()
```

- **Avoid one-line `verify*`/`assert*` helpers** that hard-code an assertion. They hide the expectation inside the helper so tests read as `page.verifyProduct("Shoes")` with no idea what's being checked, and callers cannot vary the check.
- **It IS acceptable to `assert`/`wait` inside a page object when it is an intermediate synchronization point**, not the final destination. Multi-step flows often need to confirm one stage completed before acting on the next — e.g. a `waitUntilLoaded()`, or waiting for a permission dialog / result list before returning data. The line: the page object may wait on *its own* intermediate state to keep the flow correct, but the test owns the assertion that proves the scenario's outcome.

```python
def openProduct(self, product_name: str):
    locator = (AppiumBy.ANDROID_UIAUTOMATOR, f'new UiSelector().text("{product_name}")')
    self.wait.until(EC.element_to_be_clickable(locator)).click()
    # wait for the product screen to render before returning (intermediate sync)
    self.wait.until(EC.visibility_of_element_located(self.addToCartButtonAccessibilityId))
    return ProductPage(self.driver)
```

## 6. Appium-specific interactions

### Native gestures

Prefer Appium's mobile commands and `ActionChains` over raw taps/swipes with coordinates.

```python
from selenium.webdriver.common.actions.action_builder import ActionBuilder
from selenium.webdriver.common.actions.pointer_input import PointerInput

# Tap an element (preferred over tap by coordinates)
self.wait.until(EC.element_to_be_clickable(self.menuButtonAccessibilityId)).click()


# Swipe using W3C actions
def swipeUp(self, duration_ms: int = 400):
    size = self.driver.get_window_size()
    start_x = size["width"] // 2
    start_y = int(size["height"] * 0.8)
    end_y = int(size["height"] * 0.3)

    finger = PointerInput("touch", "finger")
    actions = ActionBuilder(self.driver, mouse=finger)
    actions.pointer_action.move_to_location(start_x, start_y)
    actions.pointer_action.pointer_down()
    actions.pointer_action.pause(duration_ms / 1000)
    actions.pointer_action.move_to_location(start_x, end_y)
    actions.pointer_action.release()
    actions.perform()
```

- **Android scrolling:** prefer `ANDROID_UIAUTOMATOR` with `UiScrollable` / `scrollIntoView` over coordinate swipes. It is deterministic and needs no screen math:

```python
scrollToSettingsUiAutomator = (
    AppiumBy.ANDROID_UIAUTOMATOR,
    'new UiScrollable(new UiSelector().scrollable(true))'
    '.scrollIntoView(new UiSelector().text("Settings"))',
)
```

- **iOS scrolling:** use `driver.execute_script("mobile: scroll", {"direction": "down"})` or a label-based `IOS_PREDICATE` after scrolling, rather than fixed swipe counts.
- **Dismiss the keyboard** with `driver.hide_keyboard()` (guard it — it raises on iOS when no keyboard is shown) before tapping elements it may cover.

### Context switching (hybrid apps)

```python
def switchToWebview(self):
    webview = next(c for c in self.driver.contexts if c.startswith("WEBVIEW"))
    self.driver.switch_to.context(webview)

def switchToNative(self):
    self.driver.switch_to.context("NATIVE_APP")
```

- **Switch back to `NATIVE_APP` when done.** Leaving the driver in a webview is a classic source of "element not found" failures on the next native step.
- **Inside a webview, web locators apply** — CSS/XPath against the webview DOM become valid. Keep that switching logic in the page object, not the test.
- **Wait for the webview context to appear** (`WebDriverWait(driver, timeout).until(lambda d: len(d.contexts) > 1)`) before switching; context creation is async and racing it causes flakiness.

### App lifecycle

- Use `driver.activate_app(package)`, `driver.terminate_app(package)`, and `driver.start_activity(package, activity)` rather than relaunching the whole session when a test only needs to foreground or restart the app.
- Deep links can be opened with `driver.get(url)` when the app handles them; otherwise use `start_activity` with intent extras.
- Never use `driver.reset()` inside a page object — reset is a suite/test concern.

## 7. Verify a new page object against the live app

After creating (or updating) a page object, **prove the locators actually resolve before moving on.** A page object that reads cleanly but times out on `NoSuchElementException` is unverified code. Every locator must be validated against the running app on the target device/emulator.

- **Exercise every locator and method against the live app** promptly — launch the app, then confirm each locator resolves and each method performs its behavior without raising `TimeoutException` / `NoSuchElementException`. Do not wait until the full suite runs.
- **Drive the page object directly** in a quick throwaway check (or a new test) to smoke-test it. Include any prerequisite steps needed to reach the screen under test (e.g., dismiss onboarding/notifications, accept cookies, sign in, or navigate tabs) before exercising the target page object:

```python
from appium import webdriver
from appium.options.android import UiAutomator2Options
from selenium.webdriver.support import expected_conditions as EC

from pages.LoginPage import LoginPage
from pages.NotificationPage import NotificationPage
from pages.ProductsPage import ProductsPage

driver = webdriver.Remote(
    "http://localhost:4723",
    options=UiAutomator2Options().load_capabilities(
        {
            "platformName": "Android",
            "automationName": "uiautomator2",
            "appPackage": "...",
            "appActivity": "...",
        }
    ),
)
try:
    # 1. Arrange: reach the screen under test using the existing page objects.
    notification_page = NotificationPage(driver)
    if notification_page.isVisible():
        notification_page.clickNotNow()

    login_page = LoginPage(driver)
    login_page.clickSignInLanding()
    login_page.acceptAllCookies()
    login_page.fillLoginCredentials("user@example.com", "password")

    # 2. Act/verify: exercise the page object being validated.
    products_page = ProductsPage(driver)
    products_page.waitUntilLoaded()

    # Locator sanity: each resolves to a real element
    assert products_page.wait.until(
        EC.presence_of_element_located(products_page.productCellUiAutomator)
    )

    # Method sanity: each behavior performs against the real screen
    product_names = products_page.getProductNames()
    assert product_names, "Expected at least one product"

    # Uniqueness sanity: the locator matches the intended element once
    assert len(driver.find_elements(*products_page.searchFieldId)) == 1
finally:
    driver.quit()
```

- **Prove each locator uniquely matches the intended element.** A locator that resolves to multiple elements (e.g. a text selector matching several labels) will silently interact with the wrong one. Check `len(driver.find_elements(*locator))` and confirm the returned element is the target.
- **Verify state-returning methods return what the screen shows** — parsed labels, prices, selected state — not just that a method ran without error.
- **Re-verify after leaving and re-entering the screen.** Stale-element and re-render issues only surface when the view hierarchy is rebuilt; a locator validated once may still go stale on re-navigation.
- **Verify on both platforms if the page object claims cross-platform support.** Android and iOS expose different hierarchies; a selector that works on one often fails on the other.
- **Fix broken locators against the ladder, not with sleeps.** If a locator times out, inspect the live hierarchy and rewrite the selector per §1 (on Android, `resource-id` → accessibility ID → native selector; on iOS, accessibility ID → `name` → native selector). Do not paper over a failing locator with `time.sleep` or a longer timeout.
- **Map the prerequisite path before writing the check.** List every screen/action needed to reach the target (onboarding, permission/notification prompts, cookie consent, sign-in, tab navigation) and include those steps in the throwaway script.
- **Reuse the existing page objects for prerequisites.** Do not re-implement raw locators in the throwaway script; this also smoke-tests the prerequisite pages.
- **Keep prerequisites repeatable.** Use a dedicated test account, pass credentials via environment variables (never commit them), and reset state (`terminate_app` / clear data / log out) between runs instead of depending on a previous run.
- **Treat prerequisite steps as intermediate sync only.** The assertion that proves the target page object works is still the goal; the test owns the final assertion.

### Inspecting the live hierarchy

- Use **Appium Inspector** (or `driver.page_source`) to confirm a locator resolves **once** and matches the intended element before committing it to the class variable.
- Inspecting the page source (`self.driver.page_source`) is a debugging aid, not a synchronization mechanism — never loop on it as a substitute for an explicit wait.
- For dynamic/parameterized locators (built from a method argument), verify the resolved locator against a couple of representative values, not just one.

## 8. Review & refactor checklist

Use when reviewing new code or refactoring legacy tests / page objects.

- [ ] Every locator is justified against the priority ladder (Android: `resource-id` → accessibility ID → native selector → XPath → class name; iOS: accessibility ID → `name` → native selector → XPath → class name).
- [ ] The verification script includes the prerequisite steps (onboarding, prompts, consent, login/navigation) needed to reach the page under test.
- [ ] Every locator has been exercised against the live app and resolves to the intended element (uniquely — not matching multiple unrelated elements).
- [ ] Every page-object method has been smoke-tested on the live app (launching + calling each one) and performs its behavior without `TimeoutException` / `NoSuchElementException`.
- [ ] State-returning methods were checked against real screen content, not just confirmed to run without error.
- [ ] No long positional/absolute XPaths without a comment explaining why a stable alternative failed.
- [ ] No hardcoded coordinates for taps/swipes when an element-based gesture would work.
- [ ] No CSS selectors on native views (CSS only inside a webview context).
- [ ] `MobileBy` is not used — it was removed in Appium 2; use `AppiumBy`.
- [ ] No `time.sleep`; interactions use explicit `WebDriverWait` with an intent-appropriate EC.
- [ ] No bare `find_element` without an explicit wait where the element must be present/actionable.
- [ ] No inline locator strings in method bodies — every non-dynamic locator is a class-variable tuple suffixed with its locator type (`AccessibilityId` / `Id` / `UiAutomator` / `IosPredicate` / `IosClassChain` / `Xpath`).
- [ ] No duplicated inline selectors — each locator is defined exactly once.
- [ ] New locators added to existing page objects follow the class-variable pattern (tuple + locator-type suffix), not inline definitions.
- [ ] Page inherits the existing base page (or reuses the injected `driver` / `wait`) rather than recreating them.
- [ ] Android and iOS locators are not mixed in one flat class without an explicit platform branch/subclass.
- [ ] Context switches back to `NATIVE_APP`; webview switching waits for the context to exist.
- [ ] App lifecycle operations use `activate_app` / `terminate_app` / `start_activity`; no `driver.reset()` inside page objects.
- [ ] Page objects expose behaviors and return state; the test owns the final assertion. No `verify*`/`assert*` helpers that hide the scenario's final assertion.
- [ ] Naming matches the codebase house style (e.g. `camelCase` methods/attributes).
- [ ] Tests read as user intent through page-object methods, not selector soup.

### Refactor process

1. **Inventory** existing inline selectors, bare `find_element` calls, `time.sleep`s, and coordinate taps across the page object.
2. **Classify** each against the priority ladder — on Android, promote to a stable `resource-id` first; otherwise use accessibility ID, then a platform-native selector, and avoid XPath unless necessary.
3. **Move** the selectors into class variables as `(AppiumBy.X, "...")` tuples with locator-type suffixes (`AccessibilityId` / `Id` / `UiAutomator` / `IosPredicate` / `IosClassChain` / `Xpath`), and route retrieval through `self.wait.until(...)`.
4. **Swap one at a time** and verify each against the running app before moving on.
5. **Re-run** the suite on the target device/emulator and remove any leftover sleeps, duplicate selectors, hardcoded coordinates, or assertion shims.
