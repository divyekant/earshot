# Changelog

This file lists the changes in each release of earshot.

The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). The version numbers follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). [docs/RELEASING.md](docs/RELEASING.md) gives the release procedure.

## [Unreleased]

### Fixed

- The hold key no longer freezes earshot after a change of the audio input device. A new device makes a new audio engine. If the microphone lock is stuck, the turn shows an error in place of a freeze (R-ON-4, R-FB-1).

## [0.7.0] - 2026-11-15

This release redraws earshot from one design: the window, the menu bar panel, the note on screen and the menu bar icon. The v0.6.0 look only changed the colors of the default Mac controls. Now each screen uses the same type, spacing, controls and states.

To update a Mac with Footnote:

1. Install the new earshot.
2. Run `plugins/footnote/scripts/install-footnote.sh`, so that Footnote writes its lists for the panel and its page.
3. Click "Look for new plugins" in the Plugins page, or run `earshot plugins reload`. The plugin.json of Footnote did not change, so an approved Footnote stays approved.

### Changed

- The window has five pages at the top (Activity, Settings, Apps, Plugins, System) and the page of each plugin. "Advanced" is gone. The names of people and channels are on the page of each app, and each app shows its own macOS icon. The System page shows the permissions, "Try a command" and the version. Speech recognition is optional on macOS 26 (R-FB-1, R-MT-2).
- The menu bar panel shows the state with the hold key, the notices that need you (microphone, Accessibility, a plugin that waits or stopped, the wake model download), the lists of a plugin, and each command in plain words ("Opened Notes", "Typed 14 words") with its time or day (R-FB-1).
- The note on screen is a pill for a result, a card for a question, and a card with items for a plugin answer (R-FB-1).
- The menu bar icon is the ear mark of the app, with sound bars while earshot hears and a mark when earshot needs you (R-FB-1).
- The type of the window, the panel and the note is Schibsted Grotesk and JetBrains Mono (SIL OFL 1.1), the same as the web site (R-FB-1).

### Added

- A plugin can write its lists as data (`pages/board.json`, docs/PLUGINS.md 5.5). earshot draws them with its own rows, in the panel and on the page of the plugin. Footnote writes its Today and open lists this way (R-PL-3).
- A plugin can be turned off in the Plugins page and keep its approval (`plugins-off.json`) (R-PL-4).
- `earshot snapshot <folder>` writes a picture of each screen and state, from a copy of the settings. It starts no microphone, no key monitor and no plugin (R-CT-4).

### Fixed

- Fixes found on the Mac before this release: the title bar no longer covers the page links of the window; the panel reads its notices and lists each time it opens; the shadow of the note no longer turns into a dark box (R-FB-1).

## [0.6.0] - 2026-11-15

This release gives the PA plugin the new name Footnote, and gives earshot a new look. A click on the menu bar icon opens a panel. The window has four text links in place of seven tabs, and shows the plugin pages. Footnote 0.4.0 keeps the text of web pages and finds their words with "where is".

To update a Mac that has the PA plugin:

1. Install the new earshot.
2. Run `plugins/footnote/scripts/install-footnote.sh`. The old PA install script is gone.
3. Click "Read again" in the Plugins page, or run `earshot plugins reload`. earshot moves the PA data to Footnote. Then turn on "Approved" for Footnote in the Plugins page: its plugin.json now lists settings, so earshot does not move the old approval.
4. macOS asks again for access to Reminders, Calendar, Mail and Notes, because the app ID changed. Allow each one.

### Added

