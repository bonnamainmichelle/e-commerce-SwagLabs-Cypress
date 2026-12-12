
<div align="center">

# 🛒 Swag Labs — Cypress Test Automation

### End-to-End Testing · Cypress · JavaScript

**WEB AUTOMATION · E-COMMERCE TESTING · QUALITY ASSURANCE**

*Automating an e-commerce shopping workflow to practice functional validation and end-to-end software testing.*

### 🛠️ Technologies & Tools

![Cypress](https://img.shields.io/badge/Cypress-17202C?style=for-the-badge&logo=cypress&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)

---

`LOGIN` → `SORT PRODUCTS` → `ADD TO CART` → `REMOVE ITEMS` → `CHECKOUT` → `VALIDATE`

</div>

---

## 📖 About the Project

This repository contains an automated end-to-end test for the [SauceDemo](https://www.saucedemo.com/) e-commerce demonstration application.

The project was developed using **Cypress and JavaScript** to automate a shopping workflow, from user authentication to order confirmation.

The test interacts with application elements, performs product sorting and shopping cart operations, completes the checkout process, and verifies that the order confirmation image is visible.

The project demonstrates practical experience with browser automation, element selectors, user interactions, and basic functional assertions.

---

## 🎯 Test Objectives

The automated scenario exercises the following operations:

- 🔐 Log in using a demonstration account.
- 📦 Sort products by name in descending order.
- 🛒 Add three products to the shopping cart.
- 🔄 Sort products by price, from lowest to highest.
- ➕ Add two additional products to the cart.
- 🗑️ Remove two products from the cart.
- 💳 Proceed through the checkout workflow.
- 📝 Enter demonstration customer information.
- ✅ Complete the purchase.
- 🔍 Verify that the order confirmation image is visible.

**Expected result:** The checkout process reaches the confirmation page and the `.pony_express` element is visible.

The current automated test contains one end-to-end scenario. It does not provide comprehensive application coverage.

---

## 🧩 Project Structure

```text
cypress/
├── e2e/
│   └── swagLabs.cy.js
├── fixtures/
│   └── example.json
├── support/
│   ├── commands.js
│   └── e2e.js
└── videos/
    └── swagLabs.cy.js.mp4
```

### Main Files

| File | Description |
|---|---|
| `swagLabs.cy.js` | Automated shopping and checkout scenario |
| `example.json` | Default Cypress example fixture |
| `commands.js` | Cypress custom command template |
| `e2e.js` | Cypress support file |
| `swagLabs.cy.js.mp4` | Recorded test execution included in the repository |

The repository includes a test recording but does not contain a complete Node.js package manifest or Cypress configuration in the supplied version.

---

## ⚙️ Prerequisites

To prepare a local execution environment, install:

- Node.js and npm
- A supported browser
- Git (optional)

Verify Node.js and npm:

```bash
node --version
npm --version
```

Official documentation:

- [Cypress](https://docs.cypress.io/)
- [Node.js](https://nodejs.org/)

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/bonnamainmichelle/e-commerce-SwagLabs-Cypress.git
```

Navigate to the project directory:

```bash
cd e-commerce-SwagLabs-Cypress
```

### 2. Initialize the Node.js Project

The supplied repository does not include a `package.json` file.

Create one locally:

```bash
npm init -y
```

### 3. Install Dependencies

Install Cypress and the slowdown utility used by the test:

```bash
npm install --save-dev cypress cypress-slow-down
```

The test imports `slowCypressDown` from `cypress-slow-down` to introduce a delay between Cypress commands.

### 4. Configure Cypress

Open Cypress:

```bash
npx cypress open
```

If prompted, select **E2E Testing** and complete the Cypress configuration process.

Choose an available browser and select the test specification:

```text
cypress/e2e/swagLabs.cy.js
```

**Note:** These steps describe the intended local setup. The project has not been validated against a specific current Cypress or Node.js version, and compatibility adjustments may be required.

---

## ▶️ Running the Test

### Interactive Mode

```bash
npx cypress open
```

Select the E2E specification to execute the shopping workflow in the browser.

### Headless Mode

After configuring Cypress, run:

```bash
npx cypress run --spec "cypress/e2e/swagLabs.cy.js"
```

Cypress will execute the selected specification and report the result.

---

## 🧪 Test Scenario

| Step | Automated Action |
|---|---|
| 1 | Open the SauceDemo application |
| 2 | Authenticate with the standard demonstration user |
| 3 | Sort products by name (Z to A) |
| 4 | Add three products |
| 5 | Sort products by price (low to high) |
| 6 | Add two additional products |
| 7 | Open the shopping cart |
| 8 | Remove two selected products |
| 9 | Proceed to checkout |
| 10 | Enter demonstration customer details |
| 11 | Complete the order |
| 12 | Assert that the confirmation image is visible |

### Validation

The current test uses the following Cypress assertion:

```javascript
cy.get('.pony_express').should('be.visible')
```

This checks the visibility of the confirmation image.

Additional assertions would be needed to independently validate product quantities, cart totals, and checkout information.

---

## 📊 Execution Evidence

The repository includes a recorded browser test execution:

```text
cypress/videos/swagLabs.cy.js.mp4
```

This recording provides an example of the automated workflow.

The presence of a recording does not establish compatibility with the latest Cypress version or guarantee that the test passes against the current application.

---

## 🏗️ Test Automation Approach

The implementation uses:

- **Cypress commands** to interact with browser elements.
- **CSS and data-test selectors** to locate application components.
- **JavaScript** to define the automated scenario.
- **Cypress assertions** to verify expected UI behavior.
- **cypress-slow-down** to control execution pacing.

The test currently uses a single specification with sequential actions.

The implementation does not yet include Page Object Model abstractions, custom reusable login commands, or independent test cases for each shopping operation.

---

## 🔍 Known Limitations

- The repository requires local dependency installation and Cypress configuration.
- The scenario uses demonstration credentials and customer data directly in the test.
- The test depends on the availability and behavior of the external SauceDemo application.
- Product identifiers and CSS selectors may change.
- Only the final confirmation image is explicitly asserted.
- No automated CI/CD workflow is included in the supplied project.

These limitations describe the current implementation and provide opportunities for future improvements.

---

## 📈 Potential Improvements

Future technical enhancements may include:

- Extracting authentication into reusable custom commands.
- Introducing environment-based test configuration.
- Organizing test cases by functionality.
- Adding assertions for cart contents and order details.
- Using fixtures for test data management.
- Implementing additional positive and negative scenarios.
- Integrating automated execution with GitHub Actions.
- Improving test reporting and diagnostic evidence.

These items are possible future enhancements, not currently implemented features.

---

## 👩‍💻 Author

**Michelle Bonnamain**

QA Automation Engineer · Software Quality Engineering

- **GitHub:** [bonnamainmichelle](https://github.com/bonnamainmichelle)
- **LinkedIn:** [Michelle Bonnamain](https://www.linkedin.com/in/michelle-bonnamain/)

---

<div align="center">

**"Quality is not just about finding defects,**  
**but about building confidence through evidence."**

</div>
