---
layout: post
title: "Building a Unified Test Automation Framework in C# – Web, Mobile and API"
date: 2026-12-29
categories: [Automation, Testing, CSharp, NUnit, Playwright, Selenium, Appium, API]
tags: [Test Automation, Framework Design, CSharp, NUnit, Web Automation, Mobile Automation, API Testing, CI/CD]
---

# Building a Unified Test Automation Framework in C# – Web, Mobile and API

## 1. Introduction

Test automation plays an important role in modern software development. As applications become more complex, organizations need reliable automation frameworks that can validate Web applications, Mobile applications, and APIs.

Instead of maintaining separate automation solutions for every technology, we can build a unified C# automation framework using **NUnit** as the test execution engine.

The framework will support:

- Web UI automation using Playwright or Selenium.
- Mobile automation using Appium.
- API automation using RestSharp or HttpClient.
- Test execution and assertions using NUnit.
- Configuration-driven execution.
- Reusable components and test utilities.
- Logging, reporting, and screenshots.
- Integration with CI/CD pipelines.

The primary objective is to build a scalable, maintainable, and extensible automation framework.

## 2. Technology Stack

| Area | Technology | Purpose |
|---|---|---|
| Programming | C# | Framework development |
| Runtime | .NET 8+ | Application runtime |
| Test Runner | NUnit | Test execution |
| Web | Playwright | Browser automation |
| Web | Selenium WebDriver | Alternative browser automation |
| Mobile | Appium | Android/iOS automation |
| API | RestSharp | REST API automation |
| API | HttpClient | Native HTTP communication |
| Assertions | NUnit | Validation |
| Logging | Serilog / NLog | Execution logs |
| Reporting | Allure / ExtentReports | Test reports |
| CI/CD | GitHub Actions / Azure DevOps | Pipeline execution |
| Source Control | Git / GitHub | Version control |

### Why support multiple automation tools?

Different projects have different technology requirements.

For example:

- Project A uses Playwright for Web automation.
- Project B already has Selenium-based automation.
- Project C requires Appium for mobile testing.
- Project D uses HttpClient for API testing.
- Project E prefers RestSharp for API testing.

A well-designed framework should allow us to reuse the same test architecture without forcing every project to use the same underlying tool.

## 3. High-Level Framework Architecture

The framework will follow a layered architecture.

```text
                 TEST AUTOMATION FRAMEWORK
                           |
                           |
                     NUnit Test Runner
                           |
                 Test Execution Layer
                           |
              ---------------------------
              |            |            |
           Web Tests    Mobile Tests   API Tests
              |            |            |
              |            |            |
         Web Service   Mobile Service  API Service
              |            |            |
         -----------        |        -----------
         |         |        |        |         |
      Playwright Selenium Appium  RestSharp HttpClient
         |         |        |        |         |
         -----------        |        -----------
              |             |             |
              --------------------------------
                           |
                    Application Under Test
```

### Architectural layers

**1. Test Layer**

Contains NUnit test classes, test cases, test data, and assertions.

**2. Service Layer**

Provides common interfaces for Web, Mobile, and API automation.

**3. Driver Layer**

Manages browser drivers, mobile drivers, and HTTP clients.

**4. Utility Layer**

Contains logging, configuration, screenshots, waits, and test data utilities.

**5. Configuration Layer**

Controls execution settings such as browser selection, environment, base URL, and automation provider.

## 4. Recommended GitHub Repository Structure

Create a repository named:

`csharp-unified-test-automation-framework`

