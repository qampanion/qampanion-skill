---
name: qampanion
description: Use Qampanion MCP to list and create devices, list test cases and test plans, create, update, and delete test cases, test plans, steps, actions, network request steps, script steps, and excluded zones, get test results, get UI hierarchy, perform actions, take snapshots, or run tests on a device via MCP tools. Use when the user wants to query or modify a .qpn project package, discover or create available devices, run a test case or test plan, interact with a device screen, or generate a fully automated test case with snapshots.
license: MIT
---

# Skill: Qampanion MCP

## What Qampanion is

Qampanion is a macOS app for creating and running end-to-end (E2E) tests for iOS and Android apps.
The Qampanion MCP server lets an AI agent control Qampanion without the GUI.

Use this skill to launch apps, explore screens, create projects and tests, run tests, and get results.

### Key concepts

- A **project package** is a `.qpn` folder. It contains `project.yaml` and `snapshots/<testCaseID>/<stepID>.png`.
- The `project` tool parameter is the path to the project package.
- The project file contains the project `id`, `name`, `parameters`, `testCases`, and `testPlans`.
- A **test case** is a full E2E test. It has `id`, `name`, `description`, `parameters`, `defaultValues`, and `steps`.
- A **test plan** is a named list of test cases. It has `id`, `name`, and `testCaseIDs`. A plan runs its test cases one by one.
- A **step** has `actions` and `excludedZones`. Its type is **default**, **linked**, **network request**, or **script**.
- A **default step** represents one screen state. Its actions tap, long press, swipe, type, wait, or check that an element is visible or not visible on that screen.
- A **linked step** calls another test case. Use it to reuse test logic without duplicate steps and actions.
- A **network request step** sends an HTTP request and validates the response. It does not use the device screen.
- Use a network request step to test API calls, validate response fields, or save response values to environment variables.
- A **script step** runs a bash script on the host Mac. It does not use the device screen.
- Use a script step to run host commands, prepare test data, or integrate with external tools.
- The **next step** is the next screen state after the actions are done.
- A **snapshot** is the reference screenshot for a default step.
- During a run, Qampanion compares the device screen with the snapshot.

The MCP server command is:

```sh
/Applications/Qampanion.app/Contents/MacOS/QampanionMCP
```

The CLI command is:

```sh
/Applications/Qampanion.app/Contents/MacOS/QampanionCLI
```

## Setup

Install dependencies and runtimes only through the CLI in a terminal.
There is no MCP tool for installation.

```sh
/Applications/Qampanion.app/Contents/MacOS/QampanionCLI install-dependencies --platform apple|android
/Applications/Qampanion.app/Contents/MacOS/QampanionCLI install-runtime --os ios|android
```

These commands can take a long time. Android dependencies take about 15-25 minutes.
Wait until each command finishes. Do not close the terminal.
Use `check_dependencies` to check the installed tools.
Use `get_runtimes` and `create_device` to create devices.

## Rules

### Coordinates

- `get_ui_hierarchy` returns coordinates in device pixel space.
- Use these coordinates directly in `perform_action` and `create_action`. Do not scale them.
- Never guess or invent coordinates.
- To tap the center of an element, use `cx = x + width / 2` and `cy = y + height / 2`.

### Element actions

- Action type `tapElement` taps a UI element that Qampanion finds at run time. It does not use coordinates.
- Prefer it to `tap` when the element has an ID or a stable name.
- Action type `longPressElement` holds the center of an element for `seconds`.
- Action type `assertVisible` fails with `Element not found` if no element matches.
- Action type `assertNotVisible` fails with `Element is still visible` if an element matches. It passes on the first read with no match.
- These types use the same `element_id` and `element_text` rules as `tapElement`.
- Pass `element_id` and/or `element_text`. When both are set, both must match.
- Read the values from `get_ui_hierarchy`. The `identifier` field holds the element ID.
- The selector is Maestro-compatible. Use the Maestro `id` and `text` values as they are.
- A value is a case-insensitive regex that matches the whole value, or an exact case-sensitive string. Use `.*Login.*` to match a part. Do not add `(?i)`, `(?s)`, or `(?m)`.
- `element_id` checks the identifier and the part after the last `/`. `element_text` checks the name and description.
- An invalid regex is literal text. Nested unbounded quantifiers like `(a+)+` and lookbehind are not supported.
- In project.yaml the keys are `elementID` and `elementText`. The CLI options are `--element-id` and `--element-text`.
- If several elements match, the smallest one wins. If none match after 3 reads, 5 seconds apart, the action fails.
- Self-healing cannot change `assertVisible` and `assertNotVisible` actions.

