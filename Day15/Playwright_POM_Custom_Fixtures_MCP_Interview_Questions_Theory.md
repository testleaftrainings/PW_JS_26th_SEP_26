# Playwright POM, Custom Fixtures & MCP — Interview Questions with Theory

## 1. Page Object Model — Theory

### What is POM?

Page Object Model is a design pattern in automation where application pages or components are represented as classes.

A page object normally contains:

- Locators
- Page-specific actions
- Reusable methods

The test case uses these methods instead of directly interacting with every locator.

### Example

```typescript
await loginPage.login();
await welcomePage.clickCrmsfa();
await myHomePage.clickLeads();
```

---

# 2. Why do we use POM?

### Answer

POM is used to:

- Reduce duplicate locator code
- Improve maintainability
- Improve readability
- Reuse page actions
- Separate test logic from UI implementation

### Follow-up

**What happens if a locator changes?**

The locator can usually be updated in the page class instead of modifying every test that uses it.

---

# 3. What is a Page Object?

### Answer

A Page Object is a class representing a page or logical application component.

It normally contains:

- `Page`
- `Locator`
- Constructor
- Methods

Example:

```typescript
export class LoginPage {
    page: Page;
    usernameField: Locator;
    passwordField: Locator;
    loginButton: Locator;

    constructor(page: Page) {
        this.page = page;
    }

    async login() {
        // login action
    }
}
```

---

# 4. What is the purpose of the constructor in a Page Object?

### Answer

The constructor receives the Playwright `Page` object and initializes the page-specific locators.

Example:

```typescript
constructor(page: Page) {
    this.page = page;
    this.usernameField =
        this.page.getByRole("textbox", { name: "Username" });
}
```

---

# 5. Why do we store `Locator` objects as class properties?

### Answer

It avoids repeatedly writing locator definitions and keeps element details inside the page class.

Example:

```typescript
usernameField: Locator;
passwordField: Locator;
loginButton: Locator;
```

---

# 6. What is locator encapsulation?

### Answer

Locator encapsulation means keeping locator implementation details inside the Page Object.

Instead of:

```typescript
await page.getByRole("button", { name: "Login" }).click();
```

the test can use:

```typescript
await loginPage.clickLogin();
```

The test knows the business action, not the locator implementation.

---

# 7. What is the difference between Page Object and Test Case?

| Page Object | Test Case |
|---|---|
| Contains locators | Contains scenario |
| Contains page actions | Controls business flow |
| Reusable | Scenario-specific |
| Hides UI implementation | Validates behavior |

---

# 8. Explain the Create Lead POM flow

### Answer

The uploaded project follows:

```text
LoginPage
   ↓
WelcomePage
   ↓
MyHomePage
   ↓
MyLeadsPage
   ↓
CreateLeadPage
```

The test coordinates these page objects to complete the Create Lead business flow.

---

# 9. Why should tests not contain too many locators?

### Answer

Too many locators in test files:

- Increase duplication
- Make maintenance difficult
- Reduce readability
- Mix UI implementation with business logic

POM moves these details into page classes.

---

# 10. What is a custom fixture in Playwright?

### Answer

A custom fixture is a reusable setup mechanism that can provide application state, data, or objects directly to a test.

Example:

```typescript
export const test = base.extend<MyFixtures>({
    myHomePage: async ({ page }, useMethod) => {
        // setup
        await useMethod(myHomePageObj);
    }
});
```

---

# 11. Why use custom fixtures?

### Answer

Custom fixtures are useful when multiple tests require the same setup.

For example:

```text
Open application
   ↓
Login
   ↓
Click CRM/SFA
   ↓
Reach My Home
```

Instead of repeating this setup in every test, a fixture can perform it once for each test that requests the fixture.

---

# 12. What is `base.extend()`?

### Answer

`base.extend()` is used to create or extend Playwright fixtures.

Example:

```typescript
export const test = base.extend<MyFixtures>({
    myHomePage: async ({ page }, useMethod) => {
        // fixture implementation
    }
});
```

It creates a customized version of Playwright's `test`.

