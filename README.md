<div align="center">

<img src="assets/logo.png" alt="PromptRunner logo" width="300"/>

# PromptRunner

**Repeatable black-box testing for AI chats**

**Run an interview question bank through a chat and collect the answers in Markdown**

[![Русский](https://img.shields.io/badge/README_Language-Русский-blue)](README_RU.md)
[![English](https://img.shields.io/badge/README_Language-English-brightgreen)](README.md)

</div>

PromptRunner is a desktop app for macOS and Windows that runs a queue of technical interview questions through an AI chat. It builds a prompt for each question, sends it through the visible chat interface, waits for generation to finish, and saves the copied reply in the question bank.

The app tests the workflow a person uses to submit a prompt and retrieve an answer. It drives the system mouse, keyboard, and clipboard, and recognizes chat states from screen pixels. The chat handles generation. PromptRunner uses the visible interface throughout, without calling the chat's API or inspecting its DOM or accessibility tree.

This is useful for repeating the same workflow after a chat UI change, collecting answers in batches, and filling a question bank over several sessions. A saved answer records a completed interaction. Reviewing the accuracy and quality of the answer is a separate step.

## Contents

- [Capabilities](#capabilities)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Question bank and prompts](#question-bank)
- [Screen calibration](#calibration)
- [Sessions, progress, and settings](#sessions)
- [How a run works](#run-flow)
- [Local files and data](#local-data)
- [Troubleshooting](#troubleshooting)
- [Development and builds](#development)
- [Architecture and repository layout](#architecture)

<a name="capabilities"></a>

## Capabilities

| Capability | What you can do |
| --- | --- |
| Question queue | Run unanswered questions in numeric order by section, subtopic, and ID. |
| Languages | Allow Russian, English, or both and select one active language per run. |
| Prompt preview | Inspect the prompt template, subtopic context, and question together before sending. |
| Calibration profiles | Save monitor coordinates and chat layouts for reuse, with built-in and custom state templates. |
| Dry run | Check the queue and prompt construction without controlling the chat or writing answers. |
| Session control | Select a starting ID, cap the number of questions, pause, resume, or stop. |
| Chat operation | Paste and submit prompts, detect generation visually, scroll the reply, copy it, and periodically open a new chat. |
| Answer storage | Write each completed Markdown block into the corresponding bank file and skip IDs with existing answers. |
| Progress and logs | View the current ID, elapsed time, session count, and progress for the active language, section, and subtopic. |

```mermaid
flowchart LR
    Bank["Question bank"] --> Prompt["Build a contextual prompt"]
    Prompt --> Chat["Send through the chat interface"]
    Chat --> Screen["Detect generation on screen"]
    Screen --> Copy["Copy the completed reply"]
    Copy --> Save["Write it back to the bank"]
```

<a name="installation"></a>

## Installation

| Platform | Package | Installation |
| --- | --- | --- |
| macOS | `PromptRunner.app` | Copy the app bundle from `release/` after building it, or from the package you received, to Applications and open it. In **System Settings → Privacy & Security**, enable **Accessibility** for mouse and keyboard control and **Screen & System Audio Recording** for screen capture if prompted. [macOS privacy settings](https://support.apple.com/guide/mac-help/-mchl211c911f/mac) |
| Windows x64 | `PromptRunner-windows-x64-setup.exe` | Run the NSIS installer and open PromptRunner. The **Package Windows** workflow provides the installer in the `promptrunner-windows` artifact after a successful run. |

On Windows, open the successful run for the commit you want, download **Artifacts → promptrunner-windows**, and extract the ZIP before running the installer. [Windows builds on GitHub](https://github.com/TheAndreyZakharov/PromptRunner/actions/workflows/package-windows.yml) · [Downloading artifacts](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)

If you need to produce either package yourself, use the commands in [Development and builds](#development). Prepare a local, writable copy of the question bank for a live session. [IT-Interview-Question-Bank](https://github.com/TheAndreyZakharov/IT-Interview-Question-Bank)

<a name="quick-start"></a>

## Quick start

1. Open the AI chat you want to test. Keep it visible on one monitor and keep the window size, zoom, and theme stable.
2. Open **Session** (`Сессия`) in PromptRunner and choose the root of your local question bank.
3. Set the allowed languages and select the active language. Click **Validate bank** (`Проверить банк`) to see the first unanswered ID.
4. Click **Preview prompt** (`Предпросмотр промпта`) and check the selected question and its context.
5. Enable **Dry run without clicks** (`Проверочный прогон без кликов`), set the session limit to `1`, and click **Start** (`Старт`).
6. In **Screen calibration** (`Калибровка зон`), map and save all six zones for the target chat.
7. Return to **Session**, validate the bank again, select the saved profile, and turn off dry run. Start with a one-question live run.
8. On **Home** (`Главная`), check the session log, then open the question's Markdown file to verify the saved reply before raising the limit.

The desktop interface uses Russian labels. The `RU` and `EN` controls select the question-bank language, and the badges at the top of this page switch the documentation language.

<a name="question-bank"></a>

## Question bank and prompts

Select the repository root containing `tools/` and the folders for the languages you use. Both topic trees must exist for the active language.

```text
IT-Interview-Question-Bank/
├── tools/
│   └── answer-generation-prompt.md
├── RU/
│   ├── Questions_By_Topic_RU/
│   └── Questions_with_AI_Answers_By_Topic_RU/
└── EN/
    ├── Questions_By_Topic_EN/
    └── Questions_with_AI_Answers_By_Topic_EN/
```

| Bank component | How PromptRunner uses it |
| --- | --- |
| `tools/answer-generation-prompt.md` | Supplies the shared instructions at the top of each prompt. |
| `Questions_By_Topic_<LANG>/` | Supplies the questions from the current section and subtopic as context. These files are read only. |
| `Questions_with_AI_Answers_By_Topic_<LANG>/` | Supplies the work queue and receives the answers in place. The files must already contain the question entries. |
| Numbered headings such as `## 2. Networking` and `### 2.1 TCP` | Group questions for numeric ordering, context selection, and progress reporting. |
| Question marker such as `- What is TCP? [id: EN-000001]` | Identifies a question. IDs must be unique within each language's topic tree. |
| Completed question header such as `- **What is TCP?** [id: EN-000001]` | Marks an ID as answered so the queue skips it. |

The final prompt contains the shared instructions, the list of context questions under `## Контекст текущей подтемы`, and the current question and ID under `## Текущий вопрос`. The preview uses the same builder as a live run.

The writer accepts a plain reply or a copied block with an `*Answer:*` or `*Ответ:*` marker. It checks for empty content, a mismatched ID, and recognizable prompt text. It strips Markdown fence lines and writes a fresh block with the original question header and the canonical `*Ответ:*` marker in both bank languages.

```markdown
- **What is TCP?** [id: EN-000001]
*Ответ:*

TCP is a transport protocol that provides reliable, ordered delivery.
```

<a name="calibration"></a>

## Screen calibration

1. Arrange the target chat as it will appear during the run. Keep the composer, generation controls, and reply area visible.
2. Open **Screen calibration** and click **Open screen markup** (`Открыть разметку поверх экрана`). Choose the monitor showing the chat. PromptRunner briefly hides its own windows to capture the monitor for markup.
3. Drag each zone from the palette onto the capture, or select a zone and click the capture. Move its rectangle and resize it by any edge or corner.
4. Click **Lock** (`Зафиксировать`) for each zone. Unlock a zone if it needs adjusting.
5. Give the profile a name and click **Done (6/6)** (`Готово`). PromptRunner saves the profile and selects it for the session. Recalibrating a selected profile updates that profile.

The editor starts at 75% zoom. Scroll the capture or use the zoom menu (10–500%), `Cmd/Ctrl +`, `Cmd/Ctrl −`, `Cmd/Ctrl 0` (100%), or `Cmd/Ctrl` with the mouse wheel. You can also edit `x`, `y`, `width`, and `height` in the calibration tab, read the pointer position, and test a click or scroll there. Action tests operate on the live desktop.

### Required zones

| Zone | Type | Where to place it |
| --- | --- | --- |
| `input` | Action | Inside the prompt field so a click gives the composer keyboard focus. |
| `send` | Action | Inside the send button when the input contains a prompt. |
| `copy` | Action | Inside the copy button for the completed assistant reply. |
| `new_chat` | Action | Inside the chat's new-chat control or the focus target for its shortcut. The profile requires this zone even with automatic resets disabled. |
| `scroll` | Action | Over the scrollable reply area so the mouse wheel reaches the chat content. |
| `generation_state` | Observation | Over a stable control area that visibly changes between ready to send, generating, and idle. |

Save separate profiles for different chat layouts, monitors, or display scales. Clear the selected profile in **Session** before calibrating to create a separate profile. The run checks the saved monitor ID, resolution, and scale. Recalibrate when the chat window moves or its controls change position.

### Visual state templates

| Template | What to capture |
| --- | --- |
| `send` | The prompt is in the composer and the send control is ready. |
| `writing` / `busy` | The chat is actively generating a reply, for example when the stop indicator is visible. |
| `no_prompt` | The composer is empty and generation has finished, or a new chat is idle. |

Built-in dark, light, and Windows variants are matched alongside any configured template. If they do not fit your chat, open **Observation** (`Наблюдение`) in calibration and use the three capture buttons or supply paths to your own template files. Capture each state from the same observation zone with the same chat layout. Keep custom templates at their saved paths.

The detector resizes the sampled zone to each template and scores pixel similarity. It classifies the best matching state when the score reaches the profile threshold (0.82 by default). PromptRunner moves the pointer out of the observation zone around submission so hover effects are less likely to alter the sampled pixels.

<a name="sessions"></a>

## Sessions, progress, and settings

| Control or indicator | Behavior |
| --- | --- |
| **Home** (`Главная`) | Shows the current run status, question ID, number processed, elapsed time, and start and pause/resume shortcuts. |
| **Session** (`Сессия`) | Holds the bank path, allowed and active languages, start ID, session limit, profile, dry-run toggle, preview, and run controls. |
| Starting ID | Bank validation suggests the first unanswered ID. You can enter an existing ID to start from that point in the queue. Already answered IDs are skipped. |
| Questions per session | A blank field runs through the remaining queue. A positive limit caps the questions processed in that session. |
| Pause, resume, and stop | Pause holds the runner at a control checkpoint. Resume continues the active run. Stop exits the run at a checkpoint and keeps completed answers. |
| Dry run | Walks the queue and builds prompts without calibration, input, or answer writes. It still records run events and a saved position. Validate the bank before switching to a live run to reload the actual first unanswered ID. |
| Progress bars | Show answered versus total for the active language's bank, current section, and current subtopic. The session counter, including dry-run processing, is separate. |
| Log | Shows up to 1,000 events, newest first. **Clear** resets the visible log. The persisted event file retains its own history. |
| Theme | Switches the PromptRunner interface between system, light, and dark. Dark is the default. The current build resets a saved system choice to dark on the next launch. |

Use **Validate bank** after editing the bank or before resuming a separate session. The runner checks a fingerprint of the active-language answer tree and the prompt template. Validation updates an outdated fingerprint and discards the stale position for the same bank and language when needed.

### Timing and clipboard settings

Changes are applied to the next run. Time values below are in seconds.

| Setting | Default | Effect |
| --- | ---: | --- |
| State polling interval | 10 | Checks generation visually at this interval (minimum 1). |
| Generation timeout | 600 | Stops with an error when generation still has no confirmed completion (minimum 10 in the UI). |
| Send retry delay | 10 | Waits for `writing` before retrying the send click (1–300). |
| Scroll after reply | 2 | Continues scrolling briefly after completion before copying (0–30). |
| Cooldown between prompts | 12 | Pauses between questions. Set to `0` to disable the delay. |
| `no_prompt` confirmations | 2 | Requires this many matching polls after generation (1–5). |
| Send attempts | 3 | Caps send clicks after pasting (1–8). The same limit is used for copy attempts. |
| New chat every N questions | 100 | Opens a fresh chat after N processed questions in a live session. Set to `0` to disable it. |
| Restore clipboard | On | Attempts to restore the previous clipboard text after writing an answer. Other clipboard formats are outside this setting. |

In the current UI, changing **Send retry delay** or **Scroll after reply** alone does not save the change. Edit one of the other numeric settings in the same panel afterward to save the displayed values together.

<a name="run-flow"></a>

## How a run works

```mermaid
flowchart TD
    Start["Validate the bank and select the first eligible ID"] --> Next{"Another question within the session limit?"}
    Next -->|No| End["Finish the session"]
    Next -->|Yes| Build["Build the prompt from the template, context, and question"]
    Build --> Mode{"Dry run?"}
    Mode -->|Yes| Record["Record progress and go to the next ID"]
    Mode -->|No| Paste["Focus the composer and paste the prompt"]
    Paste --> Send["Confirm send, click, and wait for writing"]
    Send --> Wait["Scroll and wait for repeated no_prompt matches"]
    Wait --> Save["Copy, check, and write the answer"]
    Save --> Reset{"New chat due?"}
    Reset -->|Yes| Open["Open a chat and check that the composer is idle"]
    Reset -->|No| Record
    Open --> Record
    Record --> Next
```

In a live session, the runner pastes through the clipboard using `Cmd+V` on macOS or `Ctrl+V` on Windows. It confirms `send`, clicks within the calibrated zone, and retries if generation fails to start within the configured delay. It scrolls through the response during generation and waits for the configured number of `no_prompt` confirmations.

Before clicking **Copy**, the runner sets a recognizable placeholder in the clipboard so it can tell whether the click changed the text. It retries on an unchanged clipboard. The writer stages the updated Markdown in a temporary file beside the original, replaces the destination, and verifies the saved block. A new-chat reset clicks the configured zone, sends `Cmd+N` or `Ctrl+N`, and checks for an idle composer before continuing.

Unrecognized screen states, a generation timeout, and failures to copy or save stop the run with an error. The log shows which step and question were active so you can correct the setup and validate the bank before restarting.

<a name="local-data"></a>

## Local files and data

| Data | macOS | Windows |
| --- | --- | --- |
| Settings and calibration profiles | `~/Library/Application Support/PromptRunner/` | `%APPDATA%\PromptRunner\` |
| Progress, events, and built-in templates | `~/Library/Application Support/PromptRunner/` | `%LOCALAPPDATA%\PromptRunner\` |
| Question bank and generated answers | The local bank folder selected in **Session** | The local bank folder selected in **Session** |

| Path within the application folder | Contents |
| --- | --- |
| `settings.json` | Bank path, language selection, selected profile, theme, and run settings. |
| `profiles/*.json` | Named monitor profiles with zone coordinates, display scale, and template paths. |
| `progress.json` | Active bank and language, bank fingerprint, last processed ID, and session position. |
| `events.jsonl` | Recent runner events, with up to 1,000 entries on disk. |
| `templates/` | Local copies of the built-in state patterns. Custom captures use the paths you specify. |

Prompts and their subtopic context are sent through the selected chat. If the chat is a hosted service, its own data handling applies to the submitted text.

<a name="troubleshooting"></a>

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The bank cannot be validated | Select the root that contains `tools/answer-generation-prompt.md` and both topic trees for the active language. Check IDs for duplicates and confirm the language is allowed. |
| The suggested ID is unexpected | Validate the bank again. Check for an existing bold question header, the active language, and any manually entered starting ID. |
| Screen capture is blank or clicks fail on macOS | Check Screen Recording and Accessibility permissions for the app you actually launched, then reopen it. |
| The monitor is unavailable or the layout shifted | Recalibrate on the correct monitor after changing resolution, scaling, window size, zoom, or theme. |
| The prompt does not reach `send`, or `writing` is missed | Test the input and send zones and capture fresh visual templates from the same observation area. If the chat responds slowly, allow more time before retrying. |
| `PAUSED_AMBIGUOUS` or a generation timeout appears | Check whether the chat UI was covered or changed. Capture fresh templates for generation and the empty composer, or adjust the timeout for slow replies. |
| Copy does not update the clipboard | Check that the reply's copy button is in the `copy` zone after scrolling. Test that it copies plain text or Markdown from the intended reply. |
| The new-chat reset fails | Check the calibrated target and whether `Cmd+N` or `Ctrl+N` opens a chat in that interface. Set the interval to `0` if new chats will be opened manually. |
| The bank fingerprint changed | Open **Session**, click **Validate bank**, and start with the newly suggested ID. |

<a name="development"></a>

## Development and builds

Use Node.js with npm and stable Rust. The Windows workflow uses Node.js 22. Tauri builds require Xcode Command Line Tools on macOS or the Microsoft C++ build tools and WebView2 on Windows. [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/)

### Run from source

Clone the repository and install its locked dependencies.

```bash
git clone https://github.com/TheAndreyZakharov/PromptRunner.git
cd PromptRunner
npm ci
```

| Command | Purpose |
| --- | --- |
| `npm run dev:app` | Starts the desktop app through the Bash developer script on macOS. |
| `npm run tauri dev` | Starts the desktop app directly through Tauri, including from a Windows terminal. |
| `npm run build` | Type-checks the frontend and builds it into `dist/`. App packages use the commands below. |
| `npm test` | Runs the Rust unit tests for question parsing, ordering, progress, prompts, input helpers, visual assets, and Markdown writing. |

The developer script keeps Rust build data in a cache outside the default repository build directory. Set `PROMPTRUNNER_CACHE_DIR` to choose its base path. At around 2 GB it removes the old debug incremental cache before launch.

To run the optional smoke test against a real Russian bank, pass its local repository root.

```bash
PROMPTRUNNER_BANK_ROOT="/path/to/IT-Interview-Question-Bank" npm test -- real_bank_smoke_test_when_configured
```

### Build for Windows only

On GitHub, open **Actions → Package Windows → Run workflow**, choose the published branch, and enter any unique `build_id`. The same job can be dispatched from the terminal with GitHub CLI. Wait for it to succeed and download the `promptrunner-windows` artifact. The workflow keeps it for 7 days. [Running a GitHub Actions workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

```bash
gh workflow run package-windows.yml --ref main -f build_id="$(date +%s)"
```

On a Windows machine with the dependencies above, you can also build the NSIS installer locally. Tauri writes it under `src-tauri/target/release/bundle/nsis/`.

```powershell
npm run tauri build -- --bundles nsis --config src-tauri/tauri.package.conf.json
```

### Build macOS and Windows together

On macOS, make sure the working tree is clean and the current branch points to the same commit as `origin`. Authenticate once with `gh auth login` and run the packaging script.

```bash
npm run package:all
```

The script builds the macOS app locally, dispatches the Windows job, waits for it, and downloads the installer. By default it replaces the previous package outputs with these files in `release/`.

| Output | Contents |
| --- | --- |
| `PromptRunner.app` | Native macOS application bundle. |
| `PromptRunner-windows-x64-setup.exe` | Windows x64 NSIS installer. |
| `SHA256SUMS` | Checksums for the macOS binary inside the app bundle and the Windows installer. |

<a name="architecture"></a>

## Architecture and repository layout

The TypeScript interface manages configuration, calibration, and progress through Tauri commands and events. The Rust runner owns the session and uses the filesystem, desktop input, screen capture, and clipboard to move each question through the workflow.

```mermaid
flowchart LR
    UI["TypeScript UI and calibration window"] <-->|Commands and events| Tauri["Tauri command layer"]
    Tauri --> Runner["Rust session runner"]
    Tauri --> Local["Settings, profiles, and templates"]
    Runner --> Bank["Bank parser and prompt builder"]
    Runner --> Desktop["Screen capture, mouse, keyboard, and clipboard"]
    Desktop <--> Chat["Target AI chat"]
    Runner --> Writer["Markdown writer"]
    Runner --> Progress["Progress and event log"]
    Bank --> Files["Local question bank"]
    Writer --> Files
```

| Path | Responsibility |
| --- | --- |
| [`src/`](src/) | Main view, session controls, calibration UI, styles, and frontend types. |
| [`src-tauri/src/lib.rs`](src-tauri/src/lib.rs) | Tauri commands, application windows, and the bridge to the runner. |
| [`bank.rs`](src-tauri/src/bank.rs) and [`prompt.rs`](src-tauri/src/prompt.rs) | Bank discovery, Markdown parsing, ordering, progress metrics, and prompt assembly. |
| [`runner.rs`](src-tauri/src/runner.rs) | Session lifecycle, queue processing, state checks, retries, and run events. |
| [`input.rs`](src-tauri/src/input.rs) and [`visual.rs`](src-tauri/src/visual.rs) | Pointer and keyboard actions, monitor capture, template comparison, and state detection. |
| [`writer.rs`](src-tauri/src/writer.rs), [`profile.rs`](src-tauri/src/profile.rs), and [`progress.rs`](src-tauri/src/progress.rs) | Answer formatting and persistence, calibration profiles, resumption state, and logs. |
| [`assets/`](assets/) | Project logo and bundled visual templates. |
| [`scripts/`](scripts/) and [Windows packaging workflow](.github/workflows/package-windows.yml) | Development startup and distributable packaging. |