- A plugin can list settings in plugin.json (key `settings`). earshot shows them as a form in the window and writes each change to the settings file of the plugin. Footnote lists its six alert / list / off rules: Settings… > Footnote > Settings. Footnote needs one new approval in the Plugins page (R-PL-4, R-FN-3).
- A plugin that writes `pages/index.html` in its data folder gets a link with its name in the window, and a part in the menu bar panel. Footnote shows its Today page there. Script is off in the page view (R-PL-3, R-FN-3).
- A click on the menu bar icon opens a panel: the listen state, Pause, the mode, the last commands in plain words, and the cloud state. Escape closes it. "Settings…" in the panel opens the window. A dictation shows as "Dictation · N words" (R-FB-1, R-MD-1).
- A plugin can name its old id in the manifest key `formerID`. earshot then moves the data folder and the approval to the new id (the approval only if the `settings` are the same), but only if the approved old manifest has the same contract, leads, context and network (docs/PLUGINS.md 2.1, R-PL-4).
- A plugin can ask for the text of the web page in front after a command (context key `pageText`). earshot shows "→ <plugin> · reads this page" for each read. It sends no text on a sign-in, code or payment page, and never the value of a one-line field (R-PL-2, R-PL-5).
- Footnote 0.4.0: "keep this" on a web page keeps the main text of the page, if earshot sends it. The note "Text kept · <title> · <n> words" comes after the first answer. "where is" finds words in kept pages. The list `kept pages` and a text copy of each page are local pages with no script (R-FN-9).
- Footnote: "main points" for a web page, off by default (setting `pagePoints`). In the sealed test it found 2 or more of 3 key sentences on 6 of 10 pages, below the pass mark of 8. With the setting off, the answer is "Main points work for kept files only." (R-FN-4).
- Footnote: the Today page counts the web pages kept with text and the web pages kept as a link only, for the last 7 days (R-FN-9).
- Footnote: "drop" for a kept web page deletes its text, its search numbers and its text copy at once (R-FN-9, R-FN-13).
- Footnote: `footnote --counts` prints the counts of use as one JSON line: numbers only, no text of the store (R-FN-1).

### Changed

- The window has a new look: white text on black, and four text links at the top (Settings, Activity, Plugins, Advanced) in place of seven tabs. Both Jev switches are in one Cloud group (R-MD-1).
- The PA plugin has the new name Footnote, also inside: plugin id `footnote`, folder `plugins/footnote/`, program `footnote` in `Footnote.app`, app ID `com.divyekant.earshot.footnote`, data folder `plugin-data/footnote/`, store `footnote.sqlite`, script `install-footnote.sh`, guide `docs/FOOTNOTE.md`, requirement IDs R-FN-n (were R-PA-n). Older lines of this file use the new name. earshot moves the old data folder and the approval by itself. macOS asks again for Reminders, Calendar, Mail and Notes, because the app ID changed (R-PL-4).
- Footnote gives free memory back to macOS after each mail read, notes read and command. Each message from earshot no longer leaves 16 KB in Footnote (R-FN-8).
- If a page that a plugin wrote, or a sign-in, code or payment page, is in front, no label of the page goes to Jev, and "Jev sees the screen" takes no picture (R-MD-1, D-10).

## [0.5.0] - 2026-11-12

This release adds the Footnote plugin, phases 1 to 3. Footnote captures reminders, to-dos and notes by voice, shows alerts, copies open items to the Reminders list "earshot", and writes local pages. It keeps files and folders and finds their text with "where is". It reads Notes, Mail and Calendar while those apps run, and never changes them. It reads and searches the text on this Mac. earshot also gets a command line and two plugin context keys.

### Added