### Long press and seconds

- Action type `longPress` holds the point `x`, `y` for `seconds`.
- `seconds` is a number. `wait`, `longPress`, and `longPressElement` accept `0.5` and `0`. The maximum is 2147483.

### Names and descriptions

Describe the intent: what is checked and why.
Do not describe details that can change.
Never put linked test case names, typed values, coordinates, or status codes in a description.
These details belong in the entity fields and become stale in text.
Use English, one phrase, and no trailing period.

- **Test case name:** `«Action» «Object» Flow` in Title Case. Examples: `Login Flow`, `Card Creating Flow`, `API Login`.
- **Test case description:** the test goal and final verified result. Do not include dependencies or test data.
  - Good: `Verify that a user can create a card and see its details`
  - Bad: `...Depends on 'Deck Creation Flow'`
- **Default step:** `«Screen» — «what is verified here»`.
  - Example: `Login Screen — verify the login form is shown`
  - Do not list the step actions in the description.
  - For a transition without verification, state its goal: `Login Screen — enter credentials and proceed`.
- **Action:** `«Verb» the «element»`. Use the element name from `get_ui_hierarchy`, not the typed value.
  - Examples: `Tap the Login button`, `Type the user email into the Email field`.
  - If a value has a semantic role, name the role: `valid credentials`, `search query`.
- **Network request step:** `«METHOD» «path» — «purpose»`. Example: `POST /login — authenticate the test user`.
- **Comparison parameter:** state what is validated. Example: `Auth token is returned`.
- **Script step:** state the script goal. Example: `Prepare test user data`.
- **Linked step:** use a short name for the called scenario. Example: `Create Deck`.
- **Excluded zone:** state what is ignored and why it is non-deterministic.
  - Examples: `Status Bar — time and battery change`, `Ad banner — random content`.
  - Never describe a zone by its coordinates.

### Excluded zones

Use an excluded zone only for content that is unpredictable by nature: time, battery, animations, or random data.
Never use a zone to hide a real bug.
If the diff shows a layout or content error, fix the app or the test.

- Use a **global** zone when the same element repeats on every screen, such as the status bar.
- Use a **local** zone when the element is specific to one step.
- Take element coordinates from `get_ui_hierarchy` or from the diff in the app.
- Run the test and call `get_test_result` before you add a zone during test creation.
- For a snapshot failure, read `reportMD` and compare the expected and actual screenshots.
- Run the test again after you add a zone.

### Test results and reports

Always call `get_test_result` after `run_test_case`.
After `run_test_plan`, call it for each test case in the plan.
Call it even when the run tool returns an error.

Read `reportMD` for the steps, their statuses, and failure reasons.
Use `finalStatus` and `failureReason` for the summary.
Open `reportDiff` to see a snapshot difference.

- `reportHTML` is self-contained and includes screenshots. Open it in a browser or send it alone.
- `reportGIF` is an animation of the actual screenshots.
- Original screenshots are in subfolders of `reportDir`.
- Report files are local. Qampanion does not upload them.
- A cancelled run or a run that ended with an error has no report. The `report*` keys are missing.
- Show the report paths to the user. Open `reportHTML` when it helps.

## Workflows

### Which workflow to use

