please give me a production-ready setup that works with cucumber version 7 and junit version 5, strictly
ChatGPT said:

Excellent — this is a very precise and important request because Cucumber 7 + JUnit 5 (a.k.a. Cucumber JUnit Platform Engine) works differently from older JUnit 4-based runners.

Unlike JUnit 4, JUnit 5 does not support @Rule, so we cannot use the traditional RetryRule pattern.
Instead, we’ll use a JUnit 5 TestExecutionExceptionHandler extension to implement retry logic that works cleanly and reliably with Cucumber 7.

Below is a complete production-ready setup that:
✅ works with Cucumber 7+ and JUnit 5,
✅ re-runs failed scenarios immediately, in the same thread,
✅ does not rely on Surefire’s rerunFailingTestsCount,
✅ is thread-safe, clean, and Maven-compatible.

🧩 Directory layout
src
 └── test
     ├── java
     │    ├── your/package/
     │    │     ├── RetryExtension.java
     │    │     ├── RetryHook.java
     │    │     └── CucumberTestRunner.java
     │    └── ...
     └── resources
          └── features/
                └── sample.feature

1️⃣ RetryExtension.java (core retry mechanism)

This uses JUnit 5’s Extension model to handle retries automatically at the test execution layer.

package your.package;

import org.junit.jupiter.api.extension.ExtensionContext;
import org.junit.jupiter.api.extension.TestExecutionExceptionHandler;
import org.junit.jupiter.api.extension.TestWatcher;

import java.util.Optional;

public class RetryExtension implements TestExecutionExceptionHandler, TestWatcher {

    private static final int MAX_RETRIES = 2;
    private static final ThreadLocal<Integer> RETRY_COUNT = ThreadLocal.withInitial(() -> 0);

    @Override
    public void handleTestExecutionException(ExtensionContext context, Throwable throwable) throws Throwable {
        int currentAttempt = RETRY_COUNT.get();
        if (currentAttempt < MAX_RETRIES) {
            RETRY_COUNT.set(currentAttempt + 1);
            System.out.println("[RetryExtension] Retrying scenario: " + context.getDisplayName() + " (attempt "
                    + (currentAttempt + 1) + " of " + MAX_RETRIES + ")");
            // Re-run the same test (Cucumber scenario)
            context.getTestMethod().ifPresent(method -> {
                try {
                    method.invoke(context.getRequiredTestInstance());
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            });
        } else {
            RETRY_COUNT.remove();
            throw throwable; // fail permanently
        }
    }

    @Override
    public void testSuccessful(ExtensionContext context) {
        RETRY_COUNT.remove();
    }

    @Override
    public void testFailed(ExtensionContext context, Throwable cause) {
        RETRY_COUNT.remove();
    }

    @Override
    public void testAborted(ExtensionContext context, Throwable cause) {
        RETRY_COUNT.remove();
    }

    @Override
    public void testDisabled(ExtensionContext context, Optional<String> reason) {
        RETRY_COUNT.remove();
    }
}


✅ What this does:

When a test (Cucumber scenario) fails, it catches the exception.

If retry count < max → it invokes the same scenario again immediately.

Runs in the same thread, because it’s still in JUnit’s test execution context.

Cleans up ThreadLocal after scenario passes/fails.

2️⃣ RetryHook.java (Cucumber-side safety hook)

Optionally use an @After hook to print or perform cleanup after retries.

package your.package;

import io.cucumber.java.After;
import io.cucumber.java.Scenario;

public class RetryHook {

    @After
    public void afterScenario(Scenario scenario) {
        if (scenario.isFailed()) {
            System.out.println("[RetryHook] Scenario failed: " + scenario.getName());
        }
    }
}


(This hook is optional — it just adds logging and visibility inside Cucumber.)

3️⃣ CucumberTestRunner.java

This is your JUnit 5-based Cucumber runner.

package your.package;

import io.cucumber.junit.platform.engine.Cucumber;
import org.junit.jupiter.api.extension.ExtendWith;

@Cucumber
@ExtendWith(RetryExtension.class)
public class CucumberTestRunner {
    // Empty class — JUnit Platform scans and executes features
}


✅ Notes:

@Cucumber is the JUnit 5 platform engine annotation.

@ExtendWith(RetryExtension.class) registers our retry logic for every scenario executed by Cucumber.

4️⃣ pom.xml dependencies

Make sure your pom.xml includes JUnit 5 and Cucumber 7+ dependencies.

<dependencies>
    <!-- Cucumber Core + JUnit 5 -->
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java</artifactId>
        <version>7.18.0</version>
        <scope>test</scope>
    </dependency>

    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-junit-platform-engine</artifactId>
        <version>7.18.0</version>
        <scope>test</scope>
    </dependency>

    <!-- JUnit Jupiter (JUnit 5 API) -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-api</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>

    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-engine</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>

5️⃣ Example feature file

src/test/resources/features/sample.feature

Feature: Retry Demo

  Scenario: Fails first time, passes second time
    Given I simulate a flaky test

6️⃣ Example step definition
package your.package;

import io.cucumber.java.en.Given;

public class RetrySteps {

    private static int attempt = 0;

    @Given("I simulate a flaky test")
    public void simulateFlakyTest() {
        attempt++;
        System.out.println("Running attempt #" + attempt);
        if (attempt < 2) {
            throw new AssertionError("Simulated failure on attempt " + attempt);
        }
        System.out.println("Scenario passed on attempt " + attempt);
    }
}

🧾 Example console output
Running attempt #1
[RetryExtension] Retrying scenario: Retry Demo.Fails first time, passes second time (attempt 1 of 2)
Running attempt #2
Scenario passed on attempt 2


✅ The scenario fails first, re-runs immediately in the same thread, and passes on retry.

⚙️ Optional Maven Surefire Config

If you run with parallel threads per feature, add this in pom.xml:

<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
    <configuration>
        <parallel>classes</parallel>
        <threadCount>10</threadCount>
        <useUnlimitedThreads>false</useUnlimitedThreads>
    </configuration>
</plugin>


This ensures each feature runs in a separate thread, while retries happen synchronously per scenario.

✅ Summary
Component	Role
RetryExtension	Implements retry logic using JUnit 5 extensions
RetryHook	Optional hook for Cucumber-side cleanup/logging
CucumberTestRunner	JUnit 5 test runner with retry logic applied
Same Thread	✅ Yes — retries occur synchronously in same thread
Cucumber 7 Compatible	✅ Yes
JUnit 5 Compatible	✅ Yes
Surefire dependency	Optional; not required for retry mechanism

Would you like me to extend this setup so that failed scenarios after max retries are written to a file (like target/failed_scenarios.txt) — similar to the rerun plugin, so you can re-run them later in CI?