- "open <target>" also opens a plugin target with a `message://` address: Mail shows that one mail. It sends nothing (R-PL-3).
- Footnote: notes. While the Notes app runs, Footnote reads your notes, and "where is" finds their words. It skips locked notes and "Recently Deleted". It never starts Notes and never changes a note (R-FN-4).
- Footnote: the mail read. While the Mail app runs, Footnote reads new inbox messages each 5 minutes, in small steps. It does not read while Mail is the front app. It never starts Mail and never changes a mail. A mail from a person in a "waiting for" item gives the flag `Arrived? · Sam Lee · Quote for the tiles`. A mail for a project gives `New in Kitchen? · mail · ...`. The first read makes 5 flags or fewer. If you reply in Mail, the flag goes away (R-FN-4, R-FN-5). Request flags ("Request · Sam Lee · Could you send ...") are a list line by default. Footnote finds about half of the requests. Do not use it as your only check of the inbox. In tests, version 2 (it checks who the mail is for and who writes) found 13 of 20 requests with 1 false flag on new made-up mail, and 23 of 53 with no false flag on the owner's research items. Set `rules.request` to `off` to stop them. "open flags" shows the open flags on a page, with a link to each mail. After 50 "keep" and "drop" answers, the flags learn from them (setting `flagsLearn`). After 3 dropped flags from one sender and no kept flag, Footnote makes no more flags from that sender (setting `flagsMuted`). The mail read now gets each message with one header event, so it is faster (R-FN-4, R-FN-5).
- Footnote: the calendar. Footnote reads the events of the next 14 days. "remind me before the dentist to bring the x-ray" links the reminder to the event, and the reminder shows 15 minutes before it. A rule also links open items and documents to an event, shown with "?". The setting `linkEvents` stops the links by a rule. The Today page counts the near-event alerts and the answers to them. 15 minutes before an event with links, an alert lists them (R-FN-4, R-FN-7).
- Footnote, phase 3 frame: the plugin version is 0.3.0, with the new leads "keep", "what is new" and "what new". "what is new" lists the open flags. "keep 2" makes a to-do from flag 2, with a link to the mail. "drop 2" drops it. "keep" with other words saves a note. New settings: `sources`, `nearEventMinutes`, `mail`, `notes`, `rules.request`, `flagsLearn` and `owner`. If a source goes off, Footnote deletes what it kept from it (R-FN-4, R-FN-5).
- Footnote: the search model runs in a separate worker process. When the worker stops, its memory goes back to the Mac. If the worker fails, Footnote still answers each command (R-FN-8).
- Footnote: project proposals are on by default. A new rule proposes a project only if the nearest records and the keyword results agree. The setting `proposeByName` (off by default) also proposes a project whose name is in the capture. "main points" gives points to sentences with an amount, a date, a request or a result (R-FN-4).
- Footnote: `footnote.log` has the line `index-done texts=N ms=M` at the end of each run of index jobs, so that a speed test can see when the background index ends (R-FN-8).
- Footnote: "keep this folder" keeps a folder and reads its files. Footnote watches the folder, reads new files and shows them as new arrivals (R-FN-3, R-FN-4).
- Footnote: "main points of this" shows 5 sentences of a kept document that give its main points. Footnote selects the sentences. It writes no new words (R-FN-4).
- Footnote: after "new project kitchen", the next captures go to Kitchen for 5 minutes. A capture like an open item gets a second note: "To-do · like one that you have: order the paint". Project proposals with a "?" are available with the setting `proposeProject`, off by default (R-FN-4).
- Footnote: "where is" finds the text of kept files, also in other words. The install script downloads a search model (EmbeddingGemma-300M, about 334 MB) with a SHA-256 check. The model loads at the first search and unloads after 5 minutes with no use. "open search" shows the full results (R-FN-4, R-FN-8).
- Two plugin context keys: `document` (the file path of the front document) and `selection` (the selected text, up to 2,000 characters). A plugin gets them only if its manifest names them, never on a sign-in, code or payment page. The Plugins tab says that `selection` gives the plugin your selected text (R-PL-2).
- The Footnote plugin, phase 1 start: a separate program in `plugins/footnote/` with its plugin file, its store and the script `install-footnote.sh`. Each command answers "Not built yet" for now. At its first start, Footnote asks macOS for access to Reminders and shows the result (R-FN-1, R-FN-2, R-PL-1).
- "open <target>" opens a target that a plugin gave, for example "open today". An app name wins. earshot opens only a web address, a document or a folder, never a program or a script (R-PL-3, R-PL-4).
- The Footnote plugin can capture and list. Say "remind me ...", "todo ...", "note ...", "keep this" or "new project ...". Footnote reads the time with fixed rules and shows it in the note. Say "what is due", "what about <project>" or "where is <words>" for a list, and "done 2", "snooze 2 to tomorrow", "drop that" or "move 2 to <project>" for a change. If Footnote is not sure of a time, it saves the words with no time (R-FN-4, R-FN-6).
- The Footnote plugin shows an alert at the time of a reminder, one more time after 10 minutes, and a morning list at 09:00. It shows 3 alerts or fewer in one hour, and none in quiet hours (22:00 to 08:00). "quiet for 2 hours" stops the alerts. Each rule has a setting in `settings.json` in the Footnote data folder: alert, list or off (R-FN-7).
- The Footnote plugin writes local pages: today, all open items, and one page for each project. It sends these pages to earshot as targets (R-FN-3).
- The Footnote plugin copies each open to-do and reminder to the Reminders list "earshot", so that you see them on your iPhone. A tick, a change, a delete or a new reminder in that list goes back to Footnote (R-FN-2, R-FN-3).
- `docs/FOOTNOTE.md` tells how to install and use the Footnote plugin. Say "open today" or "open <project>" to open a Footnote page (R-FN-3).
- The Footnote plugin, phase 2 start: "keep this" with a file in front keeps the file and reads its text on this Mac (PDF, text, Markdown, RTF, Word, HTML) into `index.sqlite`. "note this" saves the selected text. "what projects" lists the open projects, and "finish project <name>" closes one. If you drop a document, Footnote deletes its text at once. The plugin file changes, so approve Footnote again (R-FN-3, R-FN-9).
- A command line in the app program: `earshot settings set <name> <value>`, `earshot plugins restart <id>`, `earshot run <words>`, `earshot status`. The running app uses a change at once. The command line cannot approve a plugin. `docs/CONTROL.md` gives the commands (R-CT-1 to R-CT-4).


