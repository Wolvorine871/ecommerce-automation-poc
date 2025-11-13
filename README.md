# EcommercePOC Project

## Overview
EcommercePOC is a Proof of Concept (POC) automation framework for testing the functionalities of an e-commerce web application (https://www.saucedemo.com). It uses Selenium WebDriver, TestNG, and ExtentReports for automated UI testing and reporting.

## Features
- Automated UI tests for login, cart, checkout, and inventory pages
- Page Object Model (POM) design pattern
- Data-driven testing using TestNG and external data files
- ExtentReports integration for rich HTML test reports
- Log4j logging for test execution
- Screenshots on failure

## Project Structure
```
EcommercePOC-Project-master/
  EcommercePOC/
    src/
      main/java/com/ecommercepoc/
        actiondriver/        # Custom actions for WebDriver
        base/               # Base test class and setup
        dataprovider/       # Data providers for tests
        pageobjects/        # Page Object Model classes
        utility/            # Utilities (logging, reporting, etc.)
      test/java/com/ecommercepoc/testcases/ # TestNG test cases
      resources/TestData/   # Test data files
    Configuration/          # config.properties for environment setup
    Logo/                   # Project logo
    Logs/                   # Log files
    ScreenShots/            # Screenshots on failure
    test-output/            # TestNG and ExtentReports output
    pom.xml                 # Maven build file
    extent-config.xml       # ExtentReports configuration
    log4j.xml               # Log4j configuration
```

## Setup & Installation
1. **Clone the repository**
   ```
   git clone <repo-url>
   ```
2. **Import as Maven Project**
   - Open in Eclipse/IntelliJ/VS Code
   - Ensure Maven is installed
3. **Configure properties**
   - Edit `Configuration/config.properties` for browser, URL, etc.
4. **Install dependencies**
   - Maven will auto-download dependencies from `pom.xml`

## Running Tests
- To run all tests:
  ```
  mvn clean test
  ```
- To run specific TestNG suites:
  ```
  mvn test -DsuiteXmlFile=testng_smoke.xml
  mvn test -DsuiteXmlFile=testng_all.xml
  ```
- Test reports are generated in `test-output/ExtentReport/MyReport.html` and `test-output/index.html`

## Dependencies
Main dependencies (see `pom.xml`):
- Selenium Java
- TestNG
- WebDriverManager
- ExtentReports
- Log4j
- Apache POI (Excel data)
- Commons IO

## Author
- Deepak Jain (`deepak.j`)

## License
This project is for demonstration and educational purposes.