```text
csharp-unified-test-automation-framework/
│
├── README.md
├── .gitignore
├── .editorconfig
├── global.json
│
├── docs/
│   ├── architecture.md
│   ├── framework-design.md
│   ├── installation-guide.md
│   ├── execution-guide.md
│   ├── reporting-guide.md
│   └── troubleshooting.md
│
├── src/
│   ├── Automation.Core/
│   │   ├── Configuration/
│   │   ├── Interfaces/
│   │   ├── Models/
│   │   ├── Logging/
│   │   ├── Exceptions/
│   │   └── Utilities/
│   │
│   ├── Automation.Web/
│   │   ├── Interfaces/
│   │   ├── Playwright/
│   │   ├── Selenium/
│   │   ├── PageObjects/
│   │   └── Components/
│   │
│   ├── Automation.Mobile/
│   │   ├── Interfaces/
│   │   ├── Appium/
│   │   ├── Screens/
│   │   └── Components/
│   │
│   ├── Automation.API/
│   │   ├── Interfaces/
│   │   ├── HttpClient/
│   │   ├── RestSharp/
│   │   ├── Models/
│   │   └── Services/
│   │
│   └── Automation.Reporting/
│       ├── Screenshots/
│       ├── Attachments/
│       └── Reporters/
│
├── tests/
│   ├── Web.Tests/
│   │   ├── Tests/
│   │   ├── TestData/
│   │   └── Hooks/
│   │
│   ├── Mobile.Tests/
│   │   ├── Tests/
│   │   ├── TestData/
│   │   └── Hooks/
│   │
│   └── API.Tests/
│       ├── Tests/
│       ├── TestData/
│       └── Hooks/
│
├── config/
│   ├── appsettings.json
│   ├── development.json
│   ├── staging.json
│   └── production.json
│
├── pipelines/
│   ├── github-actions.yml
│   └── azure-pipelines.yml
│
└── samples/
    ├── web-demo/
    ├── mobile-demo/
    └── api-demo/
```

The separation between `Automation.Core`, technology-specific projects, and test projects makes the framework easier to extend and maintain.

## 5. Create the .NET Solution

Install the .NET SDK and create the solution.

```bash
mkdir CSharpAutomationFramework
cd CSharpAutomationFramework

dotnet new sln -n AutomationFramework

mkdir src
mkdir tests

dotnet new classlib -n Automation.Core -o src/Automation.Core
dotnet new classlib -n Automation.Web -o src/Automation.Web
dotnet new classlib -n Automation.Mobile -o src/Automation.Mobile
dotnet new classlib -n Automation.API -o src/Automation.API

dotnet new nunit -n Web.Tests -o tests/Web.Tests
dotnet new nunit -n Mobile.Tests -o tests/Mobile.Tests
dotnet new nunit -n API.Tests -o tests/API.Tests
```

Add projects to the solution.

```bash
dotnet sln add src/Automation.Core
dotnet sln add src/Automation.Web
dotnet sln add src/Automation.Mobile
dotnet sln add src/Automation.API

dotnet sln add tests/Web.Tests
dotnet sln add tests/Mobile.Tests
dotnet sln add tests/API.Tests
```

Add project references.

```bash
dotnet add src/Automation.Web reference src/Automation.Core
dotnet add src/Automation.Mobile reference src/Automation.Core
dotnet add src/Automation.API reference src/Automation.Core

dotnet add tests/Web.Tests reference src/Automation.Core
dotnet add tests/Web.Tests reference src/Automation.Web

dotnet add tests/Mobile.Tests reference src/Automation.Core
dotnet add tests/Mobile.Tests reference src/Automation.Mobile

dotnet add tests/API.Tests reference src/Automation.Core
dotnet add tests/API.Tests reference src/Automation.API
```

## 6. Install Required NuGet Packages

### Core packages

```bash
dotnet add src/Automation.Core package Microsoft.Extensions.Configuration
dotnet add src/Automation.Core package Microsoft.Extensions.Configuration.Json
dotnet add src/Automation.Core package Microsoft.Extensions.DependencyInjection
dotnet add src/Automation.Core package Microsoft.Extensions.Logging.Abstractions
```

### Web automation

```bash
dotnet add src/Automation.Web package Microsoft.Playwright
dotnet add src/Automation.Web package Selenium.WebDriver
```

### Mobile automation

```bash
dotnet add src/Automation.Mobile package Appium.WebDriver
```

### API automation

```bash
dotnet add src/Automation.API package RestSharp
```

### NUnit

