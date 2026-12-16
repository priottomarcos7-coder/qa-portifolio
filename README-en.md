# Software Quality Engineering Portfolio

This repository brings together my main hands-on **Software Quality Assurance (QA)** projects, developed during my Software Quality Engineering training at EBAC.

The portfolio covers **manual testing, UI automation, REST API testing, BDD, mobile testing, unit testing, performance testing, DevOps, Docker, and Artificial Intelligence applied to QA**.

> **Career goal:** work as a **QA Analyst / Software Quality Engineer**, contributing to application quality through analysis, testing, automation, and continuous improvement.

---

## About My Education

I completed the **Software Quality Engineering course at EBAC**, developing practical knowledge of the quality process, from requirements analysis and test planning to automation, continuous integration, and results analysis.

I also hold a **Bachelor's degree in Business Administration**, which supports my organization, process-oriented mindset, problem analysis, and results tracking.

---

# Portfolio Highlights

## Main Project — REST API Test Automation

### Reading Hub — API Testing

REST API test automation project built with Cypress and JavaScript.

Positive and negative scenarios were covered, including HTTP status codes, API responses, and business rules using **GET, POST, PUT, and DELETE** operations.

**Technologies:** Cypress, JavaScript, REST API, Git, and GitHub.

**Key skills demonstrated:**
- API test automation
- Response validation
- Positive and negative testing
- Business rule validation
- Test organization and maintenance