### Fixed

- The context key `document` now gives the folder of a Finder window. Before, it gave nothing, and "keep this folder" said "No folder here" (R-PL-2, R-FN-3).
- "Read again" in the Plugins tab now starts a new build of a plugin program. Before, only a new approval or a restart of earshot did (R-PL-1).
- The Footnote plugin reads a changed `settings.json` in about 1 s. Before, it waited for the next check, up to 60 s (R-FN-7).
- The Footnote plugin stopped on a capture with "#" and a number above 31, for example "#43". Now Footnote reads "#43" as words, not as a day (R-FN-6).

## [0.4.0] - 2026-11-11

This release adds answers to a "not sure" note, with memory of your choices and of misheard names, spoken keys and "undo that", a menu bar state icon with pause, a turn recorder with no audio, a weekly report script, and experimental plugins. The microphone is open only while you hold the key in hold mode. "Slack <name>" works again, WhatsApp chats open, and room sound no longer matches the wake phrase.

### Added

- A "Listening" note stays on screen for the whole turn, from the start (or the wake) to the end. It shows for a wake, a hold-key turn and the text after "type", not for other follow-up turns (other sounds open many of them). In always-on mode, it has a level bar (R-FB-1).
- A "not sure" note now shows up to two choices and stays on screen for 10 s. Say "yes" or "the first one", "the second one", or "no". In always-on mode, only your checked voice can answer. An answer never sends, unless you used the hold key for the command and for the answer (R-FB-1, R-NV-5, D-12).
- In always-on mode, earshot keeps the numbers of each turn and each rejected wake for 7 days: sound levels, scores, the turn checks, the wake frames of the spotter, and the words as the activity log has them. No audio, and earshot cannot play the wake frames back. Tests can run the wake and end-of-turn rules again on them. A switch in Manage > General turns it off and deletes them (R-ON-1, R-ON-3, R-MD-1, D-11).
- The menu bar icon shows what earshot does: it waits (ear), it listens to a command (filled ear), the follow-up window is open (ear with sound waves), it waits for text to type (text cursor), or it is paused (pause sign). The first menu line says the same in words (R-ON-2, R-FB-1).
- In always-on mode, a wake turn that got the start sound and then failed the voice check of the turn now gets a soft "Pop" and a short note. Its words stay in memory for 20 s, never on disk. One hold-key press with no words types them into the focused field. It never sends (R-ON-3, R-FB-1, R-NV-5).
- The menu has "Pause for 1 hour" and a mode switch (hold key or always on). While paused, no input runs and the microphone closes. The pause ends after 1 hour, with "Resume listening", or when earshot starts again (R-ON-4, R-MD-1).
- A weekly report script, `app/scripts/weekly-report.py`. It reads the activity log and prints the success rate for each command type, wakes and rejects for each hour, dropped turns, turns with no words for each mode, and the time with the end wait. It prints no message text (R-MD-1, gap item 1).
- Spoken keys: "backspace three times", "new line", "press tab", "escape", "left arrow twice". earshot never presses Return in a message box: say "send" to send (I-34, D-13, R-NV-5).
- "undo that" removes the last text that earshot typed, in the same app only (I-34, D-13).
- Plugins, experimental. A plugin is a separate program on the Mac. A command that starts with its lead words, for example "remind me to …", goes to the plugin as text. The plugin answers with a note on screen. You approve each plugin in the new Plugins tab. A plugin never gets audio, never acts in an app, and never gets the permissions of earshot. `docs/PLUGINS.md` gives the contract (R-PL-1 to R-PL-5, D-14).
- earshot remembers your answer to a "not sure" note. The next time the same targets tie, for example the same name in two chat apps, it opens your last choice and does not ask again. The answers are in `habits.json` in the earshot folder, with no message text (R-FB-1, R-NV-5).
- earshot learns misheard names from your answer to a "not sure" note. If speech wrote "chart" and you chose the button "Chat", the next "click chart" in the same app clicks "Chat" with no note. It uses the pair only if the label is on the screen, in the names or in the app table at that time. The pairs are in `heard.json` in the earshot folder, with no message text. A correction never sends and never presses a risky button (R-FB-1, R-NV-5, I-15).