```bash
dotnet add tests/Web.Tests package NUnit
dotnet add tests/Web.Tests package NUnit3TestAdapter
dotnet add tests/Web.Tests package Microsoft.NET.Test.Sdk

dotnet add tests/Mobile.Tests package NUnit
dotnet add tests/Mobile.Tests package NUnit3TestAdapter
dotnet add tests/Mobile.Tests package Microsoft.NET.Test.Sdk

dotnet add tests/API.Tests package NUnit
dotnet add tests/API.Tests package NUnit3TestAdapter
dotnet add tests/API.Tests package Microsoft.NET.Test.Sdk
```

Keep compatible package versions across the solution and pin versions in the project files.

## 7. Configuration Management

Avoid hardcoding URLs, browser types, credentials, or environment settings in test cases.

Create `config/appsettings.json`.

```json
{
  "Environment": "QA",

  "Web": {
    "Provider": "Playwright",
    "Browser": "Chromium",
    "Headless": true,
    "BaseUrl": "https://example.com"
  },

  "Mobile": {
    "Provider": "Appium",
    "Platform": "Android",
    "DeviceName": "Android Emulator",
    "AppiumUrl": "http://127.0.0.1:4723"
  },

  "Api": {
    "Provider": "HttpClient",
    "BaseUrl": "https://jsonplaceholder.typicode.com"
  },

  "Execution": {
    "Timeout": 30000,
    "RetryCount": 1
  }
}
```

Configuration can be loaded using Microsoft.Extensions.Configuration.

```csharp
using Microsoft.Extensions.Configuration;

public static class ConfigReader
{
    private static readonly IConfiguration Configuration =
        new ConfigurationBuilder()
            .SetBasePath(AppContext.BaseDirectory)
            .AddJsonFile("appsettings.json", optional: false)
            .AddEnvironmentVariables()
            .Build();

    public static string Get(string key)
    {
        return Configuration[key]
            ?? throw new InvalidOperationException(
                $"Configuration key not found: {key}");
    }
}
```

For production systems, use environment variables or a secrets manager for sensitive values. Never commit passwords, API tokens, or production credentials to GitHub.

## 8. Web Automation Architecture

We want to support both Playwright and Selenium.

Instead of writing tests directly against browser-specific APIs, create a common interface.

### Step 1: Define an interface

`src/Automation.Web/Interfaces/IWebAutomation.cs`

```csharp
namespace Automation.Web.Interfaces;

public interface IWebAutomation : IDisposable
{
    Task NavigateAsync(string url);

    Task ClickAsync(string selector);

    Task EnterTextAsync(string selector, string text);

    Task<string> GetTextAsync(string selector);

    Task<bool> IsVisibleAsync(string selector);
}
```

### Step 2: Playwright implementation

`src/Automation.Web/Playwright/PlaywrightAutomation.cs`

```csharp
using Microsoft.Playwright;
using Automation.Web.Interfaces;

namespace Automation.Web.Playwright;

public class PlaywrightAutomation : IWebAutomation
{
    private readonly IPlaywright _playwright;
    private readonly IBrowser _browser;
    private readonly IPage _page;

    public PlaywrightAutomation()
    {
        _playwright = Microsoft.Playwright.Playwright.CreateAsync()
            .GetAwaiter().GetResult();

        _browser = _playwright.Chromium.LaunchAsync(
            new BrowserTypeLaunchOptions
            {
                Headless = true
            }).GetAwaiter().GetResult();

        _page = _browser.NewPageAsync()
            .GetAwaiter().GetResult();
    }

    public async Task NavigateAsync(string url)
    {
        await _page.GotoAsync(url);
    }

    public async Task ClickAsync(string selector)
    {
        await _page.Locator(selector).ClickAsync();
    }

    public async Task EnterTextAsync(
        string selector, string text)
    {
        await _page.Locator(selector).FillAsync(text);
    }

    public async Task<string> GetTextAsync(string selector)
    {
        return await _page.Locator(selector).InnerTextAsync();
    }

    public async Task<bool> IsVisibleAsync(string selector)
    {
        return await _page.Locator(selector).IsVisibleAsync();
    }

    public void Dispose()
    {
        _browser.CloseAsync().GetAwaiter().GetResult();
        _playwright.Dispose();
    }
}
```

This is a simplified synchronous-construction example. In a production framework, prefer asynchronous initialization and disposal, with NUnit lifecycle management.

### Step 3: Selenium implementation

