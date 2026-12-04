### Matthew Alberto

Software engineer and legal engineer from Sydney, Australia. I build agents that run on their own and do real work, and the guardrails that keep them safe. Co-founder of [Legaseek](https://legaseek.ai), legal AI for donor-restricted gifts and endowments at US colleges and universities.

- **Now:** almost everything I build, I build with Claude Code. My private agent workspace has more than 4,500 commits co-authored with Claude Code since May 2026: scheduled headless agents, 100+ reusable skills, git-tracked memory and hooks that block repeat mistakes.
- **Before:** founding software engineering team at Fluent Forever ($0 to $2.5M ARR, Series A), and 15 years engineering the software systems Australian charities and foundations use to receive and receipt gifts online.
- **Law:** Master of Laws, UCL Faculty of Laws. I build the software legal and finance teams use.
- **Stack:** Python, TypeScript, React, Node, Astro, Tailwind, Flutter and Dart, and Rust (upstream contributions to Anki and FSRS).
- **Cloud:** Google Cloud and Firebase (Firestore, Cloud Functions, BigQuery, Secret Manager), Cloudflare (Workers, Pages).

#### Public tools

| Repo | What it does |
|---|---|
| [eval-tasks](https://github.com/matthewalberto/eval-tasks) | Evaluation tasks for AI coding agents in the Harbor format, built from real changes, with graders that check behaviour and score shortcuts 0 |
| [claude-code-guardrails](https://github.com/matthewalberto/claude-code-guardrails) | Claude Code hooks that stop an agent repeating a known mistake, each with a self-test |
| [agent-worktree-merge-drivers](https://github.com/matthewalberto/agent-worktree-merge-drivers) | Git merge drivers so parallel agents can append to the same logs and tables without conflicts |
| [agent-os-starter](https://github.com/matthewalberto/agent-os-starter) | A template for organising a Claude Code workspace: pointer files, one-fact memory, skills, closed loops |
| [claim-lint](https://github.com/matthewalberto/claim-lint) | Stops a retracted claim reaching a website, post or grant application again |
| [a11y-gate](https://github.com/matthewalberto/a11y-gate) | WCAG 2.2 checks that fail a release on any violation |
| [email-auth-audit](https://github.com/matthewalberto/email-auth-audit) | SPF, DKIM and DMARC checks for offices that send donor or student email |
| [windows-ocr-cli](https://github.com/matthewalberto/windows-ocr-cli) | OCR for scanned PDFs on Windows, with nothing uploaded |
| [media-prep](https://github.com/matthewalberto/media-prep) | Normalise audio and fit videos under upload limits |
| [transcript-fetch](https://github.com/matthewalberto/transcript-fetch) | Transcripts from captions, with a local Whisper fallback |

#### Open-source contributions

Small, tested fixes to open-source tools for learning, games, languages and AI evaluation.

##### Learning and memory
Spaced repetition and flashcards: the scheduling science behind review apps.

<table>
<tr><th>PR</th><th>What the fix does</th><th>Status</th></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/open-spaced-repetition/fsrs-rs">FSRS scheduler</a></b> · Rust · The spaced-repetition algorithm behind Anki's review scheduling, with its optimizer and simulator</td></tr>
<tr><td><a href="https://github.com/open-spaced-repetition/fsrs-rs/pull/489">#489</a></td><td>The scheduler's simulator no longer badly underestimates how long reviews take for people with very large review histories.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/open-spaced-repetition/fsrs-rs/pull/482">#482</a></td><td>Upgrades the spaced-repetition scheduler's random number libraries and checks that its seeded simulations and training still give the same results.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/open-spaced-repetition/fsrs-rs/pull/493">#493</a></td><td>The review simulator no longer counts cramming in a filtered deck as real learning, and no longer crashes on a review with no rating.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/open-spaced-repetition/fsrs-rs/pull/496">#496</a></td><td>The review simulator now counts Anki's Grade Now answers when it learns how you answer cards, instead of ignoring them.</td><td>Open</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/open-spaced-repetition/py-fsrs">py-fsrs</a></b> · Python · The FSRS scheduling algorithm as a Python package</td></tr>
<tr><td><a href="https://github.com/open-spaced-repetition/py-fsrs/pull/159">#159</a></td><td>Randomly spread review intervals now always stay inside their intended range of days.</td><td>Merged 2026</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/ankitects/anki">Anki</a></b> · Rust, Python, TypeScript · The popular spaced-repetition flashcard app</td></tr>
<tr><td><a href="https://github.com/ankitects/anki/pull/5913">#5913</a></td><td>Images copied from apps like Discord now paste as the real image instead of a broken link.</td><td>Open</td></tr>
<tr><td><a href="https://github.com/ankitects/anki/pull/5957">#5957</a></td><td>Regex searches keep their quotes when Anki tidies the search bar, so they no longer need re-typing.</td><td>Open</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/FooSoft/anki-connect">AnkiConnect</a></b> · Python · An Anki add-on that lets other programs create and edit flashcards</td></tr>
<tr><td><a href="https://git.sr.ht/~foosoft/anki-connect/commit/6164dd7">6164dd7</a></td><td>Adding a field whose name differs from an existing one only by capital letters now gives a clear error, instead of quietly creating a broken "name+" field.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/FooSoft/anki-connect/commit/f0d96a8a">f0d96a8</a></td><td>Adding a tag a note already has no longer re-saves the note, so it is not queued for sync or added to the undo history for nothing.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/FooSoft/anki-connect/pull/416">#416</a></td><td>Removing or replacing a tag that contains a space now works the same way adding one does, instead of silently doing nothing.</td><td>Open</td></tr>
</table>

##### Games and kids' coding
Game engines and block-coding tools that children learn with.

<table>
<tr><th>PR</th><th>What the fix does</th><th>Status</th></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/flame-engine/flame">Flame Game Engine</a></b> · Dart · A game engine for Flutter</td></tr>
<tr><td><a href="https://github.com/flame-engine/flame/pull/4241">#4241</a></td><td>A game timer set to tick a fixed number of times now really starts again when restarted, instead of staying finished.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/flame-engine/flame/pull/4214">#4214</a></td><td>Text boxes in the Flutter game engine can now limit how many lines they show, with the box size and typing effect following the limit.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/flame-engine/flame/pull/4230">#4230</a></td><td>Combining two text styles now keeps everything the second one leaves unset, instead of resetting it to the defaults.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/flame-engine/flame/pull/4256">#4256</a></td><td>Background music stays stopped when a game stops it while the track is still loading, instead of starting anyway.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/flame-engine/flame/pull/4261">#4261</a></td><td>A music track that finishes loading late no longer replaces the newer track</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/flame-engine/flame/pull/4307">#4307</a></td><td>Background music now stays silent when a game is paused, or the app goes to the background, while the track is still loading.</td><td>Open</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/flutter/packages">Google Flutter packages</a></b> · Dart · Official add-on packages for Google's Flutter app toolkit</td></tr>
<tr><td><a href="https://github.com/flutter/packages/pull/13801">#13801</a></td><td>Google's Material date and time picker themes can now be copied with the app's own input decoration theme, which before did not compile.</td><td>Open</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/mit-cml/appinventor-sources">MIT App Inventor</a></b> · Java, JavaScript · Block-based app builder that teaches children to make Android apps</td></tr>
<tr><td><a href="https://github.com/mit-cml/appinventor-sources/pull/4247">#4247</a></td><td>The number block with a binary, octal or hex choice no longer turns a negative number or a fraction into broken code when its base is changed.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/mit-cml/appinventor-sources/pull/4235">#4235</a></td><td>Dictionary blocks now refuse list position 0 instead of returning, or overwriting, a hidden list marker.</td><td>Open</td></tr>
<tr><td><a href="https://github.com/mit-cml/appinventor-sources/pull/4273">#4273</a></td><td>Charts that read a Google Sheet on Android now use the right column when the column letters go past Z (AA, AB and so on), instead of silently reading column A or B.</td><td>Open</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/RaspberryPiFoundation/blockly">Raspberry Pi Foundation Blockly</a></b> · TypeScript · The visual block-coding editor used inside many kids' coding tools</td></tr>
<tr><td><a href="https://github.com/RaspberryPiFoundation/blockly/pull/10706">#10706</a></td><td>Dropdown options that share a first word are now shortened the same way whichever option comes first.</td><td>Merged 2026</td></tr>
<tr><td><a href="https://github.com/RaspberryPiFoundation/blockly/pull/10682">#10682</a></td><td>Duplicating a block nested inside another now places the copy beside it, instead of pushing the original stack away.</td><td>Merged 2026</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/learningequality/kolibri">Learning Equality Kolibri</a></b> · Python, Vue (JavaScript) · Offline learning platform for schools and communities with little internet</td></tr>
<tr><td><a href="https://github.com/learningequality/kolibri/pull/15894">#15894</a></td><td>A teacher's notifications page now rejects an invalid result limit with a clear error instead of crashing the server.</td><td>Merged 2026</td></tr>
</table>

##### Languages
Formatting numbers, dates and text correctly in every language.

<table>
<tr><th>PR</th><th>What the fix does</th><th>Status</th></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/python-babel/babel">Babel</a></b> · Python · Python's library for formatting numbers, dates and text for each language</td></tr>
<tr><td><a href="https://github.com/python-babel/babel/pull/1498">#1498</a></td><td>Negative numbers use each language's own minus sign (as in Finnish, Swedish, Hebrew and Arabic), and numbers written that way can be read back.</td><td>Open</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/google/budoux">Google BudouX</a></b> · Python, TypeScript · Line breaking for Chinese, Japanese and Thai text</td></tr>
<tr><td><a href="https://github.com/google/budoux/pull/1565">#1565</a></td><td>Google's line breaker for Chinese, Japanese and Thai no longer splits a character from its accent mark or breaks an emoji in two.</td><td>Merged 2026</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/mozilla/pontoon">Mozilla Pontoon</a></b> · Python, JavaScript · Mozilla's platform for translating its products</td></tr>
<tr><td><a href="https://github.com/mozilla/pontoon/pull/4691">#4691</a></td><td>Mozilla's translation platform now publishes the correct type for every field in its API description, instead of calling counts, flags and lists text.</td><td>Merged 2026</td></tr>
</table>

##### AI evaluation
Environments and harnesses for testing AI agents.

<table>
<tr><th>PR</th><th>What the fix does</th><th>Status</th></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/TextArena/TextArena">TextArena</a></b> · Python · Text-based games for testing and training language models</td></tr>
<tr><td><a href="https://github.com/TextArena/TextArena/pull/221">#221</a></td><td>The triangle peg-jumping game now allows only straight-line jumps, so it no longer accepts impossible moves or ends a game while a move is still left.</td><td>Open</td></tr>
<tr><td><a href="https://github.com/TextArena/TextArena/pull/218">#218</a></td><td>The SpellingBee word game now gives players the full set of distinct letters it promises, favouring common letters, instead of as few as 4 of 7.</td><td>Open</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/Farama-Foundation/Minigrid">Farama Minigrid</a></b> · Python · Grid-world environments for reinforcement learning research</td></tr>
<tr><td><a href="https://github.com/Farama-Foundation/Minigrid/pull/562">#562</a></td><td>The grid-world environments now give a state the same hash after the agent walks away and back, so state counting for exploration no longer sees one state as two.</td><td>Merged 2026</td></tr>
<tr><td colspan="3" align="center" bgcolor="#eaeef2"><b><a href="https://github.com/harbor-framework/harbor">Harbor</a></b> · Python, TypeScript · Framework for evaluating and improving AI agents</td></tr>
<tr><td><a href="https://github.com/harbor-framework/harbor/pull/3751">#3751</a></td><td>The terminus-2 agent now says tmux is missing instead of "Error: None" in an offline task. Found while running my own eval task; issue <a href="https://github.com/harbor-framework/harbor/issues/3750">#3750</a></td><td>Open</td></tr>
</table>

Most of my work is in private repos; I'm happy to walk through it on a call.

Need a tool like these for your team or institution? Get in touch on [LinkedIn](https://www.linkedin.com/in/matthewalberto) or at [matthewalberto.com](https://matthewalberto.com).
