# Component Testing (Cypress)

## Purpose

This project uses **Cypress Component Testing** to test Vue components in isolation.
The goal is to verify rendering, user interaction, and emitted events without running the full application. Component testing acts as a hybrid between unit testing and E2E testing. It combines the speed and isolation of unit tests with the visual feedback of E2E tests.

## When to Write a Component Test

Add a component test when:

- Creating a new reusable component
- Adding user interaction (clicks, inputs, forms)
- Adding conditional rendering or state-based behavior

Component tests are **not required** for:
- Layout-only or wrapper components
- Components already sufficiently covered by E2E tests

## Test Location and Naming

The component tests live within the following folder:

```
EDUC-CCOF/frontend/tests/cypress/
  component/
    LandingPage.cy.js
    LoginPage.cy.js
    ...
```
- **Naming convention:**  `ComponentName.cy.js`
- Tests are organized to mirror the component structure, with each test located in the corresponding component subfolder.

## Running Component Tests

Component tests can be run in **interactive (GUI)** mode (called Cypress Test Runner) or **headless** mode. 

All Cypress component tests must be run from the `EDUC-CCOF/frontend` directory.


### Cypress Test Runner (GUI)

Runs Cypress with the Test Runner UI. This allows you to:
- Visually see the component render
- Watch tests execute step by step
- Debug failing tests using the browser dev tools

**Run the following command in a new terminal:** 

```
npm run test:component
```

Once Cypress opens:
- Select **Component Testing**
- Choose a browser
- Click a test file to run

### Headless Mode

Runs component tests without opening a browser window.
This mode is faster and is typically used for:

- CI pipelines
- Quick local verification

```
npm run test:component:headless
```

## Tips, Tricks, General Information

### 1. Working with a Specific Component Test File

- When developing a component, focus on **one test file at a time** to speed up iteration.
- Use `it.only()` to debug a single test within that file.  
  > ⚠️ Remember to remove `.only` before committing.

#### Running the Test in the GUI Test Runner

- Open the file in the **Cypress Test Runner (GUI mode)** to run and debug all tests in that spec file interactively.
- You can inspect the DOM, emitted events, and component state live.

#### Running a Specific Test File in Headless Mode

To run only one spec file in **headless mode**, use either of these commands from the `frontend` folder:

```
npm run test:component:headless -- --spec <path-to-test-file>
```

or 

```
npx cypress run --component --spec <path-to-test-file>
```

- Replace `<path-to-test-file>` with the relative path to your component test file
    - **Example**: `tests/cypress/components/LoginPage.cy.js`