`src/Automation.Web/Selenium/SeleniumAutomation.cs`

```csharp
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
using Automation.Web.Interfaces;

namespace Automation.Web.Selenium;

public class SeleniumAutomation : IWebAutomation
{
    private readonly IWebDriver _driver;

    public SeleniumAutomation()
    {
        _driver = new ChromeDriver();
    }

    public Task NavigateAsync(string url)
    {
        _driver.Navigate().GoToUrl(url);
        return Task.CompletedTask;
    }

    public Task ClickAsync(string selector)
    {
        _driver.FindElement(By.CssSelector(selector)).Click();
        return Task.CompletedTask;
    }

    public Task EnterTextAsync(string selector, string text)
    {
        _driver.FindElement(By.CssSelector(selector)).SendKeys(text);
        return Task.CompletedTask;
    }

    public Task<string> GetTextAsync(string selector)
    {
        return Task.FromResult(
            _driver.FindElement(By.CssSelector(selector)).Text);
    }

    public Task<bool> IsVisibleAsync(string selector)
    {
        try
        {
            return Task.FromResult(
                _driver.FindElement(By.CssSelector(selector)).Displayed);
        }
        catch (NoSuchElementException)
        {
            return Task.FromResult(false);
        }
    }

    public void Dispose()
    {
        _driver.Quit();
        _driver.Dispose();
    }
}
```

### Step 4: Create a Web test

`tests/Web.Tests/Tests/HomePageTests.cs`

```csharp
using NUnit.Framework;
using Automation.Web.Interfaces;
using Automation.Web.Playwright;

namespace Web.Tests.Tests;

[TestFixture]
public class HomePageTests
{
    private IWebAutomation _web = null!;

    [SetUp]
    public void Setup()
    {
        _web = new PlaywrightAutomation();
    }

    [Test]
    public async Task VerifyWebsiteTitle()
    {
        await _web.NavigateAsync("https://example.com");

        var heading = await _web.GetTextAsync("h1");

        Assert.That(heading, Is.EqualTo("Example Domain"));
    }

    [TearDown]
    public void Cleanup()
    {
        _web?.Dispose();
    }
}
```

The test uses the interface rather than depending on Playwright directly.

We can later introduce a factory that selects Playwright or Selenium based on configuration.

## 9. Mobile Automation Architecture

For mobile automation, we can use Appium with the Appium .NET client.

Supported platforms:

- Android
- iOS

### Step 1: Create mobile interface

`src/Automation.Mobile/Interfaces/IMobileAutomation.cs`

```csharp
namespace Automation.Mobile.Interfaces;

public interface IMobileAutomation : IDisposable
{
    void LaunchApp();

    void Tap(string accessibilityId);

    void EnterText(string accessibilityId, string text);

    string GetText(string accessibilityId);

    bool IsElementVisible(string accessibilityId);
}
```

### Step 2: Appium implementation

`src/Automation.Mobile/Appium/AppiumAutomation.cs`

```csharp
using OpenQA.Selenium;
using OpenQA.Selenium.Appium;
using OpenQA.Selenium.Appium.Android;
using Automation.Mobile.Interfaces;

namespace Automation.Mobile.Appium;

public class AppiumAutomation : IMobileAutomation
{
    private readonly AndroidDriver _driver;

    public AppiumAutomation()
    {
        var options = new AppiumOptions
        {
            PlatformName = "Android",
            AutomationName = "UiAutomator2",
            DeviceName = "Android Emulator"
        };

        _driver = new AndroidDriver(
            new Uri("http://127.0.0.1:4723"),
            options);
    }

    public void LaunchApp()
    {
        // Application launch configuration can be added here.
    }

    public void Tap(string accessibilityId)
    {
        _driver.FindElement(
            AppiumBy.AccessibilityId(accessibilityId)).Click();
    }

    public void EnterText(string accessibilityId, string text)
    {
        _driver.FindElement(
            AppiumBy.AccessibilityId(accessibilityId))
            .SendKeys(text);
    }

    public string GetText(string accessibilityId)
    {
        return _driver.FindElement(
            AppiumBy.AccessibilityId(accessibilityId)).Text;
    }

    public bool IsElementVisible(string accessibilityId)
    {
        try
        {
            return _driver.FindElement(
                AppiumBy.AccessibilityId(accessibilityId)).Displayed;
        }
        catch (NoSuchElementException)
        {
            return false;
        }
    }

    public void Dispose()
    {
        _driver.Quit();
        _driver.Dispose();
    }
}
```