---

# 13. What is the purpose of the fixture type?

### Answer

The fixture type tells TypeScript which custom fixtures are available.

Example:

```typescript
type MyFixtures = {
    myHomePage: MyHomePage;
};
```

This means the test can request:

```typescript
myHomePage
```

and TypeScript knows its type is:

```text
MyHomePage
```

---

# 14. What is `use()` in a custom fixture?

### Answer

`use()` provides the prepared fixture value to the test.

Conceptually:

```text
Fixture setup
     ↓
use(fixtureObject)
     ↓
Test receives fixtureObject
```

In the uploaded project:

```typescript
await useMethod(myHomePageObj);
```

---

# 15. How does a custom fixture get injected into a test?

### Answer

The test requests the fixture as a parameter.

Example:

```typescript
test("create lead", async ({ page, myHomePage }) => {
    await myHomePage.clickLeads();
});
```

Playwright provides the requested fixture automatically.

---

# 16. What is the difference between built-in and custom fixtures?

### Built-in fixture

Examples:

- `page`
- `browser`
- `context`

### Custom fixture

Created by the framework:

```typescript
myHomePage
```

Custom fixtures can be composed from built-in fixtures.

---

# 17. Fixture vs `beforeEach()`

### Question

When would you use a custom fixture instead of `beforeEach()`?

### Answer

Use `beforeEach()` for straightforward repeated setup.

Use a custom fixture when the setup needs to produce reusable objects, state, or abstractions that should be injected into tests.

---

# 18. What is the POM + Fixture architecture?

### Answer

A common architecture is:

```text
Test Case
   ↓
Custom Fixture
   ↓
Page Object
   ↓
Locator / Action
   ↓
Application
```

This provides separation of responsibilities.

---

# 19. Where should assertions be written?

### Recommended answer

Business-level assertions generally belong in the test case, while page objects provide actions and element access.

Example:

```typescript
await loginPage.login();
await expect(page).toHaveURL(expectedUrl);
```

This keeps the expected business outcome visible in the test.

---

# 20. What is Playwright MCP?

### Answer

Playwright MCP can support AI-assisted browser automation workflows by allowing an agent to inspect and interact with web applications through Playwright capabilities.

In the uploaded material, the workflow is divided into:

- Planner
- Generator
- Healer

---

# 21. What is the responsibility of the MCP Planner?

### Answer

The Planner analyzes the application and creates a test plan.

It identifies:

- Test scenarios
- Preconditions
- Steps
- Test data
- Expected results

The uploaded prompt specifically instructs the Planner to inspect the application and avoid assuming locators or error messages. fileciteturn2file0L12-L35

---

# 22. What is the responsibility of the MCP Generator?

### Answer

The Generator converts the approved test plan into Playwright TypeScript automation code.

The uploaded prompt requires stable locators, web-first assertions, independent tests, and no fixed waits. fileciteturn2file0L51-L68

---

# 23. What is the responsibility of the MCP Healer?

### Answer

The Healer analyzes failed tests, identifies the root cause, modifies the test appropriately, and verifies the fix.

The uploaded prompt includes possible root causes such as:

- Incorrect locator
- Timing issue
- Navigation issue
- Authentication behavior
- Test data
- Incorrect assertion

fileciteturn2file0L87-L103

---

# 24. Planner vs Generator vs Healer

| Agent | Purpose |
|---|---|
| Planner | Create test plan |
| Generator | Create automation code |
| Healer | Diagnose and repair failures |

### Easy way to remember

```text
Planner  → What should we test?
Generator → How do we automate it?
Healer   → Why did it fail and how do we fix it?
```

---

# 25. Scenario: Generator uses a wrong locator

### Question

The generated test uses an incorrect locator. What should happen?

### Answer

The locator should be verified against the current application DOM and replaced with a stable, user-facing locator where possible.

The uploaded Generator prompt specifically requires inspection before locator selection. fileciteturn2file0L59-L67

---

# 26. Scenario: Test uses `waitForTimeout()`

### Question

Why should fixed waits generally be avoided?

### Answer