### Changed

- Only the newest question waits for an answer. A new question (a bare "type", a stopped chain, a "not sure" note, or the words of a dropped wake turn) replaces the older one, the same as the note on screen. Before, an older wait could take the next turn (R-FB-1, gap item 13).
- The README status and `docs/DESIGN.md` (the router in section 3.4, the new talk state in section 3.9, and the phase status in section 5) describe the app as it is now (gap item 13).
- The activity log keeps no typed text. For a "type …" command, the message of a chat command and hold-key dictation, it keeps the command words and a word count. The note on screen still shows the text. The log keeps 30 days, and the Activity tab reads only the end of the file (R-MD-1, gap item 11).
- The Activity tab shows the time from the end of speech to the end of the command. Before, it showed the audio length for most turns. The summary line counts only turns with words. It gives the other records (rejected wakes, near misses, turns with no words) as one count (R-SP-1, R-FB-1).
- In hold mode, the microphone is open only while you hold the key. The macOS microphone indicator is off between commands. The start sound now plays when the microphone is live: speak after it. There is no 450 ms preroll in hold mode. Always-on mode keeps the microphone open (R-ON-4, R-MD-1).
- In always-on mode, a follow-up turn with no command word shows no note and plays no sound, and the follow-up window does not open again after it. The log keeps the record (R-ON-2, R-FB-1).
- In hold mode, earshot closes the microphone after 2 minutes with no command, so the macOS microphone indicator goes off. The next hold-key press opens it again. That one command has no 450 ms preroll, so speak after the start sound. Always-on mode keeps the microphone open (R-ON-4, R-MD-1).

### Fixed

- In always-on mode, a dictation now ends at a pause of 1.2 s. Before, a click or a breath in the pause, or an unsure turn model, kept it open up to the 60 s limit, so the text came late (R-ON-1, E7).
- After the wake phrase, the echo of the start sound no longer ends the turn before the command (R-ON-1, E7).
- In always-on mode, room sound no longer matches the wake phrase every 4 to 6 s. A match now needs each 200 ms part of the phrase to fit, not only the mean. The log counts the stopped matches (R-ON-1, D-11, E7).
- "Slack <name>" opens the chat again. Slack now lists "Search for: <name>" rows in Command-K, and earshot pressed Return on a search. earshot now skips search rows, and stops if a search row is above the chat. WhatsApp chats open too: earshot clicks the new-chat field and presses the result row when Return does not open it. Measured: Slack 437 ms, Messages 682 ms, WhatsApp 1,475 ms to the focused box (R-NV-2, R-NV-6, R-SP-1, E9).


