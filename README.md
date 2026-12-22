![Qampanion Agent Skill](assets/banner.png)

# Qampanion Agent Skill

The Qampanion Agent Skill lets AI coding agents such as Claude Code, Codex, Cursor and Kimi create and run end-to-end tests for iOS, Android and macOS apps. The agent prepares devices, explores the screen, builds test cases with snapshots, runs them and reads the results. [Qampanion](https://qampanion.com) is a Mac app. It includes the CLI and the MCP server, and it can install the skill.

## How do I let an AI agent create and run app tests?

1. Download [Qampanion from qampanion.com](https://qampanion.com), or run `brew install --cask qampanion/tap/qampanion`.
2. Open **Settings → CLI/MCP** and click **Install AI Skill**. Or run this in a terminal:

   ```bash
   /Applications/Qampanion.app/Contents/MacOS/QampanionCLI install-skill
   ```

3. Add the Qampanion MCP server to your agent:

   ```json
   {
       "mcpServers": {
           "qampanion": {
               "command": "/Applications/Qampanion.app/Contents/MacOS/QampanionMCP"
           }
       }
   }
   ```

4. Restart your coding tool if it does not pick up the skill, then ask it: `Use Qampanion to create a test case for the login flow of <your app> on an iPhone simulator`.

The app downloads a pinned release of the skill, installs it into `~/.agents/skills/qampanion/` and links it for Claude Code and Codex. Update Qampanion to install a newer pinned version of the skill.

Full guide: [Qampanion MCP docs](https://qampanion.com/docs/mcp/).

## Found this through `npx skills` or skills.sh?

You can install the skill directly from this repository:

```bash
npx skills add qampanion/qampanion-skill
```

This installs only the instructions for your agent. The Qampanion app is still required: it provides the MCP server and runs the tests. Do steps 1 and 3 above to finish the setup.

## What can the agent do?

- Check the setup and list devices and runtimes
- Create iOS simulators and Android emulators
- Install and launch a `.app` or `.apk` on a simulator, an emulator or a connected device
- Launch and test a macOS `.app` on your Mac
- Read the UI hierarchy of the screen and perform actions (tap, long press, swipe, type, wait, check that an element is visible)
- Take snapshots and create test cases with steps, actions and excluded zones
- Add network request steps and script steps
- Create test plans
- Run a test case or a test plan and read the result

Qampanion does not build your app. Build it with your IDE or `xcodebuild`, then give Qampanion the `.app` or `.apk` file.

## Can the agent test macOS apps?

Yes. Your Mac is the device `this-mac`, so you do not need a simulator.

- Allow Screen Recording and Accessibility for the app that starts the test, such as your agent app or terminal.
- A test uses the real mouse and keyboard. Do not touch them during a run.
- Each run force-quits the app and launches it again. Save your work in the app first.
- The app keeps its saved data between runs.
- Qampanion works with one window of the app. It cannot use the menu bar.
- You cannot test Finder, Dock or other apps from `/System/Library/CoreServices`.

## Where does the skill come from?

The Qampanion app downloads `skills/qampanion/SKILL.md` from a pinned GitHub release in this repository. If you install the skill directly from this repository, update it when you update the app.

## Learn more

- [Getting started](https://qampanion.com/docs/getting-started/)
- [MCP server](https://qampanion.com/docs/mcp/)
- [CLI](https://qampanion.com/docs/cli/)

## License

The skill in this repository is licensed under the [MIT License](LICENSE). The Qampanion app is licensed under GPL-3.0.