A fixed wait always waits for a predetermined period even if the application becomes ready earlier.

Playwright's auto-waiting and web-first assertions are generally more reliable.

The uploaded MCP Generator prompt explicitly says not to use fixed waits. fileciteturn2file0L62-L64

---

# 27. Scenario: Test passes locally but fails in CI

### Possible investigation areas

- Browser/environment difference
- Timing
- Test data
- Authentication
- Locator stability
- Parallel execution
- Configuration
- Missing dependency/browser
- Environment variables

The Healer workflow should inspect the actual error and application state before changing the test.

---

# 28. Scenario: Five tests repeat login

### Question

How can repeated login setup be improved?

### Answer

Possible approaches include:

- Custom fixture
- Authentication state
- Appropriate `beforeEach()` setup

For the uploaded framework, a custom fixture is used to prepare the application up to `MyHomePage`.

---

# 29. Scenario: Why import custom `test`?

### Question

Why does the custom-fixture test import:

```typescript
import { test } from "../fixtures";
```

instead of:

```typescript
import test from "@playwright/test";
```

### Answer

Because `../fixtures` exports an extended Playwright test object containing the custom fixture.

The custom `test` knows about:

```typescript
myHomePage
```

---

# 30. Scenario: What happens if the fixture is not imported?

### Answer

The test will not have access to the custom fixture through the test parameters.

For example:

```typescript
async ({ page, myHomePage })
```

requires the `test` object that defines `myHomePage`.

---

# 31. How would you improve the uploaded LoginPage?

### Current behavior

The uploaded page object directly stores:

```text
Demosalesmanager
crmsfa
```

inside the `login()` method.

### Better framework approach

Keep credentials outside the page object.

For example:

```typescript
async login(username: string, password: string) {
    await this.usernameField.fill(username);
    await this.passwordField.fill(password);
    await this.loginButton.click();
}
```

Then the test or fixture can provide the credentials.

### Why?

A Page Object should primarily represent UI behavior, not own environment-specific test data.

---

# 32. What is a good Page Object method?

### Good

```typescript
async createLead() {
    await this.cNameField.fill("Testleaf");
    await this.fNameField.fill("Vineeth");
    await this.lNameField.fill("Rajendran");
    await this.createLeadButton.click();
}
```

The method represents a meaningful application action.

### Less desirable

A method that exposes every tiny implementation detail without providing meaningful abstraction.

---

# 33. How should Page Object methods be named?

Use action-oriented and meaningful names.

Examples:

- `login()`
- `clickCrmsfa()`
- `clickLeads()`
- `clickCreateLeads()`
- `createLead()`

Avoid vague names such as:

- `method1()`
- `clickSomething()`
- `doAction()`

---

# 34. What are the advantages of TypeScript in POM?

### Answer

TypeScript provides:

- Type safety
- Better autocomplete
- Safer page object definitions
- Better fixture typing
- Easier refactoring

Example:

```typescript
page: Page;
usernameField: Locator;
```

The compiler can detect incorrect types.

---

# 35. How would you scale this framework?

A scalable structure could be:

```text
tests/
├── pages/
├── fixtures/
├── testcases/
├── utils/
├── test-data/
└── config/
```

Possible responsibilities:

- `pages` → Page Objects
- `fixtures` → Custom fixtures
- `testcases` → Tests
- `utils` → Reusable utilities
- `test-data` → Test data
- `config` → Environment configuration

---

# 36. How do POM and MCP complement each other?

### Answer

MCP can help analyze the application and generate or repair tests.

POM provides the framework architecture into which generated automation can be organized.

A good workflow is:

```text
MCP Planner
     ↓
Test Plan
     ↓
MCP Generator
     ↓
POM-based Code
     ↓
Test Execution
     ↓
MCP Healer
     ↓
Updated POM/Test Code
```

---

# 37. Practical Coding Interview Question

### Question

Create a `LoginPage` class with username, password, and login button locators.

### Expected approach

