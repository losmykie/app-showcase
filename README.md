<sub>BUILT WITH CLAUDE CODE · NOV 22 – DEC 10, 2026</sub>

# Four native Apple apps in nineteen days

A T9 keyboard with predictive text, a web browser for iPhone and Mac, an Obsidian-style notes app that syncs through git, and an AI assistant that writes your text replies. One person decided what to build and tested it on real devices. [Claude Code](https://claude.com/claude-code) wrote the code and the tests.

| **41,000** | **297** | **5** | **6** |
|:---:|:---:|:---:|:---:|
| lines of Swift | automated tests | apps on iPhone, iPad and Mac | extensions: widgets, share sheets, keyboards |

**Jump to:** [NineKeys](#ninekeys) · [Hoyvin](#hoyvin) · [gitNotes](#gitnotes) · [tapMsg](#tapmsg) · [What these apps show](#what-these-apps-show) · [How the work gets done](#how-the-work-gets-done) · [Nineteen days](#nineteen-days)

---

## NineKeys

**iPhone**

*A T9 keyboard for the iPhone: nine big number keys, and predictions good enough that you press each key once per letter.*

<p align="center">
  <img src="images/ninekeys-typing.jpg" width="220" alt="NineKeys typing Are you free for dinner tonight, with tonight predicted from one press per letter">
  &nbsp;
  <img src="images/ninekeys-popup.jpg" width="220" alt="Holding the 1 key opens a row of punctuation with the question mark highlighted">
  &nbsp;
  <img src="images/ninekeys-onehanded.jpg" width="220" alt="NineKeys in dark mode with the keys moved towards the right thumb">
  <br>
  <sub>A whole sentence at one press per letter, the hold-and-slide popup, and one-handed mode in dark mode.</sub>
</p>

- **One press per letter.** Type 2-7-3 and get "are". A 46,700-word dictionary and 139,000 word pairs pick the likeliest word for those keys and the words before them, and ⇆ steps to the next one.
- **Predicts what comes next.** It suggests the next word, finishes long words early and learns the words and names you use. Hold a suggestion to stop it coming back.
- **Hold and slide.** Hold any number key for a popup with the number and its letters, or punctuation on 1. Slide to one and let go. A letter picked this way stays put while you finish the word.
- **Looks like Apple's keyboard,** in light and dark mode, with one-handed modes for the left or right thumb.
- Multi-tap spelling for new words, a number mode, smart punctuation and automatic capitals. It works in every app, and nothing you type leaves the phone.

`UIKit` `SwiftUI` `Custom keyboard` `Word-pair prediction` `Swift Testing` `Keychain sharing`

---

## Hoyvin

**iPhone · Mac**

*A private web browser you can use with one thumb. It combines the best ideas from two App Store browsers and adds what both were missing.*

<p align="center">
  <img src="images/hoyvin-page.jpg" width="260" alt="Hoyvin showing a Wikipedia article with the floating control pill on the right edge">
  &nbsp;&nbsp;
  <img src="images/hoyvin-tabs.jpg" width="260" alt="Hoyvin's tab switcher with live page previews and a pinned tab">
  <br>
  <sub>The thumb-reachable pill, and the tab switcher with live page previews.</sub>
</p>

- **A floating pill instead of toolbars.** Back, home, search, tabs and the menu sit in a pill you can drag anywhere, and it hides while you scroll.
- **On-device AI.** Swipe down with three fingers to summarize a page with Apple Intelligence. Ask questions about a page with the on-device model, Claude or Mistral.
- **Blocks ads and trackers** with the EasyList and EasyPrivacy filter lists. Reader view, in-page translation and per-site settings are built in.
- **Your homepage and your search engines.** Add any engine with a `%s` template, and get live suggestions as you type.
- Tab groups, pinned tabs, Face ID private tabs, bookmarks, history, downloads, widgets and Siri shortcuts.

**On the Mac**, tabs sit on a soft blue-gray frame, with a breadcrumb address bar and an AI assistant panel beside the page.

- **Keyboard first.** A command palette (⌘E), split view, tab groups and shortcuts you can remap.
- **Web extensions.** Runs Manifest V3 extensions, with an in-app store that searches Firefox Add-ons and installs from the Chrome Web Store.
- **Picture in picture.** A playing video pops out into a floating panel when you switch tabs.

`SwiftUI` `WKWebView` `Foundation Models` `Content blocking` `WidgetKit` `App Intents`

---

## gitNotes

**iPhone · iPad**

*An Obsidian-style notes app. Your notes are plain Markdown files in a GitHub or Gitea repository, synced both ways.*

<p align="center">
  <img src="images/gitnotes-ipad.jpg" width="640" alt="gitNotes on iPad with the sidebar and a Markdown note">
</p>
<p align="center">
  <img src="images/widgets-folder.jpg" width="220" alt="gitNotes Home Screen widgets in small and medium sizes">
  &nbsp;&nbsp;
  <img src="images/widgets-more.jpg" width="220" alt="More gitNotes widgets, including Lock Screen sizes">
  <br>
  <sub>The iPad sidebar, and widgets in every size, including the locked state.</sub>
</p>

- **Opens Obsidian vaults as they are.** Wiki links, backlinks, embeds, daily notes, templates, tags, tasks and a graph view, all saved in Obsidian's own file formats.
- **Canvas and Bases.** Edit Obsidian's infinite canvases and database views, including tables, cards, a kanban board, a map and formulas.
- **Sync without git on the phone.** It uses the server's REST API and makes one commit per sync. Edits from two devices are merged line by line, and true conflicts keep both versions.
- **Widgets on the Home Screen and Lock Screen.** Pick a vault and a folder for each one, and stack them. There's also a Share-sheet extension, the camera, photo import and a Face ID lock.
- **Made for iPad too:** a sidebar layout and a full set of keyboard shortcuts.

`SwiftUI` `GitHub & Gitea REST` `Three-way merge` `WidgetKit` `Share extension` `MapKit`

---

## tapMsg

**iPhone**

*Press the Action Button in any chat, and the replies are ready on your keyboard.*

<p align="center">
  <img src="images/tapmsg-replies.jpg" width="260" alt="tapMsg suggesting five replies to a dinner invitation">
  &nbsp;&nbsp;
  <img src="images/tapmsg-keyboard.jpg" width="260" alt="The tapMsg keyboard showing the suggested replies above the keys">
  <br>
  <sub>Five suggested replies, and the keyboard that types them for you.</sub>
</p>

- **Reads the chat on your phone.** A shortcut takes a screenshot, Vision reads the text on the device, and tapMsg works out who said what.
- **Replies in five tones,** from casual to a polite no. Pick one from the tapMsg keyboard and it's typed straight into the message box.
- **Rewrite anything** with 14 styles (Fix, Polite, Shorter, Translate…) or your own @commands, from the app, the Share sheet or Shortcuts.
- **Private by default.** It runs Apple Intelligence on the device, and falls back to Mistral only if you add your own API key.

`Vision OCR` `Foundation Models` `Custom keyboard` `App Intents` `Share extension` `Keychain sharing`

---

## What these apps show

These are real apps that run every day on an iPhone, an iPad and a Mac. Building them meant working across a lot of Apple's platform.

| | |
|---|---|
| **Native, modern Swift**<br>SwiftUI throughout, Swift concurrency, and layouts for iPhone, iPad and Mac. The iPhone screens put the controls within reach of your thumb. | **AI where it helps**<br>Apple's on-device model for summaries, replies and rewrites. Claude and Mistral take over when the on-device model isn't available, using your own key stored in the Keychain. |
| **Extensions everywhere**<br>Home Screen and Lock Screen widgets, share sheets, two custom keyboards, and Siri and Shortcuts actions, all sharing data with their app. | **Sync and file formats**<br>A git sync engine over REST with three-way merging. It reads and writes Obsidian's Markdown, Canvas and Bases files without breaking them. |
| **Working within limits**<br>A free developer account has no App Groups. The apps share data through a keychain group instead, so the widgets, keyboards and extensions still work. | **Tested, not just written**<br>297 unit and UI tests run against fake servers, stand-in cameras, demo AI engines and screenshots of chat apps drawn for the tests. Then everything gets used on real devices. |

---

## How the work gets done

1. **Describe it.** A short request in plain words, such as "widgets in every size that I can stack". Often it's sent from a phone.
2. **Build and test.** Claude Code writes the feature and its tests, then runs the app in the Simulator and screenshots every screen.
3. **Try it on a phone.** The build is installed on the iPhone and iPad over a cable and used for real.
4. **Refine it.** What feels wrong in daily use becomes the next change, usually the same day.

> On the phone, picking a tapMsg reply only copied it, so it still had to be pasted. That evening, tapMsg got its own keyboard that types the chosen reply into the chat, and it was back on the phone the same day.
>
> <sub>One round of feedback and a fix, December 6</sub>

---

## Nineteen days

| When | What |
|---|---|
| **Nov 22** | **Hoyvin for iPhone**: from an empty project to a working browser on the phone in one day, with summaries, ad blocking, reader view and private tabs. |
| **Nov 23 – 28** | **Hoyvin for Mac**: a native desktop version with split view, web extensions, picture in picture and the AI assistant. |
| **Nov 28 – Dec 1** | The iPhone app catches up with the Mac: page tools, translation, the assistant, a command palette and tests. |
| **Dec 1 – 6** | **tapMsg**: smart replies, rewriting, the share sheet and a keyboard that types the chosen reply for you. |
| **Dec 5 – 7** | **gitNotes**: Obsidian-compatible notes with git sync, Canvas, Bases, an iPad layout, the camera, a share sheet and widgets. |
| **Dec 10** | **NineKeys**: a T9 keyboard with next-word prediction, an Apple-style look, one-handed modes and a hold-and-slide popup, on the phone the same day. |

---

<sub>NineKeys, Hoyvin, gitNotes and tapMsg are personal apps, built with [Claude Code](https://claude.com/claude-code). They're installed straight onto personal devices and aren't on the App Store. Screenshots are from the apps running in the iOS Simulator with sample data. NineKeys' dictionary is built from the FrequencyWords English list and Peter Norvig's word-pair counts.</sub>
