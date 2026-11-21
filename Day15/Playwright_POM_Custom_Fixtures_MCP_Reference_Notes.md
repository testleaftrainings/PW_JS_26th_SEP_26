# Playwright POM, Custom Fixtures & MCP — Reference Notes

## 1. Overview

This reference document covers the Playwright topics represented in the uploaded projects:

- Page Object Model (POM) integration
- Page classes and reusable methods
- Locator management inside page classes
- Test classes using POM
- Custom Playwright fixtures
- `base.extend()` and fixture injection
- Reusing authenticated application state through a custom fixture
- Playwright configuration used by the projects
- Playwright MCP Planner, Generator, and Healer workflow
- Practical project flow using the Leaftaps Create Lead example
- Best practices and quick reference

---

# 2. Page Object Model (POM)

## Definition

Page Object Model is a design pattern in test automation where each application page or major application component is represented by a separate class.

The page class contains:

- Locators
- Page-specific actions
- Reusable methods

The test case focuses on business flow rather than low-level locator details.

## Real-World Example

Consider a banking application:

- `LoginPage` → username, password, login
- `DashboardPage` → account summary, logout
- `TransferPage` → beneficiary, amount, transfer

A test can call:

```typescript
await loginPage.login();
await dashboardPage.openTransfer();
await transferPage.transferMoney();
```

The test does not need to know the locator details for every button and textbox.

## Why POM is used

- Improves maintainability
- Reduces duplicate locators
- Improves readability
- Encourages reusable actions
- Separates test logic from page implementation
- Makes locator changes easier to manage

---

# 3. POM Structure in the Uploaded Project

The uploaded project uses a `tests/pages` folder.

Example structure:

```text
tests/
├── pages/
│   ├── login_page.ts
│   ├── welcome_page.ts
│   ├── my_home_page.ts
│   ├── my_leads_page.ts
│   └── create_lead_page.ts
│
└── testcases/
    └── create_lead.spec.ts
```

The flow is divided into page classes.

## Application Flow

```text
Login Page
    ↓
Welcome Page
    ↓
My Home Page
    ↓
My Leads Page
    ↓
Create Lead Page
```

This is a good example of separating application navigation and page actions into individual page objects.

---

# 4. Page Class

A page class normally contains:

1. `Page` object
2. Locators
3. Constructor
4. Methods representing page actions

Example:

```typescript
import { Page, Locator } from "@playwright/test";

export class LoginPage {
    page: Page;
    usernameField: Locator;
    passwordField: Locator;
    loginButton: Locator;

    constructor(page: Page) {
        this.page = page;
        this.usernameField = this.page.getByRole("textbox", { name: "Username" });
        this.passwordField = this.page.getByRole("textbox", { name: "Password" });
        this.loginButton = this.page.getByRole("button", { name: "Login" });
    }

    async login() {
        await this.usernameField.fill("Demosalesmanager");
        await this.passwordField.fill("crmsfa");
        await this.loginButton.click();
    }
}
```

## Important Concepts

### `Page`

Represents a browser tab/page controlled by Playwright.

### `Locator`

Represents an element or a way to locate an element.

### Constructor

The constructor receives the Playwright `page` object and creates the page-specific locators.

### Page Method

A method represents an action or business operation on the page.

---

# 5. Locator Encapsulation

One of the major advantages of POM is locator encapsulation.

Without POM:

```typescript
await page.getByRole("textbox", { name: "Username" }).fill("Demosalesmanager");
await page.getByRole("textbox", { name: "Password" }).fill("crmsfa");
await page.getByRole("button", { name: "Login" }).click();
```

With POM:

```typescript
await loginPage.login();
```

The test becomes focused on the business flow.

---

# 6. POM Method Design

Methods should represent meaningful application actions.

Examples from the uploaded project:

- `login()`
- `clickCrmsfa()`
- `clickLeads()`
- `clickCreateLeads()`
- `createLead()`

This makes the test readable as a user journey.

Example:

```typescript
await loginPageObj.login();
await welcomePageObj.clickCrmsfa();
await myHomePageObj.clickLeads();
await myLeadsPageObj.clickCreateLeads();
await createLeadPageObj.createLead();
```

This reads almost like the business requirement.

---

# 7. Navigation Through Multiple Page Objects

The Create Lead test follows this sequence:

```text
Open Leaftaps
      ↓
Login
      ↓
CRM/SFA
      ↓
Leads
      ↓
Create Lead
      ↓
Enter Lead Details
      ↓
Create Lead
```

The test case coordinates the page objects, while each page object owns its own locators and actions.

---

# 8. Custom Fixtures

## Definition

A Playwright fixture is a reusable setup mechanism that provides data, objects, or application state to tests.

A custom fixture extends Playwright's built-in `test` object.

The uploaded project uses:

```typescript
import { test as base } from "@playwright/test";
```

and:

```typescript
export const test = base.extend<MyFixtures>({
    myHomePage: async ({ page }, useMethod) => {
        // setup
    }
});
```

---

# 9. Why Custom Fixtures Are Used

Suppose every test requires:

1. Open application
2. Login
3. Click CRM/SFA
4. Reach My Home Page

Without a fixture, every test repeats these steps.

With a custom fixture:

```typescript
test("Test to verify create lead", async ({ page, myHomePage }) => {
    // test starts from the prepared application state
});
```

The repeated setup is centralized.

## Benefits

- Removes duplicate setup code
- Improves test readability
- Centralizes common preconditions
- Supports reusable test state
- Makes large test suites easier to maintain

---

# 10. `base.extend()`

`base.extend()` is used to create custom fixtures.

Example:

```typescript
type MyFixtures = {
    myHomePage: MyHomePage;
};

export const test = base.extend<MyFixtures>({
    myHomePage: async ({ page }, useMethod) => {
        // fixture setup
    }
});
```

The type definition tells TypeScript that the custom test object will provide:

```text
myHomePage
```

---

# 11. Fixture Lifecycle

The custom fixture in the uploaded project performs this flow:

```text
Create Page
      ↓
Navigate to Leaftaps
      ↓
Create LoginPage
      ↓
Login
      ↓
Create WelcomePage
      ↓
Click CRM/SFA
      ↓
Create MyHomePage
      ↓
Provide MyHomePage to the test
```

The key statement is:

```typescript
await useMethod(myHomePageObj);
```

Conceptually:

```text
Fixture setup
      ↓
useMethod(pageObject)
      ↓
Test receives pageObject
      ↓
Test executes
      ↓
Fixture teardown
```

---

# 12. Custom Fixture Type

The uploaded project defines:

```typescript
type MyFixtures = {
    myHomePage: MyHomePage;
};
```

This means the custom fixture exposes:

```typescript
myHomePage
```

and its type is:

```typescript
MyHomePage
```

This provides TypeScript type safety and editor support.

---

# 13. Using a Custom Fixture in a Test

Instead of importing Playwright's default test:

```typescript
import test from "@playwright/test";
```

the project imports the customized test:

```typescript
import { test } from "../fixtures";
```

The test can then directly request:

```typescript
test("Test to verify create lead", async ({ page, myHomePage }) => {
    // test logic
});
```

Playwright injects both:

- `page`
- `myHomePage`

---

# 14. Fixture vs BeforeEach

Both can be used for reusable setup, but they serve different purposes.

## `beforeEach`

Useful when setup is primarily procedural.

```typescript
test.beforeEach(async ({ page }) => {
    await page.goto("...");
});
```

## Custom Fixture

Useful when setup should produce a reusable object or state.

```typescript
test("create lead", async ({ myHomePage }) => {
    await myHomePage.clickLeads();
});
```

A custom fixture is particularly useful when the setup itself creates a page object or reusable application state.

---

# 15. POM + Custom Fixture Architecture

A scalable framework can follow:

```text
Test Case
   ↓
Custom Fixture
   ↓
Page Object
   ↓
Locators
   ↓
Application
```

Example:

```text
create_lead.spec.ts
        ↓
fixtures.ts
        ↓
MyHomePage
        ↓
LoginPage / WelcomePage
        ↓
Leaftaps
```

This separates responsibilities.

---

# 16. Responsibilities

## Test Case

Responsible for:

- Business scenario
- Test data
- Assertions
- Test flow

## Page Object

Responsible for:

- Locators
- Page actions
- Page-specific behavior

## Fixture

Responsible for:

- Common setup
- Reusable state
- Providing reusable objects

## Playwright Config

Responsible for:

- Test directory
- Browser projects
- Retries
- Workers
- Reporter
- Trace
- Execution settings

---

# 17. Playwright Configuration in the Project

The project configuration contains:

```typescript
export default defineConfig({
    testDir: "./tests",
    fullyParallel: true,
    forbidOnly: !!process.env.CI,
    retries: process.env.CI ? 2 : 0,
    workers: process.env.CI ? 1 : undefined,
    reporter: "html",

    use: {
        trace: "on-first-retry",
        headless: false,
    },

    projects: [
        {
            name: "chromium",
            use: { ...devices["Desktop Chrome"] },
        },
    ],
});
```

## Important Settings

### `testDir`

Defines where Playwright searches for tests.

### `fullyParallel`

Allows test files/tests to run in parallel where supported.

### `forbidOnly`

Prevents accidental `test.only` execution in CI.

### `retries`

The uploaded configuration uses retries on CI.

### `workers`

The uploaded configuration uses one worker on CI.

### `reporter`

The project uses the HTML reporter.

### `trace`

The project captures a trace on the first retry.

### `headless: false`

Runs the browser in headed mode.

### `projects`

The current configuration enables Chromium using Desktop Chrome device settings.

---

# 18. GitHub Actions Integration

The uploaded project contains:

```text
.github/workflows/playwright.yml
```

The workflow performs:

```text
Checkout repository
        ↓
Setup Node.js
        ↓
npm ci
        ↓
Install Playwright browsers
        ↓
Run Playwright tests
        ↓
Upload Playwright report
```

This connects the Playwright framework with CI execution.

---

# 19. Playwright MCP

## Definition

Playwright MCP is used to allow an AI agent workflow to interact with and inspect web applications using Playwright capabilities.

The uploaded MCP prompt defines three roles:

1. Planner
2. Generator
3. Healer

These roles form a workflow from test planning to test generation and failure repair.

---

# 20. MCP Planner

## Responsibility

The Planner analyzes the application and produces a test plan.

For the uploaded Leaftaps login prompt, the Planner is instructed to:

- Analyze the login page
- Identify login fields and buttons
- Identify positive scenarios
- Identify negative scenarios
- Include preconditions
- Include steps
- Include test data
- Include expected results
- Avoid generating code at the planning stage

The source prompt specifically says not to assume element names, locators, or error messages without inspecting the page. fileciteturn2file0L29-L35

---

# 21. MCP Generator

## Responsibility

The Generator converts an approved test plan into Playwright TypeScript tests.

The uploaded prompt requires:

- `@playwright/test`
- `login.spec.ts`
- `test.describe()`
- Positive and negative login coverage
- Playwright MCP inspection
- Stable locators
- Web-first assertions
- No fixed waits
- Independent tests
- Environment/configuration-based credentials
- Verified application behavior

The Generator is explicitly instructed not to invent error messages or expected URLs. fileciteturn2file0L51-L68

---

# 22. MCP Healer

## Responsibility

The Healer analyzes a failing Playwright test and repairs it based on the actual failure.

The uploaded prompt instructs the Healer to inspect:

- Failing test
- Error message
- Stack trace
- Playwright report
- Current application state
- Relevant DOM elements

It also asks the Healer to identify whether the root cause is related to locator, timing, navigation, authentication, test data, or assertion. fileciteturn2file0L87-L103

---

# 23. MCP Planner → Generator → Healer Workflow

```text
Application
     ↓
   Planner
     ↓
 Test Plan
     ↓
 Generator
     ↓
Playwright Tests
     ↓
 Test Execution
     ↓
   Failure?
   /     \
 No       Yes
 |         |
Pass     Healer
           ↓
      Root Cause
           ↓
       Test Fix
           ↓
      Re-Execute
```

This creates a structured AI-assisted testing workflow.

---

# 24. Planner vs Generator vs Healer

| Role | Main Responsibility | Output |
|---|---|---|
| Planner | Analyze and plan | Test plan |
| Generator | Generate automation | Playwright code |
| Healer | Diagnose and repair | Corrected tests + root cause |

---

# 25. Stable Locator Strategy

The uploaded project uses Playwright role-based locators in several page objects:

```typescript
this.usernameField =
    this.page.getByRole("textbox", { name: "Username" });

this.passwordField =
    this.page.getByRole("textbox", { name: "Password" });

this.loginButton =
    this.page.getByRole("button", { name: "Login" });
```

This is preferable to unnecessary positional selectors because it expresses the user-facing element semantics.

The MCP Generator prompt also prioritizes `getByRole()`, `getByLabel()`, `getByPlaceholder()`, and stable attributes. fileciteturn2file0L54-L67