The example demonstrates Android automation. iOS should use a separate driver implementation with appropriate capabilities and an available macOS/Xcode environment.

### Step 3: Mobile NUnit test

```csharp
using NUnit.Framework;
using Automation.Mobile.Interfaces;
using Automation.Mobile.Appium;

namespace Mobile.Tests.Tests;

[TestFixture]
public class LoginTests
{
    private IMobileAutomation _mobile = null!;

    [SetUp]
    public void Setup()
    {
        _mobile = new AppiumAutomation();
    }

    [Test]
    public void VerifyLoginScreen()
    {
        Assert.That(
            _mobile.IsElementVisible("login_button"),
            Is.True);
    }

    [TearDown]
    public void Cleanup()
    {
        _mobile?.Dispose();
    }
}
```

## 10. API Automation Architecture

API automation should support both RestSharp and HttpClient.

### When to use HttpClient?

- Native .NET HTTP functionality.
- Dependency injection.
- Fine-grained control over HTTP requests.
- Efficient connection reuse.

### When to use RestSharp?

- Simplified REST request creation.
- Convenient serialization and deserialization.
- Fluent request configuration.
- Existing projects using RestSharp.

### Step 1: Create API interface

`src/Automation.API/Interfaces/IApiClient.cs`

```csharp
namespace Automation.API.Interfaces;

public interface IApiClient
{
    Task<HttpResponseMessage> GetAsync(string endpoint);

    Task<HttpResponseMessage> PostAsync<T>(
        string endpoint, T data);
}
```

### Step 2: HttpClient implementation

`src/Automation.API/HttpClient/HttpApiClient.cs`

```csharp
using System.Net.Http.Json;
using Automation.API.Interfaces;

namespace Automation.API.HttpClient;

public class HttpApiClient : IApiClient
{
    private readonly System.Net.Http.HttpClient _client;

    public HttpApiClient(string baseUrl)
    {
        _client = new System.Net.Http.HttpClient
        {
            BaseAddress = new Uri(baseUrl)
        };
    }

    public Task<HttpResponseMessage> GetAsync(string endpoint)
    {
        return _client.GetAsync(endpoint);
    }

    public Task<HttpResponseMessage> PostAsync<T>(
        string endpoint, T data)
    {
        return _client.PostAsJsonAsync(endpoint, data);
    }
}
```

In a production implementation, register and manage HttpClient through `IHttpClientFactory` rather than creating independent clients for every test.

### Step 3: RestSharp implementation

`src/Automation.API/RestSharp/RestSharpApiClient.cs`

```csharp
using RestSharp;
using Automation.API.Interfaces;

namespace Automation.API.RestSharp;

public class RestSharpApiClient : IApiClient
{
    private readonly RestClient _client;

    public RestSharpApiClient(string baseUrl)
    {
        _client = new RestClient(baseUrl);
    }

    public async Task<HttpResponseMessage> GetAsync(
        string endpoint)
    {
        var request = new RestRequest(endpoint, Method.Get);

        var response = await _client.ExecuteAsync(request);

        return new HttpResponseMessage(response.StatusCode)
        {
            Content = new StringContent(response.Content ?? "")
        };
    }

    public async Task<HttpResponseMessage> PostAsync<T>(
        string endpoint, T data)
    {
        var request = new RestRequest(endpoint, Method.Post);

        request.AddJsonBody(data);

        var response = await _client.ExecuteAsync(request);

        return new HttpResponseMessage(response.StatusCode)
        {
            Content = new StringContent(response.Content ?? "")
        };
    }
}
```

This adapter is intentionally simplified. A production adapter should also preserve response headers, error details, content metadata, and transport exceptions.

### Step 4: Create API test

`tests/API.Tests/Tests/UserApiTests.cs`