## [0.3.0] - 2026-11-03

This release adds several commands in one sentence, a small on-Mac turn model for always-on mode, one voice profile for each microphone, a new ear icon, and a project web page. The voice check now uses the whole turn, and the voice print learns from good wake turns. Many always-on fixes stop the loss of long dictation and of follow-up turns.

### Added

- A project web page in `site/`, for earshot.divyekant.com. It is a static page with a demo film, example clips and the measured results. It makes no third-party requests (I-36).
- In always-on mode, a small turn model (Smart Turn v3.2, about 17 MB, one download) listens at the first pause. If it hears that you finished, the turn ends after 300 ms of quiet. If it hears a pause in a sentence, the turn waits up to 2 s (3 s for dictation). No audio leaves the Mac. If the model is not available, the pause rule works as before (R-ON-1, R-MD-1, I-2).
- Several commands in one sentence, for example "click on Projects, click on New, type hello and send". earshot runs the steps in order and reads the screen again before each step. Each step has its own safety checks. If a step fails or earshot is not sure, earshot stops and asks: say "go on", "stop", or the step again within 10 s. At most 10 steps. In always-on mode, a chain never sends (I-28, R-NV-5, R-SP-2, D-12).

### Changed

- The app icon and the logo are now an ear, white on near-black, the same as the menu bar icon and the web site. The window header and the window controls use the same colors.
- In always-on mode, your voice print now learns how you talk, not only the wake phrase. Each wake turn that passes the voice check well adds its voice to the print of that microphone (up to 10 turns, no audio). So follow-up turns without the phrase pass more often. A new teach step starts again from your 5 phrases (R-ON-3, D-11).
- In always-on mode, the voice of your whole turn now decides, not the wake phrase alone. A longer turn gives a surer score: the limit is 0.35 up to 1 s of speech, and goes up to 0.42 at 2 s. The phrase must still score 0.35 to start a turn. A turn that fails the check is dropped with no note (R-ON-3, R-ON-5, D-11, D-12).
- earshot now keeps one voice profile for each microphone (up to 4). Teach earshot your voice one time on each microphone. When you change the default microphone, always-on uses the profile of that microphone. Your old profile stays (R-ON-3).
- In always-on mode, earshot no longer shows "not sure it was your voice" or plays the failed sound when the voice check drops a wake phrase or a follow-up turn. Other voices, a TV and room sounds set them off too often. The activity log keeps the voice score of each dropped turn (R-ON-3, R-FB-1).


### Fixed

- In always-on mode, earshot no longer drops the next part of your dictation after it typed the first part. A follow-up turn with 1 s of speech or more now also passes if its voice is near the voice of your last turn that passed (score 0.45 or more). "send" alone still needs the full voice check (R-ON-3, R-NV-4, D-11, D-12).
- In always-on mode, the wake phrase said up to about 3 s into a follow-up turn now starts a wake turn (was about 2 s). The voice check of that turn starts at the phrase, so sound before it does not count (R-ON-1, R-ON-3, D-11).
- In always-on mode, a pause after the wake phrase no longer loses the command, and a sentence end no longer cuts dictated text in two. The turn model now waits for words after the phrase, and it never ends a dictation turn early. The log says why a sentence did not go on with the last typing (R-ON-1, I-2).
- A result sound no longer starts a follow-up turn in always-on mode: the follow-up window opens when the sound ends, and the detector ignores earshot's own sounds. When earshot waits for your words (after "type", or after a typing), it plays no result sound, so you can go on talking at once (R-ON-1, R-FB-1).
- In always-on mode, a soft end of a word, or speech from a quieter microphone, no longer counts as the pause that ends your turn. A dictated text longer than 15 s is no longer lost: it ends at 60 s with its words (R-ON-1, I-2, I-26).
- With the hold key, earshot keeps more audio at both edges: 450 ms before the key press (was 250 ms) and 200 ms after the release (was 100 ms). So a first or last word said on the key edge is not lost. In always-on mode, the end of a turn no longer waits for more audio, which saves 100 ms (R-SP-1, R-ON-1, I-1).
- "Here at least …" (the wake phrase heard wrong), "I want to …" and "go ahead and …" at the start of a command no longer stop the command (I-29).
- A browser tab title no longer holds its "Memory usage - N MB" note, so "click on x.com" matches the tab name. One common word, such as "all", no longer matches a channel name such as "all-team" by its first part (I-28, R-MT-1).