---

# 26. Hard-Coded Test Data in the Current Project

The uploaded `LoginPage` currently contains:

```typescript
await this.usernameField.fill("Demosalesmanager");
await this.passwordField.fill("crmsfa");
```

This works for the current example, but reusable frameworks should normally externalize environment-specific credentials.

A maintainable approach is:

```text
.env
   ↓
Configuration
   ↓
Test / Fixture
   ↓
Page Object
```

Credentials should not be exposed in logs, screenshots, reports, or source code when security requirements prohibit it. The uploaded MCP Healer prompt explicitly includes this security requirement. fileciteturn2file0L105-L112

---

# 27. Assertions in POM

A common design choice is whether assertions belong inside page objects or tests.

Recommended approach:

- Page object → actions and element access
- Test → business assertions

Example:

```typescript
await loginPage.login();
await expect(page).toHaveURL(expectedUrl);
```

This keeps the test responsible for deciding whether the business outcome is correct.

---

# 28. POM Best Practices

1. Keep one page class focused on one page or logical component.
2. Keep locators inside page objects.
3. Use meaningful method names.
4. Avoid exposing unnecessary implementation details.
5. Prefer stable Playwright locators.
6. Keep test cases focused on business flow.
7. Avoid duplicate navigation logic.
8. Avoid unnecessary `waitForTimeout()`.
9. Keep test data separate from reusable page actions.
10. Use TypeScript types for page objects and fixtures.
11. Use fixtures for repeated application setup.
12. Keep tests independent.

---

# 29. Custom Fixture Best Practices

1. Use meaningful fixture names.
2. Define fixture types.
3. Keep setup logic centralized.
4. Avoid putting test-specific logic into a global fixture.
5. Return reusable objects through `use()`.
6. Keep fixture responsibilities focused.
7. Avoid unnecessary application navigation in every fixture.
8. Use fixture composition when the framework grows.

---

# 30. Common Mistakes

## Mistake 1: Putting all locators in test files

This creates duplicate locator code.

## Mistake 2: Creating one huge page class

A page class should not become a complete framework.

## Mistake 3: Repeating login in every test

Use a fixture or suitable authentication strategy when many tests require the same setup.

## Mistake 4: Using fixed waits

Avoid:

```typescript
await page.waitForTimeout(5000);
```

Prefer Playwright auto-waiting and web-first assertions.

## Mistake 5: Using `test` from the wrong module

When a custom fixture is created, tests must import the extended `test` object from the fixture file.

## Mistake 6: Hiding failures

The MCP Healer prompt explicitly says not to remove failing tests or weaken assertions merely to make the suite pass. fileciteturn2file0L94-L102

---

# 31. Complete Framework Flow

```text
Test Requirement
       ↓
MCP Planner
       ↓
Test Plan
       ↓
POM Design
       ↓
Page Classes
       ↓
Custom Fixtures
       ↓
Test Cases
       ↓
Playwright Execution
       ↓
HTML Report / Trace
       ↓
MCP Healer if Failure
       ↓
Root Cause + Fix
       ↓
Re-Execution
```

---

# 32. Quick Revision

### POM

**Definition:** Design pattern that represents pages/components as classes containing locators and actions.

### Page Object

Contains:

- `Page`
- `Locator`
- Constructor
- Page methods

### Fixture

Reusable setup mechanism that provides state, data, or objects to tests.

### `base.extend()`

Creates custom Playwright fixtures.

### `use()`

Provides the fixture value to the test.

### MCP Planner

Creates the test plan.

### MCP Generator

Creates Playwright automation code from the approved plan.

### MCP Healer

Analyzes failures and repairs tests based on verified application behavior.

### Best architecture

```text
Test
 ↓
Fixture
 ↓
Page Object
 ↓
Locator / Action
 ↓
Application
```

---

# 33. Interview Key Points

- POM separates test flow from page implementation.
- A Page Object generally contains locators and reusable page actions.
- Custom fixtures centralize repeated setup.
- `base.extend()` is used to create custom fixtures.
- `use()` passes the prepared fixture value to the test.
- Fixtures can inject page objects directly into tests.
- Planner, Generator, and Healer have different responsibilities in an MCP-assisted workflow.
- Stable locators are preferred over brittle XPath/position-based locators.
- Web-first assertions are preferred over fixed waits.
- Tests should remain independent and repeatable.
