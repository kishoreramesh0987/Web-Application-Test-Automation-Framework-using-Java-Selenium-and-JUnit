# Java Automation Testing Project

Tests a practice shopping website (https://www.saucedemo.com) using
Java + Selenium + JUnit 5 + Maven, with the Page Object pattern.

## Software needed
1. JDK 17 or newer - https://adoptium.net
2. IntelliJ IDEA Community (free) - https://www.jetbrains.com/idea/download
   (it includes Maven, so you do not need to install Maven separately)
3. Google Chrome - https://www.google.com/chrome
4. Git (optional, for GitHub) - https://git-scm.com/downloads

## How to run
1. Unzip this folder.
2. IntelliJ: File > Open > select the folder (the one containing pom.xml).
   Wait until the dependencies finish downloading (bottom-right progress bar).
3. Right-click the `src/test/java` folder > Run 'All Tests'.
   Chrome opens and the tests run by themselves.

Command line alternative (needs Maven installed):
    mvn test                     # visible browser
    mvn test -Dheadless=true     # no browser window

## What is inside
- base/BaseTest.java          opens and closes Chrome for every test
- base/ScreenshotOnFailure    saves a screenshot in /screenshots when a test fails
- pages/                      one class per web page (Page Object pattern)
- tests/                      the actual test cases
- .github/workflows/tests.yml runs the tests automatically on GitHub every push and every night

## Ideas to extend (make it your own)
- Add a checkout test and a logout test
- Add test data from a CSV file
- Add an HTML report (Allure or ExtentReports)
- Send the result to Telegram/email at the end of the GitHub Actions run