## [0.2.0] - 2026-11-03

This release adds the wake phrase and owner voice check for always-on mode, dictation into the focused field, "type" then the text, and "send" said alone after earshot types a message. It also adds sound cues for listen and result. With Parakeet, earshot uses about 700 MB less memory.

### Added

- A short system sound when earshot starts to listen (hold key down, or the wake phrase), and one for each result: done, sent, or failed (not sure, blocked). Turn them off with "Play sounds" in Manage > General. A follow-up turn that earshot drops because it is not sure of your voice now shows a note (R-FB-1).
- Pauses while you dictate: after "type", or after earshot typed in always-on mode, a pause of up to 1.2 s no longer ends your sentence. A sentence that starts within 3 s after earshot typed goes on with the text (R-NV-4, R-ON-1).
- In always-on mode, "send" said alone, in your voice, within 5 s after earshot typed a message, now sends it. Anything else still needs the hold key to send. "Type X and send" never types the word "send": with the hold key, it types and sends; in always-on mode, it types only (R-ON-5, R-NV-5, D-12).
- earshot runs on Intel Macs and on macOS 14 and 15. On these Macs, it uses Apple on-device dictation for speech. No audio leaves the Mac (R-MD-1).
- "Jev sees the screen" now works in the app: an unsure hold-key click that was not blocked can ask Jev with one picture of the front window. It is off by default (R-MD-1, R-NV-5, D-10).
- With the hold key, words with no command word go into the focused text field, for example "Hi, this is a test" after "click the message box". Never into a password field, never on a sign-in, code or payment page, never in always-on mode, and never with Return (R-NV-4, R-NV-5, R-ON-5).
- Say "type", then the text: after a bare "type", the next sentence within 5 s goes into the focused text field, also in always-on mode. A command word in that sentence runs as a command. Never with Return (R-NV-4, R-NV-5, R-ON-5).
- Always-on mode starts on a wake phrase (default "hey jarvis") and checks the owner's voice. Teach earshot your voice with 5 phrases in Manage > General. The models download one time (about 18 MB). No audio leaves the Mac (R-ON-1, R-ON-2, R-ON-3, R-MD-1, D-11).

### Changed

- Always-on mode no longer acts on speech with no wake phrase. The "for me?" text gate is removed (R-ON-1, R-ON-2, D-11).
- The default voice threshold is 0.35, from the live trial. A follow-up turn in another voice is logged with its voice score and no text (R-ON-3, D-11).
- Always-on mode finds the wake phrase by its sound, from the 5 phrases that you say when you teach earshot your voice. Any phrase, name or language works. The log shows the match score of each wake. If you taught earshot before this change, teach it again. Until then, the old spotter listens (R-ON-1, R-ON-3, R-MD-1, D-11).

### Fixed

