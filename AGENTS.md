# QuizGame

SportWatch quiz with six topics (Music, History, Art, Science, Sports, Geography), ten multiple-choice questions each. The start page is a two-page swiper: topic list and "Quiz History", which shows the last stored score per topic. Demonstrates `@system.storage` key-value storage. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5`) |
| System modules | `@system.storage`; navigation imports `@ohos.router` |
| Permissions | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Topic list, reads scores from storage |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Swiper with topics, history and page dots |
| `entry/src/main/js/MainAbility/pages/art/art.js` | Questions, scoring and saving for one topic; `music`, `history`, `science`, `sports` and `geography` are copies with their own data |
| `entry/src/main/js/MainAbility/pages/art/art.hml` | Question list with option buttons and "Finish Quiz" |

## Data model and scoring

| Item | Detail |
|---|---|
| Question | `{ id, question, options[4], correctAnswer }`; `correctAnswer` is a 0-based index into `options` |
| Storage key | `<topic>_quiz` (for example `art_quiz`), written by `finishQuiz()`, read by `getResults()` in `index.js` |
| Score | 10 points per correct answer |
| Page name | `selectTopic` lowercases the topic name and opens `pages/<topic>/<topic>`, so topic, folder and storage key must match |

- The option buttons call `selectOption($idx + 1)` (1-based) while `correctAnswer` is 0-based. The two do not match; fix both sides together in all six topics.
- `selectOption` advances `currentQuestionIndex` on every tap, so it assumes the questions are answered once and from top to bottom, although the list scrolls freely.
- `finishQuiz()` saves the score and stays on the page. Swiping right returns to the start page.
- `i18n/` holds only template strings; UI texts are hard-coded.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing locally in DevEco Studio before installing on a device.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a SportWatch emulator ([Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator)) or a physical device ([Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch)).

There are no automated tests in this repo.

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components. Prefer `@system.*` modules.
- The six topic pages are copies: apply logic and style changes to all of them.
- New pages must be added to `module.js[0].pages` in `config.json`; the first entry is the start page.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and in this exact casing.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