| Goal | Calls in order |
| --- | --- |
| Explore an app by hand | `get_devices` → `launch_app` → `get_ui_hierarchy` → `perform_action`, then repeat |
| Create a test case | `get_devices` → `launch_app` → `create_test_case` → for each screen: `get_ui_hierarchy`, `create_step`, `take_snapshot`, `create_action`, `perform_action` → `run_test_case` → `get_test_result` |
| Run tests and get a report | `get_devices` → `get_test_cases` or `get_test_plans` → `run_test_case` or `run_test_plan` → `get_test_result` → read `reportMD` |
| Set up a Mac | `check_dependencies` → CLI install → `get_runtimes` → `create_device` → `get_devices` |

- Call `launch_app` first when you work with the screen. It boots the device and starts the app.
- Do not call `launch_app` before `run_test_case` or `run_test_plan`. They boot the device, reinstall the app (the app data is reset), and launch it.

### Explore the app

```text
1. get_devices() → pick device_id
2. launch_app(device_id, bundle) → boots the device and starts the app
3. get_ui_hierarchy(device_id) → find the target element
4. perform_action(project, device_id, type, ...) → interact, then repeat from step 3
```

### Create a project

```text
1. create_project(path, name) → get the project package path
```

### Create an empty test case template

Use this workflow to create steps and placeholder actions without snapshots or real device interaction.

```text
1. get_devices() → pick device_id
2. launch_app(device_id, bundle)
3. create_test_case(project, name, description) → get test_case_id
4. For each screen:
   create_step(project, test_case_id, description) → get step_id
   create_action(project, test_case_id, step_id, description, type, ...)
```

Do not call `perform_action` or `take_snapshot` in this workflow.

### Create a full test case with snapshots

You need the project path, device ID, and app bundle path.

For each screen, inspect the screen, create the step, take its snapshot, record the action, and perform the action.
Then repeat for the next screen.

```text
1. get_devices() → pick device_id
2. launch_app(device_id, bundle)
3. create_test_case(project, name, description) → get test_case_id
4. For each screen:
   a. get_ui_hierarchy(device_id)
   b. create_step(project, test_case_id, description) → get step_id
   c. take_snapshot(project, device_id, test_case_id, step_id)
   d. create_action(project, test_case_id, step_id, description, type, ...)
   e. perform_action(project, device_id, type, ...)
5. run_test_case(project, bundle, device_id, test_case_id)
6. get_test_result(test_case_id) → report the result
```

Use coordinates from `get_ui_hierarchy`.
For a slow screen, add a wait before the snapshot: create and perform the same `wait` action.

### Create a test case with network request steps

```text
1. create_test_case(project, name, description) → get test_case_id
2. For each API call:
   create_network_request_step(project, test_case_id, description, url, method, ...) → get step_id
   create_comparison_parameter(project, test_case_id, step_id, key, comparison_type, ...)
3. Add default and linked steps as needed
```

Use `environment_key` to save a response value for later steps.

### Run tests and get a report

```text
1. get_devices() → pick device_id
2. get_test_cases(project) or get_test_plans(project) → find the ID by name
3. run_test_case(project, bundle, device_id, test_case_id)
   or run_test_plan(project, bundle, device_id, test_plan_id)
4. get_test_result(test_case_id) → for a plan, call it for each test case of the plan
5. Read reportMD → open reportDiff for a snapshot mismatch → show the paths to the user
```

To read an earlier result without a new run, skip step 3.

### Set up a Mac for testing

Use this workflow before the first run on a new Mac or when a tool, runtime, or device is missing.
Never install Xcode. The user must install it from the App Store.

```text
1. check_dependencies()
2. If tools are missing, run the CLI install-dependencies command in a terminal
3. Wait until it finishes, then call check_dependencies() again
4. If no runtime is installed, run the CLI install-runtime command in a terminal and wait
5. get_runtimes(os) → pick runtime_id and device_type_id
6. create_device(os, name, runtime_id, device_type_id)
7. get_devices() → confirm the new device is listed
8. Start test automation with launch_app, run_test_case, or other tools
```

## When not to use this skill

- The user works inside the Qampanion GUI app, not through MCP.
- The task is unrelated to Qampanion testing.