- After "type", a command word later in the dictated text (for example an app name) is typed as text. Only a first sentence that starts with a command runs as a command (R-NV-4).
- After "type" or after typing, a long sentence that starts within the 5 s window now counts, even if it ends later. Before, a 10 s sentence after "type" was not typed (R-NV-4, R-ON-5, D-12).
- "Yeah, actually let's send" now sends like "send", and "Here, let's open Slack" opens Slack by the rules. The router drops more spoken fillers at the start of a command ("actually", "just", "right", and "here" as the first word) (R-NV-5, R-SP-2).
- With the Parakeet engine, earshot uses about 700 MB less memory. transcribe.cpp 0.4.1 maps the model file instead of a copy in app memory, so macOS can drop the pages under pressure, and Hex and earshot share them (R-MD-3, E2).
- "Type <text> and send" no longer types the words "and send". The router removes a trailing send phrase from the text and tells the app with `sendAfter`. Only an explicit send can press Send (R-NV-5).
- A bare command word such as "type" or "open" no longer presses a menu item that sounds like it. A bare "type" now tells the app that the next turn is the text. "Yeah, let's open the Slack" now opens Slack by the rules (R-NV-5, R-SP-2).
- "Type X" with no box name and no focus types into the message box, not into a search field. "Search for X" still uses the search field. "Click refresh" finds the "Reload" button through a small table of UI word pairs. A pair match is never an exact match, so it never presses a risky label (R-SP-1, R-NV-5).
- If earshot's own Manage window is in front, a voice command now acts on the app that was in front before it. earshot never acts on its own window by voice (R-NV-5).
- "Type X" with no box name now types into the focused text field. "Focus on <box>" clicks the box. "Type X into <box>", "in <box> type X" and "click <box> and type X" type into that box, if the box words match a text field on the screen. A command in a later sentence now works when the first sentence has no command word. Typing never presses Return (R-SP-1, R-NV-5).
- A tab or window title with a word such as "transfer" no longer blocks a switch to that tab. Bookmarks and History menu items are no longer click targets (R-NV-5, R-MT-1).
- A change in the Manage window to the wake phrase, the mode, the hold key or the speech engine now works at once. Before, it worked only after the next restart of earshot (R-ON-1, R-ON-4).
- Always-on mode removes the wake phrase also when speech to text writes it as other words, for example "Here, at least" for "hey atlas". Before, the command failed (R-ON-1, D-11).
- Always-on mode removes the wake phrase by its audio time with Apple speech, so a misheard form such as "Yeah, let's" for "hey atlas" no longer reaches the router. If you say the phrase again in the 5 s after a command, earshot now hears it. Apple speech gets the phrase as a hint. The log counts near misses of the phrase, with no audio and no text (R-ON-1, R-ON-3, R-MD-1, D-11).
- The wake phrase spotter no longer loses a phrase that falls on its reset point. The spotter cleared its state every 1.5 s, also in the middle of a phrase. Now the reset waits up to 1 s while the phrase is open (R-ON-1, D-11).

## [0.1.0] - 2026-11-02

The first public release. earshot is early software. Expect bugs and changes to the settings format.

### Added

- Menu bar app with a management window, an Activity tab and a feedback note (R-ON-4, R-FB-1, R-MT-2).
- Speech on the Mac: Apple speech and Parakeet through transcribe.cpp. No audio leaves the Mac (R-SP-1, R-MD-1).
- Hold-key input and an always-on mode with a gate that ignores speech that is not for earshot (R-ON-1, R-ON-2, R-ON-4, R-ON-5).
- Command router with fixed verbs and targets read from the apps, not a script for each app (R-SP-2, R-MT-1, R-MT-2).
- Discovery of apps, sidebar names, search results and menu items through macOS accessibility.
- Actions: open an app, open a chat, focus the message box, type dictated text, click a named control, use window controls and menu items.
- "Show numbers", then "click N", for clickable items on the screen.
- Open a web address by voice (R-NV-7).
- Names matched by sound, so that a misheard name still finds the correct chat (R-NV-2, R-CL-1).
- Jev as an optional tier 2 of the router: off by default, text only, 1 s budget (R-MD-1, D-9).
- Optional click fallback: if a click finds no target, earshot can send one picture of the front window to Jev and click the item that Jev picks. It is off by default and a separate setting (R-MD-1, D-10).
- Open-source documents: license (MIT), contribution guide, code of conduct, security policy, third-party notices.

### Security

- earshot never presses Send, or does another action that cannot be undone, without an explicit command (R-NV-5, R-ON-5).

[Unreleased]: https://github.com/divyekant/earshot/compare/v0.7.0...develop
[0.7.0]: https://github.com/divyekant/earshot/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/divyekant/earshot/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/divyekant/earshot/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/divyekant/earshot/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/divyekant/earshot/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/divyekant/earshot/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/divyekant/earshot/releases/tag/v0.1.0
