1) Implicit vs Explicit Wait

Implicit Wait – global timeout applied to all element searches.

Explicit Wait – used for specific conditions (e.g. visibility, clickability).

Do not mix both; prefer explicit waits for dynamic pages.
Sources:

[https://stackoverflow.com/questions/71740215/difference-between-driver-implicitly-wait20-and-webdriverwaitdriver-20](https://stackoverflow.com/questions/71740215/difference-between-driver-implicitly-wait20-and-webdriverwaitdriver-20?utm_source=chatgpt.com)

[https://ultimateqa.com/explicit-and-implicit-waits/](https://ultimateqa.com/explicit-and-implicit-waits/?utm_source=chatgpt.com)

2) findElement vs findElements

findElement throws NoSuchElementException if the element is not found.

findElements returns an empty list, not an exception.
Source:

[https://sqa.stackexchange.com/questions/14190/how-to-continue-script-when-element-is-not-found-in-selenium](https://sqa.stackexchange.com/questions/14190/how-to-continue-script-when-element-is-not-found-in-selenium?utm_source=chatgpt.com)

3) NoSuchElementException vs TimeoutException

NoSuchElementException: element not found in the DOM at search time.

TimeoutException: condition in explicit wait didn’t complete in time.
Source:

[https://stackoverflow.com/questions/19289619/selenium-webdriver-with-java-nosuchelementexception-timeout](https://stackoverflow.com/questions/19289619/selenium-webdriver-with-java-nosuchelementexception-timeout?utm_source=chatgpt.com)

4) StaleElementReferenceException

Causes: the DOM changed, element was re-rendered, removed, or switched frames.
Solutions:

Re-locate the element before interacting again.

Use WebDriverWait after DOM updates.
Sources:

[https://www.browserstack.com/guide/stale-element-reference-exception-selenium](https://www.browserstack.com/guide/stale-element-reference-exception-selenium?utm_source=chatgpt.com)

[https://stackoverflow.com/questions/16166261/selenium-webdriver-how-to-resolve-stale-element-reference-exception](https://stackoverflow.com/questions/16166261/selenium-webdriver-how-to-resolve-stale-element-reference-exception?utm_source=chatgpt.com)

5) CSS vs XPath

CSS selectors are faster, simpler, and more readable.

XPath supports complex hierarchies and conditional queries.

In ~80% of cases, CSS is preferred.
Sources:

[https://stackoverflow.com/questions/47267591/cssselector-vs-xpath-for-selenium](https://stackoverflow.com/questions/47267591/cssselector-vs-xpath-for-selenium?utm_source=chatgpt.com)

[https://www.lambdatest.com/blog/xpath-vs-css-selectors/](https://www.lambdatest.com/blog/xpath-vs-css-selectors/?utm_source=chatgpt.com)

https://sqa.stackexchange.com/questions/41597/css-vs-xpath-vs-id

6) Page Object Model

Each page or component is represented by its own class.

Locators and UI actions live inside page classes; tests hold only logic/assertions.

Increases maintainability and readability.
Source:

[https://stackoverflow.com/questions/7997858/page-object-model-best-practices-in-selenium](https://stackoverflow.com/questions/7997858/page-object-model-best-practices-in-selenium?utm_source=chatgpt.com)

7) Headless Chrome: Limitations

Different rendering metrics due to no GUI.

Some websites detect “headless” mode and behave differently.

Certain JS or CSS may work differently compared to normal mode.
Sources:

[https://stackoverflow.com/questions/tagged/google-chrome-headless](https://stackoverflow.com/questions/tagged/google-chrome-headless?utm_source=chatgpt.com)

[https://stackoverflow.com/questions/53657215/how-to-run-headless-chrome-with-selenium-in-python](https://stackoverflow.com/questions/53657215/how-to-run-headless-chrome-with-selenium-in-python?utm_source=chatgpt.com)

8) Why Implicit + Explicit Cause Delays

Explicit wait repeatedly polls elements; with implicit wait enabled, each poll adds extra delay.

Use only explicit waits for better control.
Source:

[https://groups.google.com/g/selenium-users/c/ESKQDWy3Mvg](https://groups.google.com/g/selenium-users/c/ESKQDWy3Mvg?utm_source=chatgpt.com)

9) Keep Chrome Open After Test (detach)

Java Example:

ChromeOptions options = new ChromeOptions();
options.setExperimentalOption("detach", true);
WebDriver driver = new ChromeDriver(options);


Sources:

[https://github.com/SeleniumHQ/selenium/issues/10188](https://github.com/SeleniumHQ/selenium/issues/10188?utm_source=chatgpt.com)

[https://stackoverflow.com/questions/67738780/python-selenium-detach-option-not-working](https://stackoverflow.com/questions/67738780/python-selenium-detach-option-not-working?utm_source=chatgpt.com)

10) Java: == vs .equals()

== compares object references.

.equals() compares actual string content.
Source:

[https://stackoverflow.com/questions/513832/how-do-i-compare-strings-in-java](https://stackoverflow.com/questions/513832/how-do-i-compare-strings-in-java?utm_source=chatgpt.com)

11) Java: List vs ArrayList

List is an interface, ArrayList is a concrete implementation.

Use List for variables and parameters to allow flexible implementations.
Source:

[https://stackoverflow.com/questions/2279030/type-list-vs-type-arraylist-in-java](https://stackoverflow.com/questions/2279030/type-list-vs-type-arraylist-in-java?utm_source=chatgpt.com)

12) JUnit: assertEquals vs assertTrue

assertEquals(expected, actual) shows clear difference messages.

assertTrue(condition) only checks a boolean, less descriptive.
Source:

[https://stackoverflow.com/questions/5149167/assertequals-vs-asserttrue](https://stackoverflow.com/questions/5149167/assertequals-vs-asserttrue?utm_source=chatgpt.com)

13) visibilityOfElementLocated vs presenceOfElementLocated

presence: element exists in the DOM (may be invisible).

visibility: element exists and is visible (size > 0, not hidden).
Source:

[https://stackoverflow.com/questions/41191729/difference-between-visibilityofelementlocated-and-presenceofelementlocated](https://stackoverflow.com/questions/41191729/difference-between-visibilityofelementlocated-and-presenceofelementlocated?utm_source=chatgpt.com)

14) Maven Surefire: Run a Single Test
# Run a single test class
mvn -Dtest=ClassName test
# Run a single test method
mvn -Dtest=ClassName#methodName test


Source:

[https://stackoverflow.com/questions/13224155/how-to-run-a-single-test-method-with-maven](https://stackoverflow.com/questions/13224155/how-to-run-a-single-test-method-with-maven?utm_source=chatgpt.com)

15) Stable Locators: data-* Attributes

Use data-* attributes (e.g. data-testid) for testing hooks.

These attributes don’t affect the UI and remain stable after redesigns.
Source:

[https://stackoverflow.com/questions/31818513/using-data-attributes-for-testing](https://stackoverflow.com/questions/31818513/using-data-attributes-for-testing?utm_source=chatgpt.com)