# Cypress Cucumber BDD Test Automation Framework

## 📋 Overview

This is a production-ready end-to-end test automation framework for the FSO Operations Dashboard built with Cypress and Cucumber BDD. The framework follows industry best practices and provides comprehensive test coverage for the application.

## 🏗️ Framework Architecture

```
cypress-bdd-framework/
├── cypress/
│   ├── e2e/
│   │   ├── features/              # Gherkin feature files
│   │   │   ├── login.feature
│   │   │   ├── dashboard.feature
│   │   │   ├── terminals.feature
│   │   │   └── navigation.feature
│   │   └── step_definitions/      # Step implementation
│   │       ├── login.steps.js
│   │       ├── dashboard.steps.js
│   │       ├── terminals.steps.js
│   │       └── navigation.steps.js
│   ├── support/
│   │   ├── pages/                 # Page Object Models
│   │   │   ├── LoginPage.js
│   │   │   ├── DashboardPage.js
│   │   │   └── TerminalsPage.js
│   │   ├── utils/                 # Utility functions
│   │   │   └── helpers.js
│   │   ├── commands.js            # Custom Cypress commands
│   │   └── e2e.js                 # Global configuration
│   ├── screenshots/               # Test failure screenshots
│   ├── videos/                    # Test execution videos
│   └── reports/                   # Test reports
├── cypress.config.js              # Cypress configuration
├── .cypress-cucumber-preprocessorrc.json  # Cucumber config
└── package.json                   # Dependencies and scripts
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Git

### Installation

1. **Clone the repository** (if applicable):
   ```bash
   git clone <repository-url>
   cd cypress-bdd-framework
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Verify Cypress installation**:
   ```bash
   npm run cy:verify
   ```

## 🎯 Test Execution

### Run All Tests

```bash
npm test                    # Run all tests in headless mode
npm run test:headed         # Run with browser visible
```

### Run Specific Feature Tests

```bash
npm run test:login          # Run login feature tests
npm run test:dashboard      # Run dashboard feature tests
npm run test:terminals      # Run terminals feature tests
npm run test:navigation     # Run navigation feature tests
```

### Run Tests by Browser

```bash
npm run test:chrome         # Run in Chrome
npm run test:firefox        # Run in Firefox
npm run test:edge           # Run in Edge
```

### Run Tests by Tags

```bash
npm run test:smoke          # Run smoke tests only
```

### Interactive Mode

```bash
npm run cy:open             # Open Cypress Test Runner
```

### Advanced Execution

```bash
npm run test:parallel       # Run tests in parallel
npm run test:record         # Record tests to Cypress Dashboard
```

## 📝 Writing Tests

### Feature Files (Gherkin)

Feature files use Gherkin syntax and are located in `cypress/e2e/features/`:

```gherkin
Feature: User Authentication
  As a user of the FSO Operations Dashboard
  I want to be able to log in
  So that I can access the system securely

  @smoke @authentication
  Scenario: Successful login with valid credentials
    Given I am on the login page
    When I enter valid admin credentials
    And I click the submit button
    Then I should be redirected to the dashboard
    And I should see the user profile "Jude simon"
```

### Step Definitions

Step definitions implement the Gherkin steps and are located in `cypress/e2e/step_definitions/`:

```javascript
import { Given, When, Then } from '@badeball/cypress-cucumber-preprocessor';

Given('I am on the login page', () => {
  cy.visit('/login');
  cy.url().should('include', '/login');
});

When('I enter valid admin credentials', () => {
  cy.get('input[name="email"]').type(Cypress.env('adminEmail'));
  cy.get('input[name="password"]').type(Cypress.env('adminPassword'));
});
```

### Page Objects

Page Objects encapsulate page elements and actions in `cypress/support/pages/`:

```javascript
class LoginPage {
  get emailInput() {
    return cy.get('input[name="email"]');
  }

  login(email, password) {
    this.emailInput.type(email);
    this.passwordInput.type(password);
    this.submitButton.click();
    return this;
  }
}

export default LoginPage;
```

## 🔧 Configuration

### Environment Variables

Configure in `cypress.config.js`:

```javascript
env: {
  adminEmail: 'admin@iisysgroup.com',
  adminPassword: 'password@1'
}
```

### Base URL

```javascript
baseUrl: 'http://197.253.19.78:7090'
```

### Timeouts

```javascript
defaultCommandTimeout: 10000,
pageLoadTimeout: 30000,
requestTimeout: 10000,
responseTimeout: 10000
```

### Retries

```javascript
retries: {
  runMode: 2,      # Retry failed tests 2 times in CI
  openMode: 0      # No retries in interactive mode
}
```

## 📊 Test Reports

### Cucumber Reports

Reports are generated in `cypress/reports/` after test execution:

- **JSON Report**: `cypress/reports/cucumber-json/cucumber-report.json`
- **HTML Report**: Generated from JSON (requires additional setup)
- **Messages**: `cypress/reports/cucumber-messages/cucumber-messages.ndjson`

### Screenshots and Videos