```csharp
using NUnit.Framework;
using System.Net;
using Automation.API.Interfaces;
using Automation.API.HttpClient;

namespace API.Tests.Tests;

[TestFixture]
public class UserApiTests
{
    private IApiClient _api = null!;

    [SetUp]
    public void Setup()
    {
        _api = new HttpApiClient(
            "https://jsonplaceholder.typicode.com");
    }

    [Test]
    public async Task GetUser_ShouldReturnSuccess()
    {
        var response = await _api.GetAsync("/users/1");

        Assert.That(
            response.StatusCode,
            Is.EqualTo(HttpStatusCode.OK));

        var content = await response.Content.ReadAsStringAsync();

        Assert.That(content, Does.Contain("Leanne Graham"));
    }
}
```

This test verifies an API response using NUnit assertions.

For real-world API testing, add schema validation, authentication, headers, negative scenarios, response-time validation, and reusable request models.

## 11. Provider Factory Pattern

The next important step is selecting the automation provider through configuration.

For example:

```json
{
  "Web": {
    "Provider": "Playwright"
  },
  "Api": {
    "Provider": "HttpClient"
  }
}
```

A Web factory can be implemented as follows:

```csharp
using Automation.Web.Interfaces;
using Automation.Web.Playwright;
using Automation.Web.Selenium;

namespace Automation.Web;

public static class WebAutomationFactory
{
    public static IWebAutomation Create(string provider)
    {
        return provider.ToLowerInvariant() switch
        {
            "playwright" => new PlaywrightAutomation(),

            "selenium" => new SeleniumAutomation(),

            _ => throw new ArgumentException(
                $"Unsupported provider: {provider}")
        };
    }
}
```

Now the test can use:

```csharp
var web = WebAutomationFactory.Create("Playwright");
```

Switching to Selenium requires changing the configuration value rather than rewriting the test.

The same pattern can be applied to API clients and mobile drivers.

## 12. NUnit Framework Features

NUnit provides several features that are useful for enterprise automation.

### Test attributes

| Attribute | Purpose |
|---|---|
| `[Test]` | Defines a test case |
| `[TestCase]` | Executes a test with different data |
| `[TestFixture]` | Defines a test fixture |
| `[SetUp]` | Executes before every test |
| `[TearDown]` | Executes after every test |
| `[OneTimeSetUp]` | Executes once before fixture tests |
| `[OneTimeTearDown]` | Executes once after fixture tests |
| `[Category]` | Categorizes tests |
| `[Parallelizable]` | Enables parallel execution |
| `[Retry]` | Retries failed tests |

### Data-driven testing

```csharp
[TestCase("admin", "admin123")]
[TestCase("user", "user123")]
[TestCase("guest", "guest123")]

public void VerifyLogin(string username, string password)
{
    Assert.That(username, Is.Not.Empty);
    Assert.That(password, Is.Not.Empty);
}
```

### Test categorization

```csharp
[Test]
[Category("Smoke")]
public void VerifyHomePage()
{
    Assert.That(true, Is.True);
}

[Test]
[Category("Regression")]
public void VerifyUserProfile()
{
    Assert.That(true, Is.True);
}
```

Execute only smoke tests:

```bash
dotnet test --filter TestCategory=Smoke
```

Execute regression tests:

```bash
dotnet test --filter TestCategory=Regression
```

## 13. Logging and Reporting

A good automation framework should provide detailed execution information.

Recommended logging fields:

- Test case name.
- Test execution ID.
- Environment.
- Start and end timestamps.
- Execution duration.
- Request and response information.
- Browser and device details.
- Failure reason and stack trace.
- Screenshot and other attachments.

Suggested reporting architecture:

```text
Test Execution
      |
      v
   NUnit
      |
      v
Execution Events
      |
      +------> Logging
      |
      +------> Screenshot Capture
      |
      +------> API Request/Response Logs
      |
      +------> Test Results
                   |
                   v
              Allure Report
```

Suggested tools:

- Serilog for structured logging.
- Allure NUnit integration for test reporting.
- NUnit XML output for CI/CD integration.
- Playwright screenshots and traces for Web failures.
- Appium screenshots and device logs for Mobile failures.

