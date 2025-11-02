# Getting Started Guide 🚀

A simple step-by-step guide to help you set up and run your first Zerocode test successfully.

---

## 📖 Table of Contents
- [Minimum System Requirements](#minimum-system-requirements)
- [Step 1: Add Dependencies](#step-1-add-dependencies)
- [Step 2: Create a Scenario File (JSON/YAML)](#step-2-create-a-scenario-file-jsonyaml)
- [Step 3: Define Environment Config](#step-3-define-environment-config)
- [Step 4: Write and Run Your First Test](#step-4-write-and-run-your-first-test)
- [Step 5: Verify Test Results](#step-5-verify-test-results)
- [Example User Journey Test](#example-user-journey-test)
- [Try It Yourself](#try-it-yourself)

---
## 🧩 Minimum System Requirements
- **JDK:** 8 or higher (11, 17, 21, 23 supported)
- **JUnit:** 4.12 or JUnit 5 (for load/performance testing)

📘 For verified Java versions, see the [CI build matrix](https://github.com/authorjapps/zerocode/issues/714#issuecomment-2933761190).

💡 If you get errors on newer Java versions, please raise an issue [here](https://github.com/authorjapps/zerocode/issues/new/choose).

---

## 🧱 Step 1: Add Dependencies

Add the following Maven dependency to your `pom.xml` under `test` scope:

```xml
<dependency>
    <groupId>org.jsmart</groupId>
    <artifactId>zerocode-tdd</artifactId>
    <version>1.3.x</version> <!-- Pick the latest release -->
    <scope>test</scope>
</dependency>
```
🔗 **Latest release:** [1.3.x - Click here](https://search.maven.org/search?q=a:zerocode-tdd)

## 🧾 Step 2: Create a Scenario File (JSON/YAML)

**Example JSON Scenario:**
```javaScript
                          hello_world_scenario_happy_path.json
                          ------------------------------------
{
    "scenarioName": "Validate the GET api @@Richard",     // <--- Free text with author meta data
    "steps": [
        {
            "name": "get_user_details",                   // <--- Hook for next step
            "url": "/users/octocat",                      // <--- Http URL relative to the host
            "method": "GET",                              // <--- Http method GET, PUT, POST or DELETE etc
            "retry": { 
                "max": 5, 
                "delay": 500                              // <--- configurable retry options
            },
            "request": {
                "headers": {
                    "Content-Type": "application/json"    // <--- Http request headers
                },
                "queryParams":{
                    "type": "user"                        // <--- Http query params
                }
            },
            "verify": {
                "status": 200,                            // <--- Http status code
                "headers": {
                    "Content-Type": [
                        "application/json; charset=utf-8" // <--- Http response headers
                    ]
                },
                "body": {
                    "login": "octocat"                    // <--- Http response payload
                }
            }
        }
    ]
}
```


**YAML equivalent:** (optional -- use this if you prefeer YAML)
```yaml
scenarioName: Validate the GET api @@Richard              
steps:
 -
  name: get_user_details                                  // <--- Hook for next step
  url: /users/octocat                                     // <--- Http URL relative to the host
  method: GET                                             // <--- Http method GET, PUT, POST or DELETE etc
  retry:
   max: 3                                                 // <--- configurable retry options
   delay: 1000
  request:
   headers:
    Content-Type: application/json                        // <--- Http request headers
   queryParams:
    type: user                                            // <--- Http query params
  verify:
   status: 200                                            // <--- Http status code
   headers:
    Content-Type:
     - application/json; charset=utf-8                    // <--- Http response headers
   body:                                                  // <--- Http response payload
    login: octocat
```

## ⚙️ Step 3: Define Environment Config

Create a file named `github_host.properties` with the following:

```properties
web.application.endpoint.host=https://api.github.com
web.application.endpoint.port=443
web.application.endpoint.context=
```

This defines your test environment — the base URL and connection details.


---

## 🧪 Step 4: Write and Run Your First Test

```java
@TargetEnv("github_host.properties")
@RunWith(ZeroCodeUnitRunner.class)
public class JustHelloWorldTest {

    @Test
    @Scenario("helloworld/hello_world_scenario_happy_path.json")
    public void testGet() throws Exception {
        // No code needed — scenario file drives the test!
    }
}
```


✅ Run this class as a **JUnit Test** — and see your first API test execute end-to-end.

---

## 📊 Step 5: Verify Test Results

After running the test:
- Check the JUnit console/log output for status.  
- A report folder will be generated under `/target` (default).  
- The detailed HTML report shows each step, request/response, and validation.

---


## 🧭 Example User Journey Test

Explore the [User-Journey CRUD example](https://github.com/authorjapps/zerocode/wiki/User-journey:-Create,-Update-and-GET-Employee-Details) for more advanced end-to-end testing.

---

## 🧰 Try It Yourself

Clone or download the [HelloWorld Project](https://github.com/authorjapps/zerocode-hello-world) and follow the README steps to run it locally.

🎉 **Congratulations!** You’ve completed your first Zerocode API test!

---
© 2025 zerocode-tdd Project — All rights reserved.