```typescript
import { Page, Locator } from "@playwright/test";

export class LoginPage {
    page: Page;
    usernameField: Locator;
    passwordField: Locator;
    loginButton: Locator;

    constructor(page: Page) {
        this.page = page;
        this.usernameField =
            this.page.getByRole("textbox", { name: "Username" });
        this.passwordField =
            this.page.getByRole("textbox", { name: "Password" });
        this.loginButton =
            this.page.getByRole("button", { name: "Login" });
    }

    async login(username: string, password: string) {
        await this.usernameField.fill(username);
        await this.passwordField.fill(password);
        await this.loginButton.click();
    }
}
```

---

# 38. Practical Coding Interview Question — Custom Fixture

### Question

Create a custom fixture that exposes `myHomePage`.

### Expected structure

```typescript
import { test as base } from "@playwright/test";

type MyFixtures = {
    myHomePage: MyHomePage;
};

export const test = base.extend<MyFixtures>({
    myHomePage: async ({ page }, useMethod) => {

        // application setup

        const myHomePageObj = new MyHomePage(page);

        await useMethod(myHomePageObj);
    }
});
```

---

# 39. Debugging Question

### Question

A test fails because `myHomePage` is undefined. What would you check?

### Answer

Check:

1. Whether the custom fixture is defined.
2. Whether the fixture type contains `myHomePage`.
3. Whether `base.extend()` contains the fixture.
4. Whether `useMethod()` receives the correct object.
5. Whether the test imports `test` from the custom fixture file.
6. Whether the fixture object is initialized correctly.

---

# 40. Debugging Question

### Question

A generated test uses an incorrect XPath. How would you handle it?

### Answer

Do not simply replace it with another guessed XPath.

First inspect the application and identify a stable locator.

Prefer:

```typescript
getByRole()
getByLabel()
getByPlaceholder()
```

or an appropriate stable attribute.

This follows the uploaded MCP Generator guidance. fileciteturn2file0L59-L67

---

# 41. Debugging Question — Healer

### Question

Should a Healer remove a failing test to make the suite green?

### Answer

No.

The uploaded Healer instructions explicitly say not to remove failing tests or weaken assertions merely to make the suite pass. fileciteturn2file0L94-L100

The objective is to identify and fix the real root cause.

---

# 42. Security Interview Question

### Question

Where should credentials be stored?

### Answer

For reusable automation, credentials should normally be managed through secure environment/configuration mechanisms rather than hard-coded in page objects.

The uploaded MCP prompt also requires credentials not to be exposed in logs, screenshots, reports, or generated source code. fileciteturn2file0L105-L112

---

# 43. Rapid-Fire Interview Revision

### POM

**Q:** What is POM?  
**A:** A design pattern that represents pages/components as classes containing locators and actions.

**Q:** Main benefit?  
**A:** Maintainability and reuse.

**Q:** Where should locators be stored?  
**A:** Usually inside Page Objects.

**Q:** What does a Page Object receive?  
**A:** Typically the Playwright `Page` object.

### Fixtures

**Q:** What is a fixture?  
**A:** Reusable setup/state/data provider for tests.

**Q:** How do you create a custom fixture?  
**A:** Using `base.extend()`.

**Q:** What does `use()` do?  
**A:** Provides the prepared fixture value to the test.

**Q:** Why use custom fixtures?  
**A:** To centralize repeated setup and inject reusable objects/state.

### MCP

**Q:** Planner?  
**A:** Creates the test plan.

**Q:** Generator?  
**A:** Generates automation code.

**Q:** Healer?  
**A:** Diagnoses and repairs failures.

**Q:** Should Healer weaken assertions?  
**A:** No.

**Q:** Should Generator guess locators?  
**A:** No; it should inspect the application and prefer stable locators.

---

# 44. Final Interview Mental Model

Remember this sequence:

```text
POM
↓
Organize pages and actions

Fixture
↓
Reuse setup and state

Test
↓
Describe business scenario and validate outcome

MCP Planner
↓
Decide what to test

MCP Generator
↓
Create automation

MCP Healer
↓
Find and fix failures
```

This is the core architecture and workflow represented by the uploaded Playwright projects and MCP prompt.
