### Matthew Alberto

Software engineer building learning apps and games. I work mostly in Python and TypeScript, Flutter and Dart, on Firebase and Google Cloud.

**Now:** building [Munchmon](https://munchmon.com), a mobile app that turns a photo of a child's marked homework into a few minutes of daily review and game practice built from their own mistakes. Not released yet; there is a waitlist.

**Before:** early engineer on the founding engineering team at Fluent Forever, a language-learning company; the company passed $2.5M ARR (Series A) while I was there. With my co-founder I ran [Speakada](https://speakada.com), which sold Anki flashcard decks for language learners, and I built [SpeakPrac](https://play.google.com/store/apps/details?id=com.speakprac.speakprac), a speaking-practice app on Google Play.

#### Open-source contributions

Fixes merged into tools that games and learning apps are built on. Each one starts from a bug I found. I add a test that reproduces the bug, then the fix that makes the test pass.

##### Games

| Project | What the fix does | Status |
|---|---|---|
| [Flame Game Engine](https://github.com/flame-engine/flame) [#4214](https://github.com/flame-engine/flame/pull/4214) | Text boxes can limit how many lines they show, with box size and typing effect following the limit. | Merged |
| [Flame Game Engine](https://github.com/flame-engine/flame) [#4230](https://github.com/flame-engine/flame/pull/4230) | Combining two text styles keeps what the second leaves unset, instead of resetting it to defaults. | Merged |
| [Flame Game Engine](https://github.com/flame-engine/flame) [#4241](https://github.com/flame-engine/flame/pull/4241) | A timer set to tick a fixed number of times really restarts when started again. | Merged |
| [Flame Game Engine](https://github.com/flame-engine/flame) [#4256](https://github.com/flame-engine/flame/pull/4256) | Background music stays stopped when it is stopped while the track is still loading. | Merged |
| [Flame Game Engine](https://github.com/flame-engine/flame) [#4261](https://github.com/flame-engine/flame/pull/4261) | A music track that finishes loading late no longer replaces a newer one. | Merged |
| [Flame Game Engine](https://github.com/flame-engine/flame) [#4307](https://github.com/flame-engine/flame/pull/4307) | Background music stays silent when the game is paused or in the background while a track loads. | Merged |
| [Flame Game Engine](https://github.com/flame-engine/flame) [#4353](https://github.com/flame-engine/flame/pull/4353) | Disabled buttons ignore taps properly and no longer look stuck down when enabled again. | Merged |

##### AI gaming environments for reinforcement learning

| Project | What the fix does | Status |
|---|---|---|
| [Farama Minigrid](https://github.com/Farama-Foundation/Minigrid) [#562](https://github.com/Farama-Foundation/Minigrid/pull/562) | A grid-world state gets the same hash after the agent walks away and back. | Merged |
| [Farama Minigrid](https://github.com/Farama-Foundation/Minigrid) [#584](https://github.com/Farama-Foundation/Minigrid/pull/584) | In the go-to-object game, pressing done now counts only next to where the target is now, so moving the target away no longer earns the reward. | Merged |
| [Farama PettingZoo](https://github.com/Farama-Foundation/PettingZoo) [#1580](https://github.com/Farama-Foundation/PettingZoo/pull/1580) | Turning a turn-based game into a parallel one now tells you which player moves first after a reset, and no longer writes that note into the original game's data. | Merged |
| [Farama PettingZoo](https://github.com/Farama-Foundation/PettingZoo) [#1632](https://github.com/Farama-Foundation/PettingZoo/pull/1632) | The four scripts that let a person play a game by keyboard no longer crash. | Merged |

##### AI and language tools

| Project | What the fix does | Status |
|---|---|---|
| [Google BudouX](https://github.com/google/budoux) [#1565](https://github.com/google/budoux/pull/1565) | Google's machine learning line breaker for Chinese, Japanese and Thai no longer splits a character from its accent mark or breaks an emoji. | Merged |
| [Google BudouX](https://github.com/google/budoux) [#1628](https://github.com/google/budoux/pull/1628) | Splitting text in a web page no longer crashes on sites built with webpack or Vite. | Merged |
| [Google BudouX](https://github.com/google/budoux) [#1631](https://github.com/google/budoux/pull/1631) | The Java version no longer crashes in Android apps that shrink their code for release. | Merged |
| [Google SentencePiece](https://github.com/google/sentencepiece) [#1418](https://github.com/google/sentencepiece/pull/1418) | In Google's tokenizer for language models, sending the training log to a file now works in Jupyter notebooks. | Merged |
| [Microsoft TypeChat](https://github.com/microsoft/TypeChat) [#605](https://github.com/microsoft/TypeChat/pull/605) | The AI model is now told which dictionary keys are allowed, instead of being told any key is fine and then having its answer rejected. | Merged |
| [Mozilla Pontoon](https://github.com/mozilla/pontoon) [#4691](https://github.com/mozilla/pontoon/pull/4691) | The translation platform's API description gives the right type for every field. | Merged |

##### Kids' coding and learning platforms

| Project | What the fix does | Status |
|---|---|---|
| [MIT App Inventor](https://github.com/mit-cml/appinventor-sources) [#4247](https://github.com/mit-cml/appinventor-sources/pull/4247) | The number block no longer turns a negative number or fraction into broken code when its base is changed. | Merged |
| [Raspberry Pi Foundation Blockly](https://github.com/RaspberryPiFoundation/blockly) [#10682](https://github.com/RaspberryPiFoundation/blockly/pull/10682) | Duplicating a nested block no longer pushes the original stack away. | Merged |
| [Raspberry Pi Foundation Blockly](https://github.com/RaspberryPiFoundation/blockly) [#10706](https://github.com/RaspberryPiFoundation/blockly/pull/10706) | Dropdown options that share a first word are shortened the same way whatever their order. | Merged |
| [Learning Equality Kolibri](https://github.com/learningequality/kolibri) [#15894](https://github.com/learningequality/kolibri/pull/15894) | Coach notifications reject an invalid result limit with a clear error instead of a server error. | Merged |
| [Learning Equality Kolibri](https://github.com/learningequality/kolibri) [#16178](https://github.com/learningequality/kolibri/pull/16178) | Listing a group twice in an assignment no longer causes a server error. | Merged |

##### Spaced repetition learning

| Project | What the fix does | Status |
|---|---|---|
| [FSRS](https://github.com/open-spaced-repetition/fsrs-rs) [#482](https://github.com/open-spaced-repetition/fsrs-rs/pull/482) | Upgrades the scheduler's random number libraries, with seeded results unchanged. | Merged |
| [FSRS](https://github.com/open-spaced-repetition/py-fsrs) [#159](https://github.com/open-spaced-repetition/py-fsrs/pull/159) | Randomly spread review intervals always stay inside their intended range of days. | Merged |
| [FSRS](https://github.com/open-spaced-repetition/fsrs-rs) [#489](https://github.com/open-spaced-repetition/fsrs-rs/pull/489) | Review costs no longer overflow and come out far too low for very large review histories. | Merged |
| [FSRS](https://github.com/open-spaced-repetition/fsrs-rs) [#493](https://github.com/open-spaced-repetition/fsrs-rs/pull/493) | The review simulator ignores cramming and no longer crashes on a review with no rating. | Merged |
| [FSRS](https://github.com/open-spaced-repetition/fsrs-rs) [#496](https://github.com/open-spaced-repetition/fsrs-rs/pull/496) | The review simulator now counts Anki's Grade Now answers when it learns how you answer cards, instead of ignoring them. | Merged |
| [FSRS](https://github.com/open-spaced-repetition/ts-fsrs) [#670](https://github.com/open-spaced-repetition/ts-fsrs/pull/670) | Review intervals stay near the maximum the learner sets, instead of landing far below it. | Merged |
| [AnkiConnect](https://github.com/FooSoft/anki-connect) [#416](https://github.com/FooSoft/anki-connect/pull/416) | Removing or replacing a tag that contains a space works the same way adding one does. | Merged |
| [AnkiConnect](https://git.sr.ht/~foosoft/anki-connect) [commit 6164dd7](https://git.sr.ht/~foosoft/anki-connect/commit/6164dd793835dc962610c6a1b2c780f21f8ccdd5) | Note type names that differ only in case are refused, instead of silently creating a broken "name+" field. Sent as a patch; committed by the maintainer with me as author. | Merged (credited commit) |
| [AnkiConnect](https://github.com/FooSoft/anki-connect) [commit f0d96a8](https://github.com/FooSoft/anki-connect/commit/f0d96a8ac904c268e3ccde29f107aabfef2d2e4b) | Adding a tag a note already has no longer re-saves the note. Sent as a patch; committed by the maintainer with me as author. | Merged (credited commit) |
| [AnkiConnect](https://github.com/FooSoft/anki-connect) [#420](https://github.com/FooSoft/anki-connect/pull/420) | Reading the review history of thousands of cards takes seconds again instead of minutes. | Merged |

<details>
<summary>In review</summary>

Pull requests still waiting for a maintainer. They move up into the tables above once merged.

| Project | What the fix does | Status |
|---|---|---|
| [Anki](https://github.com/ankitects/anki) [#5913](https://github.com/ankitects/anki/pull/5913) | Images copied from apps like Discord now paste as the real image instead of a broken link. | Open |
| [Anki](https://github.com/ankitects/anki) [#5957](https://github.com/ankitects/anki/pull/5957) | Regex searches keep their quotes when Anki tidies the search bar, so they no longer need re-typing. | Open |
| [Google Flutter](https://github.com/flutter/packages) [#13801](https://github.com/flutter/packages/pull/13801) | Google's Material date and time picker themes can now be copied with the app's own input decoration theme, which before did not compile. | Open |
| [Google Flutter](https://github.com/flutter/packages) [#13898](https://github.com/flutter/packages/pull/13898) | Flutter's date helpers keep a date in UTC when given one, instead of returning a local date that points at a different moment. | Open |
| [MIT App Inventor](https://github.com/mit-cml/appinventor-sources) [#4235](https://github.com/mit-cml/appinventor-sources/pull/4235) | Dictionary blocks now refuse list position 0 instead of returning, or overwriting, a hidden list marker. | Open |
| [MIT App Inventor](https://github.com/mit-cml/appinventor-sources) [#4273](https://github.com/mit-cml/appinventor-sources/pull/4273) | Charts that read a Google Sheet on Android now use the right column when the column letters go past Z (AA, AB and so on), instead of silently reading column A or B. | Open |
| [Babel](https://github.com/python-babel/babel) [#1498](https://github.com/python-babel/babel/pull/1498) | Negative numbers use each language's own minus sign (as in Finnish, Swedish, Hebrew and Arabic), and numbers written that way can be read back. | Open |
| [TextArena](https://github.com/TextArena/TextArena) [#221](https://github.com/TextArena/TextArena/pull/221) | The triangle peg-jumping game now allows only straight-line jumps, so it no longer accepts impossible moves or ends a game while a move is still left. | Open |
| [TextArena](https://github.com/TextArena/TextArena) [#218](https://github.com/TextArena/TextArena/pull/218) | The SpellingBee word game now gives players the full set of distinct letters it promises, favoring common letters, instead of as few as 4 of 7. | Open |
| [Harbor](https://github.com/harbor-framework/harbor) [#3751](https://github.com/harbor-framework/harbor/pull/3751) | The terminus-2 agent now says tmux is missing instead of "Error: None" in an offline task. | Open |
| [Mozilla moz-l10n](https://github.com/mozilla/moz-l10n) [#256](https://github.com/mozilla/moz-l10n/pull/256) | Mozilla's translation file library now reads a plural message the same way again after writing it out, instead of treating it as changed. | Open |
| [Mozilla moz.l10n](https://github.com/mozilla/moz-l10n) [#257](https://github.com/mozilla/moz-l10n/pull/257) | The JavaScript and Python parsers now read Xcode plural placeholders the same way. | Open |
| [Microsoft MakeCode](https://github.com/microsoft/pxt) [#11835](https://github.com/microsoft/pxt/pull/11835) | Help pages show the function name people type instead of an internal one. | Open |
| [Microsoft MakeCode](https://github.com/microsoft/pxt) [#11836](https://github.com/microsoft/pxt/pull/11836) | Times such as "3 months ago" use the right plural in each language. | Open |
| [MIT App Inventor](https://github.com/mit-cml/appinventor-sources) [#4342](https://github.com/mit-cml/appinventor-sources/pull/4342) | The check for repeated dictionary keys no longer crashes on variable keys or confuses two components. | Open |
| [Microsoft PyRIT](https://github.com/microsoft/PyRIT) [#5671](https://github.com/microsoft/PyRIT/pull/5671) | Phone photos stay upright when the AI safety testing toolkit edits them, instead of turning sideways. | Open |
| [Google LangExtract](https://github.com/google/langextract) [#725](https://github.com/google/langextract/pull/725) | A number such as 10.50 keeps its exact form, so it can be found again in the source document. | Open |
| [Google libphonenumber](https://github.com/google/libphonenumber) [#4139](https://github.com/google/libphonenumber/pull/4139) | Phone numbers typed with the wide plus sign of a Japanese or Chinese keyboard are now formatted as you type. | Open |
| [Microsoft TypeChat](https://github.com/microsoft/TypeChat) [#608](https://github.com/microsoft/TypeChat/pull/608) | The AI model is now told that a field is required when only a description or a limit was attached to it, instead of being told it can leave the field out. | Open |
| [Farama PettingZoo](https://github.com/Farama-Foundation/PettingZoo) [#1674](https://github.com/Farama-Foundation/PettingZoo/pull/1674) | Closing one game no longer stops the other open games from drawing. | Open |

</details>

#### Tools I've published

| Repo | What it does |
|---|---|
| [claude-code-guardrails](https://github.com/matthewalberto/claude-code-guardrails) | Claude Code hooks that stop an agent repeating a known mistake, each with a self-test |
| [agent-worktree-merge-drivers](https://github.com/matthewalberto/agent-worktree-merge-drivers) | Git merge drivers so parallel agents can append to the same logs and tables without conflicts |
| [eval-tasks](https://github.com/matthewalberto/eval-tasks) | Evaluation tasks for AI coding agents, built from real changes in my own repos |
| [agent-os-starter](https://github.com/matthewalberto/agent-os-starter) | A template for a Claude Code workspace where agents do recurring work and learn from corrections |
| [transcript-fetch](https://github.com/matthewalberto/transcript-fetch) | Timestamped transcripts from captions, with a local Whisper fallback |

Other tools: [media-prep](https://github.com/matthewalberto/media-prep), [a11y-gate](https://github.com/matthewalberto/a11y-gate), [claim-lint](https://github.com/matthewalberto/claim-lint), [email-auth-audit](https://github.com/matthewalberto/email-auth-audit), [windows-ocr-cli](https://github.com/matthewalberto/windows-ocr-cli).

**Stack:** Python, TypeScript and Node, Flutter and Dart, Rust (for FSRS), Firebase and Google Cloud, Cloudflare.

Most of my work is in private repos. Get in touch on [LinkedIn](https://www.linkedin.com/in/matthewalberto).