[View the project](https://github.com/priottomarcos7-coder/hub-de-leitura-api-teste)

## E2E Project — Swag Labs with Cypress

Hands-on end-to-end automation project for a demo online store, with positive and negative scenarios for login, cart, and checkout.

**Technologies:** Cypress, JavaScript, Node.js, npm, and GitHub Actions.

**Project highlights:**
- 9 automated login, cart, and checkout scenarios
- Page Object pattern for test organization
- HTML report showing the result of each scenario
- Automatic screenshots when a test fails in headless mode
- Continuous execution through GitHub Actions, with downloadable result artifacts

[View the project and execution instructions](https://github.com/priottomarcos7-coder/cypress-swag-labs)

## E2E Project — Playwright + GitHub Actions

End-to-end test automation project for the Automation Exercise demo application, built with Playwright and JavaScript. The suite contains **24 test scenarios** covering navigation, product search, authentication, registration, cart flows, reviews, and other application features.

**Technologies:** Playwright, JavaScript, Node.js, Page Object Model (POM), GitHub Actions, and HTML Report.

**Project highlights:**
- 24 automated scenarios, including positive and negative flows
- Test organization using the Page Object Model
- Continuous execution through GitHub Actions on pushes and pull requests
- Automated execution on Chromium
- HTML report generated and stored as an artifact for 30 days

[View the Playwright project and test details](https://github.com/priottomarcos7-coder/playwright-automation-tests)

## BDD Project — Cypress + Cucumber

End-to-end automation project with six Gherkin scenarios covering direct access to Cucumber documentation, navigation after page reload, and responsive checks at mobile and desktop viewport sizes.

**Technologies:** Cypress 14, JavaScript, Cucumber, Gherkin, BDD, and GitHub Actions.

**What the project demonstrates:**
- Scenario organization with `@smoke` and `@regression` tags
- Route and page-heading validation
- Horizontal overflow checks at different viewport sizes
- Separate full-suite, Smoke, and Regression runs in GitHub Actions
- Cucumber reports and execution evidence artifacts

[View the project and test details](https://github.com/priottomarcos7-coder/cucumber-cypress-exemplo)

---

# Projects by Knowledge Area

## 1. Agile Practices, Analysis, and Quality Reporting

### Test Analysis and Planning

During my training, I worked on user story analysis, ambiguity identification, questions for product stakeholders, and test scenario design.

Techniques included:
- Positive and negative scenarios
- Boundary values
- Equivalence partitioning
- Risk analysis
- Test strategy
- Test plan
- Risk-based prioritization
- AI support for test creation and review

These activities demonstrate the ability to **understand a problem before deciding how to test it**, as well as document and communicate identified risks.

## 2. UI Automation with Cypress

### Reading Hub — UI Testing

End-to-end automation project for a web application, focused on validating functional flows and expected behavior.

**Technologies:** Cypress and JavaScript.

**Skills:** web automation, functional testing, end-to-end testing, and validation of critical flows.

[View the project](https://github.com/priottomarcos7-coder/hub-de-leitura-teste-ui-task)

### E2E Automation with Playwright

Web automation project with 24 scenarios, JavaScript, and Playwright, structured with the Page Object Model and integrated with GitHub Actions for continuous execution.

[View the project](https://github.com/priottomarcos7-coder/playwright-automation-tests)

## 3. Advanced UI Testing and BDD

### Cypress + Cucumber

End-to-end automation project using **BDD**, with six Cucumber/Gherkin scenarios validating access to the public Cucumber documentation.

**Test coverage:**
- Direct access to the introduction, API reference, and FAQ pages
- Navigation after page reload
- Responsive checks at mobile (390 × 844) and desktop (1366 × 768) viewport sizes
- Validation that the document does not exceed the browser viewport horizontally

**Technologies:** Cypress 14, JavaScript, Cucumber, Gherkin, BDD, and GitHub Actions.

The pipeline separately runs the complete suite, Smoke, and Regression tests, and provides execution reports and evidence.

[View the project](https://github.com/priottomarcos7-coder/cucumber-cypress-exemplo)

## 4. REST API Testing

### Reading Hub API Automation

This project demonstrates practical application of the knowledge developed in the API testing modules.

The tests cover endpoints, HTTP status codes, responses, business rules, and different request methods.

[View the project](https://github.com/priottomarcos7-coder/hub-de-leitura-api-teste)

### Product Catalog API

A REST API for product registration and management, developed to practice automated API testing. It includes CRUD operations, data validation, interactive Swagger documentation, and Cypress automated tests integrated with GitHub Actions.

**Technologies:** Node.js, Express, Cypress, Swagger/OpenAPI, and GitHub Actions.

**Skills demonstrated:**
- REST API test automation
- HTTP response and business rule validation
- Testing product creation, retrieval, update, and deletion flows
- Endpoint documentation with Swagger
- Continuous test integration with GitHub Actions

[View the Product Catalog API project](https://github.com/priottomarcos7-coder/api-catalogo-produtos)

## 5. DevOps and Continuous Quality

### CI/CD — Jenkins and GitHub Actions

Project focused on integrating test automation with **CI/CD** practices, showing how tests can be part of a continuous development and delivery workflow.

**Technologies:** Jenkins, GitHub Actions, Git, GitHub, and test automation.

[View the project](https://github.com/priottomarcos7-coder/ci-cd-teste-exemplo)

## 6. Docker for QA

### Docker + Cypress

Project using containers to simplify configuration and execution of application components and the test environment.

**Technologies:** Docker, Docker Compose, Cypress, and Node.js.

**Skills:** containerization, environment configuration, and integration between the application and automated tests.

[View the project](https://github.com/priottomarcos7-coder/docker-gms)

## 7. Mobile Testing

### Android Mobile Automation

Mobile test automation project for an Android application using Appium and WebdriverIO.

**Technologies:** Appium, WebdriverIO, Android, Mocha, and JavaScript.

**Skills:** mobile automation, Android testing, element identification, and automated test structure.

[View the project](https://github.com/priottomarcos7-coder/Exerc-cio-M26-EBAC-Wdio)

## 8. Unit Testing

### JavaScript + Jest

Unit testing project for isolated functions and rules, with the goal of improving reliability and code maintainability.

**Technologies:** JavaScript, Jest, unit testing, and code coverage.

[View the project](https://github.com/priottomarcos7-coder/Exerc-cio-M28-teste-jest)

## 9. Performance Testing

### K6 and JMeter

Projects developed to learn and apply performance testing, covering load, virtual users, execution time, and results analysis.

**Technologies:** K6, JMeter, load testing, and performance metrics.

[View the K6 project](https://github.com/priottomarcos7-coder/Exerc-cio-M22-EBAC-K6)

## 10. Artificial Intelligence Applied to QA

### Testing with AI

Project demonstrating the use of Artificial Intelligence as support for the Software Quality process.

Activities included:
- Prompt engineering
- Requirements analysis
- Risk identification
- Test scenario creation
- Prompt refinement
- Critical review of AI-generated results

The goal was to use AI as a **support tool**, while keeping human analysis and validation central to evaluating its results.

[View the project](https://github.com/priottomarcos7-coder/testes-IA)

---

# Skills Developed

### Testing and Quality
- Functional testing
- Regression testing
- Integration testing
- REST API testing
- End-to-end testing
- Unit testing
- Mobile testing
- Performance testing
- Risk analysis
- Test planning
- BDD

### Automation
- Cypress
- Playwright
- JavaScript
- Jest
- Cucumber/Gherkin
- Appium
- WebdriverIO

### DevOps and Tools
- Jenkins
- GitHub Actions
- Docker
- Docker Compose
- Git
- GitHub

### Data and Analysis
- SQL
- MongoDB
- DevTools
- Lighthouse
- WAVE
- Postman

### Performance
- K6
- JMeter

### Artificial Intelligence
- Prompt engineering
- AI applied to testing
- Critical analysis of AI-generated results

---

# What This Portfolio Demonstrates

Beyond presenting tools, these projects show my development across different stages of the quality process:

**Analyze → Plan → Test → Automate → Integrate → Evaluate Results → Improve**

I have focused not only on technical knowledge, but also on **analysis, organization, problem-solving, adaptability to different tools, and understanding the impact of quality on a product**.

---

# Education

🎓 **Software Quality Engineering — EBAC**  
Course completed.

🎓 **Business Administration — Bachelor's Degree**  
Degree completed.

---

# Main Technologies

**JavaScript • Cypress • Playwright • Jest • Cucumber/Gherkin • Appium • WebdriverIO • Postman • SQL • MongoDB • Docker • Jenkins • GitHub Actions • K6 • JMeter • Git • GitHub • DevTools • Lighthouse • WAVE • AI**

---

## Contact

**GitHub:** [priottomarcos7-coder](https://github.com/priottomarcos7-coder)  
**LinkedIn:** [priottomarcos7-coder](https://www.linkedin.com/in/marcos-vinicius-priotto-qa/)

This portfolio is a work in progress and will be updated as I develop new projects, continue learning, and gain professional experience.
