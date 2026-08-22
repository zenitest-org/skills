---
name: zenitest
description: Instructions for authoring ZeniTest YAML test cases (Web, iOS, Android) and executing suites using the zenitest CLI. Use when creating, updating, or running automated E2E tests with ZeniTest.
---

# ZeniTest Skill Guide

ZeniTest is an AI-powered end-to-end testing platform that converts natural language YAML test specifications into automated actions across Web, iOS, and Android platforms.

---

## 1. Directory Structure

Test cases and platform configurations are organized in the `zenitests/` directory at the project root:

```text
zenitests/
├── web/
│   ├── config.yaml                     # Web default settings (browser, URLs, concurrency)
│   └── tc_saucedemo_login.yaml         # Web test case(s)
├── ios/
│   ├── config.yaml                     # iOS default settings (device, bundlePath)
│   └── tc_mobile_ios_ecommerce.yaml    # iOS test case(s)
├── android/
│   ├── config.yaml                     # Android default settings (device, bundlePath)
│   └── tc_mobile_android_ecommerce.yaml# Android test case(s)
└── secrets.yaml                        # Local credentials & secrets (gitignored)
```

---

## 2. Test Case YAML Specification

Each `.yaml` file defines a test case scenario with metadata and ordered steps.

### Schema Fields

| Field                   | Type     | Required | Description                                                  |
| :---------------------- | :------- | :------- | :----------------------------------------------------------- |
| `id`                    | `string` | **Yes**  | Unique identifier in snake_case (e.g., `tc_saucedemo_login`) |
| `title`                 | `string` | **Yes**  | Human-readable title describing the test scenario            |
| `priority`              | `string` | No       | Priority tag: `P0`, `P1`, `P2` or `high`, `medium`, `low`    |
| `localURL` / `localUrl` | `string` | No (Web) | Local development URL (e.g., `http://localhost:3000`)        |
| `prodURL` / `prodUrl`   | `string` | No (Web) | Base production URL for the target application               |
| `variables`             | `map`    | No       | Key-value pairs for reusable test data referenced in steps   |
| `expectedResult`        | `string` | **Yes**  | Summary of the expected final outcome                        |
| `steps`                 | `list`   | **Yes**  | Ordered list of actions and assertions                       |

---

### Step Actions

Steps use simplified natural language keys:

#### `navigate: <url | path>`

Navigates the browser to a relative path or absolute URL (Web only).

```yaml
- navigate: /login
- navigate: https://example.com/checkout
```

#### `act: <instruction>`

Instructs the AI agent to interact with the UI (click, type, select, tap, scroll, press).

- Supports variables: `${variableName}`
- Supports secrets: `${secret.SECRET_KEY}`

```yaml
- act: Type '${username}' into the 'Username' input field
- act: Type '${secret.SAUCE_PASSWORD}' into the 'Password' field
- act: Click on the 'Login' button
- act: Tap the 'Add to Cart' button on the first product card
```

#### `validate: <condition>`

Verifies visual elements, text contents, states, or layouts on screen.

```yaml
- validate: Verify that the 'Products' header is displayed
- validate: Cart badge displays count of '1'
- validate: Ensure an error message 'Invalid credentials' appears
```

---

## 3. Platform Configurations (`config.yaml`)

Each platform folder can contain a `config.yaml` to set default execution options:

### Web (`zenitests/web/config.yaml`)

```yaml
browser: chromium # Options: chromium, chrome, firefox, safari
localURL: http://localhost:3000
prodURL: https://www.saucedemo.com
parallel: 2
```

### iOS (`zenitests/ios/config.yaml`)

```yaml
bundlePath: sample-apps/build/Runner.ipa # or .app for simulator
device: iPhone 17 Pro
parallel: 1
```

### Android (`zenitests/android/config.yaml`)

```yaml
bundlePath: sample-apps/build/app-debug.apk
device: Pixel 7
parallel: 1
```

---

## 4. Complete Test Case Examples

### Web Test Example (`zenitests/web/tc_saucedemo_login.yaml`)

```yaml
id: tc_saucedemo_login
title: SauceDemo Authentication and Product Page Verification
priority: P0
prodURL: https://www.saucedemo.com
localURL: http://localhost:3000

variables:
  username: standard_user

expectedResult: User logs in successfully and sees the product catalog.

steps:
  - navigate: /
  - act: Type '${username}' into the 'Username' input field
  - act: Type '${secret.SAUCE_PASSWORD}' into the 'Password' input field
  - act: Click on the 'Login' button
  - validate: Verify that the product catalog container and 'Products' page title are visible
```

### Mobile Test Example (`zenitests/android/tc_mobile_android_ecommerce.yaml`)

```yaml
id: tc_mobile_android_ecommerce
title: Android E-Commerce Checkout Workflow
priority: P0
expectedResult: Item added to cart and checkout completed successfully on Android device.

steps:
  - act: Tap the 'Add' button on the 'ZeniPods Pro Wireless' product card
  - validate: Cart badge displays 1
  - act: Tap the Cart icon to open the cart sheet drawer
  - validate: 'Your Cart' header and 'Proceed to Checkout' button are visible
  - act: Tap the 'Proceed to Checkout' button
  - validate: 'Order Placed Successfully!' message is displayed
```

---

## 5. Secrets Management

Store sensitive credentials in `secrets.yaml` (or `credentials.yaml`) in the project root:

```yaml
secrets:
  SAUCE_PASSWORD: secret_sauce
  API_AUTH_TOKEN: my_secure_token_123
```

Reference them inside step actions using `${secret.KEY_NAME}`.

---

## 6. CLI Command Reference

Execute tests and manage sessions via `zenitest`:

### Authentication

```bash
# Save API key to ~/.zenitest/config.json
zenitest auth <api_key>
```

### Running Tests

```bash
# Run all test cases in zenitests/
zenitest run

# Run specific platform (web, ios, android)
zenitest run --platform web
zenitest run --platform android
zenitest run --platform ios

# Run web tests against local dev environment
zenitest run --platform web --local
# Or against production URL
zenitest run --platform web --prod

# Specify custom test directory or parallel runners
zenitest run --dir ./custom-tests --parallel 4

# Run mobile tests with explicit app bundle
zenitest run --platform android --bundle ./build/app-debug.apk
zenitest run --platform ios --bundle ./build/Runner.ipa --device "iPhone 17 Pro"
```

### Local Executor Client (Tunnel Mode)

```bash
# Start local Playwright executor client for local browser sessions
zenitest client
```

### Inspect Execution Reports

```bash
# Retrieve summary report for a specific run number
zenitest report <run_number>
```

---

## 7. Best Practices

1. **Clear, Semantic Actions**: Write action descriptions referencing visible UI text or clear button/input labels (e.g. `Click the 'Checkout' button`, `Type 'demo@example.com' into the Email input`).
2. **Explicit Validations**: State clearly what text, component, or screen state needs to be verified.
3. **Keep Steps Atomic**: Separate distinct user interactions into individual `act` and `validate` entries.
4. **Environment Flexibility**: Set both `localURL` and `prodURL` in web tests or `config.yaml` so tests can be toggled using `--local` or `--prod`.
5. **No Hardcoded Credentials**: Always use `${secret.<KEY>}` for passwords, tokens, and personal credentials.
