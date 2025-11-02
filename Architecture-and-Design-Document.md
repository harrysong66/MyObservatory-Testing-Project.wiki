# Architecture and Design Document

## Overview

This document describes the architecture, design patterns, and technical decisions of the MyObservatory Testing Framework.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         Test Layer (BDD)                        │
│  ┌────────────────────┐         ┌──────────────────────────┐    │
│  │  Feature Files     │         │   Step Definitions       │    │
│  │  (.feature)        │◄────────┤   (test_*_steps.py)      │    │
│  └────────────────────┘         └──────────────────────────┘    │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ Uses Fixtures
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Dependency Injection Layer                    │
│                        (conftest.py)                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐     │
│  │ Driver   │  │  Config  │  │  Pages   │  │  API Client  │     │
│  │ Fixture  │  │ Fixture  │  │ Fixtures │  │   Fixture    │     │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────────┘
           │              │              │              │
           ▼              ▼              ▼              ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│    Driver    │  │    Config    │  │    Pages     │  │     API      │
│   Factory    │  │   Manager    │  │   (POM)      │  │   Client     │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
       │                  │                  │                  │
       ▼                  ▼                  ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Appium     │  │  .env +      │  │   Base Page  │  │   requests   │
│  WebDriver   │  │ config.yaml  │  │   + Utils    │  │  + tenacity  │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
       │                                      │                  │
       ▼                                      ▼                  ▼
┌──────────────┐                      ┌──────────────┐  ┌──────────────┐
│   Mobile     │                      │   Element    │  │  Weather API │
│   Device     │                      │   Finding    │  │  (HK Obs)    │
└──────────────┘                      └──────────────┘  └──────────────┘
```

## Design Patterns

### 1. Page Object Model (POM)

**Purpose**: Encapsulate page structure and interactions, making tests maintainable.

**Implementation**:
- `BasePage`: Common functionality (finding elements, waiting, clicking)
- Specific pages: `HomePage`, `ForecastWarningPage`, `NineDayForecastPage`
- Locators stored in page classes
- Platform-specific locators (Android vs iOS)

**Benefits**:
- Changes to UI require updates in one place
- Reusable methods across tests
- Clear separation of concerns

### 2. Factory Pattern

**Purpose**: Create complex objects (Appium drivers) with proper configuration.

**Implementation**:
- `AppiumDriverFactory`: Creates Android/iOS drivers
- Platform detection and configuration
- Fallback mechanisms for failures

**Benefits**:
- Centralized driver creation
- Easy to add new platforms
- Consistent driver configuration

### 3. Dependency Injection

**Purpose**: Provide dependencies to tests without tight coupling.

**Implementation**:
- pytest fixtures at multiple scopes:
  - Session: config, API client
  - Function: driver, pages, helpers
- Fixture chaining (driver → page objects)

**Benefits**:
- Loose coupling between components
- Easy to mock/replace dependencies
- Clean test code

### 4. Singleton Pattern

**Purpose**: Ensure single instance of configuration manager.

**Implementation**:
- `ConfigManager` uses `__new__` to enforce singleton
- Loaded once per test session

**Benefits**:
- Configuration loaded once
- Consistent config across all tests
- Memory efficient

### 5. Strategy Pattern

**Purpose**: Different wait strategies for element finding.

**Implementation**:
- `WaitHelper` with multiple wait methods
- `BasePage` uses appropriate strategy per context

**Benefits**:
- Flexible waiting logic
- Easy to add new wait strategies
- Handles different timing scenarios

### 6. Template Method Pattern

**Purpose**: Define skeleton of algorithm, letting subclasses override steps.

**Implementation**:
- `BasePage` defines common methods
- Specific pages override/extend behavior
- Step definitions follow template structure

**Benefits**:
- Code reuse
- Consistent behavior
- Easy to extend

## Component Architecture

### Configuration Management

```
ConfigManager (Singleton)
    ├── Load config.yaml (defaults)
    ├── Load .env (overrides)
    ├── Environment variables (highest priority)
    └── Provide typed configs:
        ├── AppiumServerConfig
        ├── AndroidConfig
        ├── IOSConfig
        ├── APIConfig
        └── TestConfig
```

**Key Features**:
- Multi-source configuration (YAML, env vars, defaults)
- Typed configuration using Pydantic
- Fallback values for robustness
- Platform-specific config sections

### Driver Management

```
AppiumDriverFactory
    ├── create_driver(platform)
    │   ├── Get configuration
    │   ├── Build capabilities
    │   ├── Create driver
    │   └── Fallback on failure
    ├── _create_android_driver()
    │   ├── Use UiAutomator2Options
    │   └── Fallback to basic config
    └── _create_ios_driver()
        ├── Use XCUITestOptions
        └── Fallback to basic config
```

**Key Features**:
- Platform abstraction
- Capability building
- Automatic retries
- Graceful degradation

### Page Object Architecture

```
BasePage (Abstract base)
    ├── Element Finding:
    │   ├── find_element() - with wait
    │   ├── find_elements() - multiple
    │   └── find_element_with_retry() - stale element handling
    ├── Interactions:
    │   ├── click() - with fallback
    │   ├── send_keys() - with clear
    │   ├── get_text()
    │   └── get_attribute()
    ├── Wait Methods:
    │   ├── wait_for_element_visible()
    │   ├── wait_for_element_clickable()
    │   └── wait_for_text_present()
    ├── Mobile Actions:
    │   ├── tap_element()
    │   ├── swipe()
    │   └── scroll_to_element()
    └── Utilities:
        ├── is_element_visible()
        └── is_element_present()