Do not log passwords, access tokens, or other sensitive information.

## 14. Execution Commands

Build the complete solution:

```bash
dotnet build
```

Run all tests:

```bash
dotnet test
```

Run only Web tests:

```bash
dotnet test tests/Web.Tests
```

Run only Mobile tests:

```bash
dotnet test tests/Mobile.Tests
```

Run only API tests:

```bash
dotnet test tests/API.Tests
```

Run with detailed console output:

```bash
dotnet test --logger "console;verbosity=detailed"
```

## 15. CI/CD Integration with GitHub Actions

Create:

`.github/workflows/automation-tests.yml`

```yaml
name: CSharp Automation Tests

on:
  push:
    branches: [ main ]

  pull_request:
    branches: [ main ]

  workflow_dispatch:

jobs:
  api-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Restore Dependencies
        run: dotnet restore

      - name: Build Solution
        run: dotnet build --no-restore

      - name: Execute API Tests
        run: dotnet test tests/API.Tests --no-build
```

This is an API test pipeline example. Web tests need browser installation and setup; Mobile tests need an Appium server and Android/iOS execution environment.

For a production pipeline, create separate jobs for Web, API, and Mobile execution.

## 16. Framework Design Best Practices

Consider the following practices when building a reusable framework.

### Maintainability

- Follow SOLID principles.
- Use interfaces and dependency injection.
- Avoid duplicated automation code.
- Keep test logic separate from implementation logic.
- Use Page Object Model for Web UI tests.
- Use Screen Object Model for Mobile tests.

### Reliability

- Prefer explicit waits over fixed delays.
- Use stable locators.
- Capture screenshots and diagnostic information on failure.
- Avoid unnecessary test dependencies.
- Make tests independent and repeatable.

### Scalability

- Support parallel execution.
- Support multiple browsers and devices.
- Support multiple environments.
- Support configuration-driven execution.
- Integrate with CI/CD pipelines.

### Security

- Store secrets outside source control.
- Mask sensitive data in logs.
- Use secure authentication mechanisms.
- Avoid exposing production data in reports.

## 17. Future Enhancements and Roadmap

The framework can evolve incrementally.

| Phase | Feature | Objective |
|---|---|---|
| 1 | NUnit foundation | Test execution |
| 2 | Web automation | Playwright and Selenium |
| 3 | API automation | HttpClient and RestSharp |
| 4 | Mobile automation | Appium |
| 5 | Configuration | Multi-environment support |
| 6 | Logging | Structured logging |
| 7 | Reporting | Allure and NUnit reports |
| 8 | Test data | JSON, CSV, database |
| 9 | Authentication | OAuth2, JWT, basic auth |
| 10 | Parallel execution | Faster test execution |
| 11 | CI/CD | GitHub Actions and Azure DevOps |
| 12 | Docker | Containerized execution |
| 13 | Cloud execution | Browser/device farms |
| 14 | Performance testing | NBomber integration |
| 15 | AI-assisted testing | Test generation and failure analysis |

## 18. Final Thoughts

Building a unified automation framework is not just about combining multiple automation tools. It is about creating a consistent architecture that enables teams to write, execute, maintain, and scale automated tests efficiently.

By using C#, NUnit, Playwright, Selenium, Appium, RestSharp, and HttpClient, we can create a flexible automation platform suitable for different application architectures.

The most important design principle is:

**Keep test scenarios independent of the underlying automation technology.**

This allows teams to change tools, extend capabilities, and introduce new technologies without redesigning the entire test suite.

---

## Repository and Learning Journey

This project can serve as a practical learning journey covering:

1. C# automation framework architecture.
2. Object-oriented programming and SOLID principles.
3. NUnit test execution.
4. Web automation with Playwright and Selenium.
5. Mobile automation with Appium.
6. API automation with RestSharp and HttpClient.
7. CI/CD with GitHub Actions and Azure DevOps.
8. Logging, monitoring, and reporting.
9. Docker and cloud-based execution.
10. AI-assisted automation engineering.

The goal is to build a framework that is not only useful for learning but also demonstrates real-world automation engineering practices.

**Happy Automating!**