- **Screenshots**: Automatically captured on test failure in `cypress/screenshots/`
- **Videos**: Test execution videos in `cypress/videos/`

## 🎨 Best Practices

### 1. **Use Page Object Model**
   - Encapsulate page elements and actions
   - Improve maintainability and reusability
   - Reduce code duplication

### 2. **Write Clear Gherkin Scenarios**
   - Use business language
   - Keep scenarios focused and concise
   - Follow Given-When-Then structure

### 3. **Use Custom Commands**
   - Create reusable commands in `cypress/support/commands.js`
   - Example: `cy.loginAsAdmin()`

### 4. **Implement Proper Waits**
   - Use `cy.waitForPageLoad()` for page transitions
   - Avoid hard-coded `cy.wait()` when possible
   - Use assertions for dynamic waits

### 5. **Tag Your Scenarios**
   - Use `@smoke` for critical tests
   - Use `@regression` for full test suite
   - Use feature-specific tags like `@authentication`, `@terminals`

### 6. **Handle Test Data**
   - Use environment variables for credentials
   - Generate dynamic test data using helpers
   - Clean up test data after execution

## 🔍 Debugging

### Debug Failed Tests

1. **View Screenshots**: Check `cypress/screenshots/` for failure screenshots
2. **Watch Videos**: Review `cypress/videos/` for test execution videos
3. **Run in Headed Mode**: `npm run test:headed` to see browser
4. **Use Cypress Test Runner**: `npm run cy:open` for interactive debugging
5. **Add Debug Points**: Use `cy.pause()` or `cy.debug()` in tests

### Common Issues

**Issue**: Tests fail with timeout errors
- **Solution**: Increase timeout in `cypress.config.js` or use proper waits

**Issue**: Element not found
- **Solution**: Verify selectors, check if element is in viewport, add waits

**Issue**: Flaky tests
- **Solution**: Implement proper synchronization, avoid hard-coded waits

## 📚 Test Coverage

### Current Test Scenarios

#### Login Feature (7 scenarios)
- ✅ Successful login with valid credentials
- ✅ Login with invalid email
- ✅ Login with invalid password
- ✅ Login with empty credentials
- ✅ Password visibility toggle
- ✅ Forgot password link
- ✅ Successful logout

#### Dashboard Feature (9 scenarios)
- ✅ View dashboard statistics
- ✅ Navigate to terminals from dashboard
- ✅ Navigate to FSOs from dashboard
- ✅ View locations link
- ✅ Dashboard chart toggle (Weekly/Monthly)
- ✅ Navigate to different sections from sidebar
- ✅ User profile menu display

#### Terminals Feature (20 scenarios)
- ✅ View terminals list
- ✅ Search terminals (by ID, merchant name)
- ✅ Filter terminals (by status, FSO)
- ✅ Clear filters
- ✅ Pagination (next, previous, specific page)
- ✅ Navigate to Add Terminal
- ✅ Navigate to Assignment History
- ✅ Export terminals data
- ✅ Unassign all terminals
- ✅ Combined search and filter
- ✅ Edge cases (no results, missing data)

#### Navigation Feature (8 scenarios)
- ✅ Sidebar navigation visibility
- ✅ Active menu item highlighting
- ✅ Direct URL access
- ✅ Protected page access control
- ✅ Browser navigation (back/forward)
- ✅ Page refresh maintains authentication

## 🤝 Contributing

### Adding New Tests

1. **Create Feature File**: Add `.feature` file in `cypress/e2e/features/`
2. **Write Scenarios**: Use Gherkin syntax with proper tags
3. **Implement Steps**: Create step definitions in `cypress/e2e/step_definitions/`
4. **Create Page Objects**: Add page objects in `cypress/support/pages/` if needed
5. **Run Tests**: Execute and verify tests pass
6. **Update Documentation**: Document new test scenarios

### Code Standards

- Follow existing code structure and naming conventions
- Use meaningful variable and function names
- Add comments for complex logic
- Keep functions small and focused
- Write reusable and maintainable code

## 📞 Support

For issues, questions, or contributions:
- Review existing documentation
- Check Cypress documentation: https://docs.cypress.io
- Check Cucumber documentation: https://cucumber.io/docs

## 📄 License

ISC

## 🎉 Framework Features

✅ **BDD with Cucumber** - Business-readable test scenarios
✅ **Page Object Model** - Maintainable and reusable code
✅ **Custom Commands** - Reusable Cypress commands
✅ **Utility Helpers** - Common helper functions
✅ **Comprehensive Configuration** - Production-ready setup
✅ **Multiple Browsers** - Chrome, Firefox, Edge support
✅ **Parallel Execution** - Faster test execution
✅ **Automatic Retries** - Reduce flaky test failures
✅ **Screenshots & Videos** - Visual debugging
✅ **Cucumber Reports** - Detailed test reports
✅ **Tag-based Execution** - Run specific test subsets
✅ **Environment Management** - Flexible configuration

---

**Built with ❤️ using Cypress and Cucumber BDD**