Specific Pages (inherit BasePage)
    ├── HomePage
    │   ├── LOCATORS (Android + iOS)
    │   └── Page methods
    ├── ForecastWarningPage
    │   ├── LOCATORS (Android + iOS)
    │   └── Page methods
    └── NineDayForecastPage
        ├── LOCATORS (Android + iOS)
        └── Page methods + data extraction
```

### API Client Architecture

```
WeatherAPIClient
    ├── Session Management:
    │   ├── _create_session() - with retry strategy
    │   └── Retry configuration (Tenacity + urllib3)
    ├── Request Methods:
    │   └── _make_request() - with @retry decorator
    ├── API Endpoints:
    │   ├── get_nine_day_forecast()
    │   ├── get_current_weather()
    │   └── get_weather_warning()
    ├── Data Extraction:
    │   ├── extract_forecast_for_date()
    │   ├── extract_humidity_for_day_offset()
    │   └── extract_humidity_for_day_after_tomorrow()
    └── Utilities:
        ├── parse_humidity_from_text()
        └── validate_humidity_range()
```

**Key Features**:
- Automatic retry with exponential backoff
- Session reuse for performance
- Robust error handling
- Context manager support

## Error Handling Strategy

### Layered Error Handling

1. **Driver Level**:
   - Try primary driver creation
   - Fallback to basic configuration
   - Log errors for debugging

2. **Element Finding Level**:
   - Try primary locator
   - Try alternative locators
   - Try scrolling to find element
   - Raise or return None based on context

3. **Interaction Level**:
   - Try click
   - Fallback to tap action
   - Log all attempts

4. **API Level**:
   - Automatic retry (3 attempts)
   - Exponential backoff
   - Handle specific exceptions
   - Return None on failure

### Logging Strategy

```
Logger Hierarchy
    ├── Console: INFO level (user-facing)
    ├── File: DEBUG level (detailed)
    └── pytest: Integrated with pytest output
```

## BDD Test Flow

```
Feature File (.feature)
    │
    ├─► Scenario
    │       │
    │       ├─► Given (setup)
    │       │     │
    │       │     └─► Fixture provides dependencies
    │       │
    │       ├─► When (action)
    │       │     │
    │       │     └─► Call page methods / API calls
    │       │
    │       └─► Then (assertion)
    │             │
    │             └─► Verify expected outcome
    │
    └─► pytest-bdd links to Step Definitions
              │
              └─► Python code with fixtures
```

## Testing Strategy

### Test Pyramid

```
        ┌──────────┐
        │   E2E    │  ← Few, full user journeys
        │  Mobile  │
        ├──────────┤
        │   API    │  ← More, fast, reliable
        │  Tests   │
        ├──────────┤
        │  Unit    │  ← Many, fast, isolated
        │  Tests   │  (utilities, helpers)
        └──────────┘
```

### Test Organization

- **Smoke tests**: Critical functionality (@pytest.mark.smoke)
- **Regression tests**: Full test suite (@pytest.mark.regression)
- **Platform-specific**: @android, @ios markers
- **Type-specific**: @mobile, @api markers

## Performance Considerations

### Optimization Techniques

1. **Session Reuse**: API client reuses HTTP session
2. **Lazy Loading**: Fixtures created only when needed
3. **Parallel Execution**: Tests can run in parallel (pytest-xdist)
4. **Smart Waits**: Implicit + explicit waits configured
5. **Caching**: pytest caches test results

### Scalability

- **Horizontal**: Can run on multiple machines
- **Vertical**: Parallel execution on single machine
- **Containerization**: Docker support for CI/CD
- **Grid Support**: Can integrate with Selenium Grid

## Security Considerations

1. **Credentials**: Not stored in code (env vars only)
2. **API Keys**: Loaded from environment
3. **.env file**: Gitignored
4. **Logs**: Sensitive data sanitized

## Maintenance

### Adding New Features

1. **New Page**: Create class inheriting `BasePage`
2. **New Test**: Create .feature file + step definitions
3. **New Config**: Add to `config.yaml` + env vars
4. **New Fixture**: Add to `conftest.py`

### Updating Dependencies

```bash
# Using uv
uv pip list --outdated
uv pip install --upgrade <package>
```

## Testing the Framework

### Unit Tests
- Test utilities (date_utils, wait_helper)
- Test configuration loading
- Test API client methods

### Integration Tests
- Test driver creation
- Test page object interactions
- Test API calls

### E2E Tests
- Full user journeys (BDD scenarios)

## CI/CD Integration

### Recommended Pipeline

```yaml
stages:
  - setup
  - test
  - report

setup:
  - Install uv
  - Create venv
  - Install dependencies
  
test:
  - Start Appium (Docker)
  - Run API tests
  - Run mobile tests (if devices available)
  
report:
  - Generate HTML report
  - Archive screenshots
  - Publish results
```

## Future Enhancements

1. **Visual Testing**: Screenshot comparison
2. **Performance Testing**: Measure app performance
3. **Accessibility Testing**: WCAG compliance
4. **Cloud Integration**: BrowserStack, Sauce Labs
5. **AI-based Healing**: Auto-update locators
6. **Video Recording**: Record test execution

## Conclusion

This framework provides:
- ✅ **Maintainable**: POM, clear structure
- ✅ **Robust**: Fallbacks, error handling
- ✅ **Scalable**: Parallel execution, Docker
- ✅ **Flexible**: Multi-platform, configurable
- ✅ **Readable**: BDD scenarios
- ✅ **Comprehensive**: Mobile + API testing

The architecture supports easy extension and modification while maintaining code quality and reliability.
