# MyObservatory Testing Framework - Quick Reference

## 📋 Quick Commands

### Setup
```bash
# Initial setup
./setup.sh

# Manual setup
uv venv && source .venv/bin/activate && uv pip install -e .
```

### Running Tests
```bash
# All tests
pytest

# By platform
pytest -m android
pytest -m ios

# By type
pytest -m mobile        # Mobile app tests
pytest -m api          # API tests only
pytest -m smoke        # Smoke tests
pytest -m regression   # Regression tests

# Specific feature
pytest tests/step_defs/test_mobile_navigation_steps.py
pytest tests/step_defs/test_api_humidity_steps.py

# With options
pytest -v              # Verbose
pytest -s              # Show print statements
pytest -n auto         # Parallel execution
pytest -k "navigation" # Run tests matching keyword
```

### Reports
```bash
# HTML report
pytest --html=reports/report.html --self-contained-html

# View logs
cat logs/test_execution.log
tail -f logs/test_execution.log  # Follow logs in real-time
```

### Using run_tests.sh
```bash
# Make executable
chmod +x run_tests.sh setup.sh

# Run with options
./run_tests.sh --platform android --marker smoke --html
./run_tests.sh --parallel --verbose
```

## 🔧 Configuration

### Environment Variables (Priority: highest to lowest)
1. Command line: `TEST_PLATFORM=ios pytest`
2. .env file
3. config.yaml defaults

### Quick .env Setup
```bash
# Copy example
cp .env.example .env

# Essential settings
TEST_PLATFORM=android           # or ios
APPIUM_SERVER_TYPE=local        # or docker
ANDROID_UDID=emulator-5554      # Your device/emulator
```

## 🎯 Common Tasks

### Test Mobile Navigation
```bash
# Android
TEST_PLATFORM=android pytest -m mobile

# iOS
TEST_PLATFORM=ios pytest -m mobile
```

### Test API
```bash
# All API tests
pytest -m api

# Specific API test
pytest -m api -k "humidity"
```

### Debug Failed Tests
```bash
# Run with verbose output
pytest -vv -s

# Run single test
pytest tests/step_defs/test_mobile_navigation_steps.py::test_name

# Check screenshots
ls reports/screenshots/

# Check logs
tail -20 logs/test_execution.log
```

## 🐳 Docker

### Start Appium in Docker
```bash
# Using docker-compose
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f appium-android
```

### Run Tests in Docker
```bash
# Build image
docker build -t myobservatory-tests .

# Run tests
docker run --rm --network host myobservatory-tests

# Run with custom command
docker run --rm --network host myobservatory-tests pytest -m api
```

## 🔍 Troubleshooting

### Appium Issues
```bash
# Check Appium status
curl http://localhost:4723/status

# Restart Appium
pkill -f appium && appium --port 4723
```

### Device Issues
```bash
# Android
adb devices
adb shell

# iOS
xcrun simctl list
```

### Import Errors
```bash
# Reinstall dependencies
uv pip install --force-reinstall -e .

# Clear cache
pytest --cache-clear
```

## 📝 Test Structure

### BDD Scenario Template
```gherkin
Feature: Feature Name
  Scenario: Test scenario
    Given precondition
    When action
    Then assertion
```

### Step Definition Template
```python
from pytest_bdd import scenarios, given, when, then

scenarios('../features/my_feature.feature')

@given("precondition")
def step_given(fixture):
    pass

@when("action")
def step_when(fixture):
    pass

@then("assertion")
def step_then(fixture):
    assert condition
```

## 🎨 Markers Reference

```python
@pytest.mark.android    # Android-specific tests
@pytest.mark.ios        # iOS-specific tests
@pytest.mark.mobile     # Mobile app tests
@pytest.mark.api        # API tests
@pytest.mark.smoke      # Critical tests
@pytest.mark.regression # Regression suite
@pytest.mark.slow       # Long-running tests
```

## 📊 Reports & Logs

### Locations
- **HTML Reports**: `reports/report.html`
- **Screenshots**: `reports/screenshots/`
- **Logs**: `logs/test_execution.log`
- **pytest cache**: `.pytest_cache/`

### View Reports
```bash
# HTML report
open reports/report.html  # macOS
xdg-open reports/report.html  # Linux

# Screenshots
ls -lh reports/screenshots/
```

## 🚀 Performance Tips

1. **Use parallel execution**: `pytest -n auto`
2. **Run specific markers**: `pytest -m smoke` (faster than full suite)
3. **Skip slow tests**: `pytest -m "not slow"`
4. **Cache results**: pytest automatically caches (use `--lf` for last failed)

## 💡 Best Practices

1. **Always activate venv**: `source .venv/bin/activate`
2. **Update dependencies**: `uv pip install --upgrade -e .`
3. **Check logs for failures**: `tail logs/test_execution.log`
4. **Use markers to organize**: Tag tests appropriately
5. **Screenshot on failure**: Automatically enabled, check `reports/screenshots/`

## 📞 Quick Help

```bash
# Pytest help
pytest --help

# Available markers
pytest --markers

# Available fixtures
pytest --fixtures

# Collect tests without running
pytest --collect-only
```
