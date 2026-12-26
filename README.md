<div align="center">

# 🧩 log-ball / student-amigo-editor

### Map what you learn. Link it. Test yourself on it. All in one HTML file.

![version](https://img.shields.io/badge/version-v0.1.0--alpha-orange)
![single file](https://img.shields.io/badge/single-HTML%20file-blue)
![dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![offline](https://img.shields.io/badge/works-offline-success)

![log-ball screenshot](screenshot.png)

</div>

**student-amigo-editor** is a study and thinking tool that runs entirely in your browser. You place ideas on an infinite canvas, connect them with labelled links, attach images, audio, video and 3D models, then turn the same material into quizzes, flashcards and guided lessons. It even includes a small visual Python playground.

No installation. No account. No server. No external requests.

> ⚠️ **Alpha software.** Features and file formats may still change. [Export your work](#-saving-exporting--importing) regularly.

---

## 📌 Table of Contents

- [Live Demo](#-live-demo) · [**Open the app ↗**](https://log-ball.github.io/student-amigo-editor/)
- [Highlights](#-highlights)
- [Quick Start](#-quick-start)
- [Interface Tour](#-interface-tour)
- [Your First Map in 2 Minutes](#-your-first-map-in-2-minutes)
- [Nodes](#-nodes)
- [Links](#-links)
- [Numbers, Calculators & Tables](#-numbers-calculators--tables)
- [Files & Media](#-files--media)
- [3D Models](#-3d-models)
- [Tags](#-tags)
- [Lessons](#-lessons)
- [Study & Self-Testing](#-study--self-testing)
- [Visual Python](#-visual-python)
- [Search, Filter & Check](#-search-filter--check)
- [Saving, Exporting & Importing](#-saving-exporting--importing)
- [Workspaces, Themes & Languages](#-workspaces-themes--languages)
- [Recipes for Students](#-recipes-for-students)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)
- [Under the Hood](#-under-the-hood)
- [Contributing](#-contributing)

---

## ✨ Highlights

| | Feature | What it does |
|---|---|---|
| 🗺 | **Infinite canvas** | Pan, zoom (1% – 1000%), minimap, auto-layout |
| 🪆 | **Nested canvases** | Every node can hold a whole canvas inside it |
| 🔗 | **Labelled links** | One-way or two-way, with optional conditions |
| 🧮 | **Live calculations** | Feed number nodes into calculator nodes |
| 📎 | **Rich media** | Images, audio, video, 3D models and other files |
| 🔖 | **Tags** | Pin notes to image regions, text phrases, timestamps or 3D points |
| 🎯 | **Lessons** | Show, hide, cover and play content step by step |
| 🎓 | **Flashcards** | Cards generated automatically from your map |
| 🐍 | **Visual Python** | Build programs from blocks and export a `.py` file |
| 📦 | **Portable backups** | ZIP or JSON export, optional password, Anki export |
| 🌍 | **10 languages** | Includes right-to-left layout for Arabic |

---

## 🚀 Quick Start

1. **Download** `log-ball_student-amigo-editor-v0_1_0-alpha.html` from this repository.
2. **Open it** in a modern browser (double-click the file).
3. **Switch to English:** the interface starts in Arabic. Pick `en` in the language menu in the top bar.
4. Press **➕ Node** and start building. 🎉

Your work is **saved automatically** in your browser after every change.

---

## 🚀 Live Demo

Try Student Amigo Editor directly in your browser:

**[🌐 Open Student Amigo Editor](https://log-ball.github.io/student-amigo-editor/)**

No installation required.


Each visitor's data stays in their own browser. Nothing is uploaded to your repository. Data from the local file does **not** follow you to the hosted page, so export it and import it there.

---

## 🧭 Interface Tour

### Top bar

| Button | Action |
|---|---|
| **Edit / Read** | Shows the current mode. Click to switch. Read mode hides editing controls and blocks changes to your content |
| **Canvas / Linear** | Shows the current view. Switch between the spatial map and a scrollable list |
| **➕ Node** | Create a new card |
| **🎯 Lesson** | Create a guided lesson |
| **↶ n** | Undo. The number shows how many steps are available (up to 50) |
| **Test me** | Blur all text; click an item to reveal it |
| **🎓** | Start a flashcard session |
| **🔀 Link** | Filter which links are displayed |
| **💻** | Create a new visual Python program |
| **Search** | Jump to a node |
| **Export / Import** | Back up or restore your work |
| **Anki** | Export flashcards for Anki |
| **Check** | Find isolated nodes and errors |
| **Reset** | 🚨 Permanently erase the current workspace |
| **🎨** | Change background and accent colours |
| **Language** | Choose the interface language |
| **⬆ name** | Go back up to the parent canvas (inside a sub-canvas) |

📱 On narrow screens, some buttons move behind the **☰** menu.

### Bottom-right controls (Canvas view)

| Button | Action |
|---|---|
| **−** / **+** | Zoom out / in |
| **100%** | Reset zoom to 100% |
| **⤢** | Fit all cards on screen |
| **▦** | Auto-arrange cards into columns that follow link direction |
| **Minimap** | Click anywhere on it to jump there |

### Moving around

| You want to… | Mouse / trackpad | Touch |
|---|---|---|
| Pan | Drag the empty background, or scroll | Drag |
| Pan sideways | `Shift` + scroll | Drag |
| Zoom | `Ctrl` / `⌘` + scroll | Pinch |
| Move a card | Drag its **title** | Drag its **title** |

Cards cannot be moved in Read mode or Test mode.

---

## 🐣 Your First Map in 2 Minutes

1. Press **➕ Node**. Set the title to `Heart` and write a short description. Press **✓**.
2. Create a second node titled `Lungs`.
3. Press **🔗** on `Heart`, then **🔗** on `Lungs`.
4. In the dialog, keep `A → B`, type `pumps blood to` as the link label, and press **✓**.
5. Drag the cards by their titles, or press **▦** to arrange them.
6. Press **🎓** and quiz yourself on what you just wrote.

That is the whole idea: **write once, then read it, connect it and test it.**

---

## 🧱 Nodes

A node is a card. Press **➕ Node** to create one, or **✏️** to edit it.

### The node form

| Field | Meaning |
|---|---|
| **◧ Type** | `📝 / 📎` text or file · `🔢` number · `🧮` calculator · `📊` table |
| **Title** | The name of the card. Used by search, links and flashcards |
| **Content** | Text, a number or table rows, depending on the type |
| **🧮 Operation** | `+ - * /` (calculator nodes only) |
| **📎 File** | Attach one file to the node |
| **🎨 Colour** | Custom card colour. Tick **Auto** to return to the default colour of the type |
| **↔ px** | Card width in pixels |
| **⤵ Parent** | Move the node into another node's canvas (`⌂` = main canvas) |

### Buttons on each card

| Button | Action |
|---|---|
| 📋 | Copy the title and content (or the calculated result) |
| ⤵ *n* | Open the node's **inner canvas**; *n* is the number of items inside |
| 🔗 | Start or finish a link |
| ✏️ | Edit |
| 🗑 | Delete, after confirmation |

> 🗑 Deleting a node also deletes **everything inside its inner canvas** and all links attached to those nodes.

### 🪆 Nested canvases

Every node can contain its own canvas. Use this to keep the big picture clean:

```mermaid
graph TD
    A["⌂ Main canvas"] --> B["Cardiology ⤵"]
    A --> C["Pulmonology ⤵"]
    B --> D["Anatomy"]
    B --> E["Physiology ⤵"]
    E --> F["Cardiac cycle"]
```

Press **⤵** to go in and **⬆** to come back out.

---

## 🔗 Links

### Creating a link

Press **🔗** on the first node, then **🔗** on the second one.

| Field | Options |
|---|---|
| **⇄ Direction** | `A → B` · `A ← B` · `A ↔ B` |
| **Link label** | Any text, such as `causes`, `is part of`, `يعتمد على`. Some suggestions are offered |
| **Condition** | Optional text shown in brackets, such as `[if oxygen is low]` |

### Editing and deleting

- ✏️ **Edit:** click the label on the line, or use **✏️** in Linear view.
- 🗑 **Delete:** switch to **Linear** view and press **🗑** next to the link.
- 👁 / 🙈 **Temporarily hide one link:** use the eye button in Linear view.

💡 A link with no label and no condition has no text to click on the canvas. Edit it from Linear view.

### 🌉 Links between different canvases

Press **🔗** on the first node, navigate to another canvas, then press **🔗** on the second node. Both cards get an **↗ name** button that jumps to the other side.

---

## 🧮 Numbers, Calculators & Tables

### 🔢 Number nodes

The content must be a single number. Decimal (`12.5`), hexadecimal (`0xFF`) and binary (`0b1010`) are accepted.

### 🧮 Calculator nodes

1. Create a calculator node and choose an operation.
2. Link **at least two** number or calculator nodes **into** it (arrow pointing at the calculator).
3. The result updates automatically.

```mermaid
graph LR
    A["🔢 price = 120"] --> C["🧮 total_cost ( * ) = 360 | 0x168"]
    B["🔢 qty = 0x3"] --> C
```

📐 **Order matters** for `-` and `/`: inputs are applied in the order in which you created the links. Two-way `↔` links are ignored.

| Message | Meaning |
|---|---|
| `⚠ type: …` | An input is not a valid number |
| `⚠ 2+ inputs` | Fewer than two incoming links |
| `⚠ loop` | Calculators feed each other in a circle |
| `⚠ ÷0` | Division by zero, or a result that is not finite |

### 📊 Table nodes

Write one row per line and separate cells with commas. The **second column** is drawn as a bar chart.

```text
Monday,3
Tuesday,5
Wednesday,2
```

---

## 📎 Files & Media

Attach a file through the **📎** field of the node form. Every attachment gets a **⬇ download** link.

| Type | Examples | What you get |
|---|---|---|
| 🖼 Image | `png` `jpg` `gif` `webp` | Preview with region and point tags |
| 🎵 Audio | `mp3` `wav` `ogg` `m4a` | Player with timestamp tags |
| 🎬 Video | `mp4` `webm` | Player with timestamp tags |
| 🧊 3D model | `glb` `gltf` `stl` `obj` `ply` | Interactive viewer with point tags |
| 📄 Other | `pdf`, documents, … | Download link |

Which audio and video formats actually play depends on your browser.

> ⚠️ Replacing a node's file removes its image, timestamp and 3D tags. Text tags are kept.

---

## 🧊 3D Models

| Action | Mouse | Touch |
|---|---|---|
| Rotate | Drag | Drag with one finger |
| Pan | `Shift` + drag, or right-button drag | Move two fingers |
| Zoom | Scroll wheel | Pinch |
| Reset view | Double-click | |

**To label a structure:** press **🏷 📍**, click the surface of the model, then name the point. Great for anatomy! 🦴

**Limitations**

- Requires **WebGL2**.
- Prefer **`.glb`**. A `.gltf` that depends on separate `.bin` or image files will not load.
- Draco, Meshopt and Basis compressed models are not supported.
- Very large models may feel slow.

---

## 🔖 Tags

A tag marks **a precise spot** inside a node and can connect it to other notes.

| Tag type | How to create it |
|---|---|
| 🟦 **Image region** | Press **🏷** under the image, then drag a rectangle |
| 📍 **Image point** | Press **🏷** under the image, then tap once |
| 🔤 **Text phrase** | Select words in a text node, then press **🏷 Aa** |
| ⏱ **Timestamp** | Pause or play at the moment you want, then press **🏷 ⏱** |
| 🧊 **3D point** | Press **🏷 📍**, then click the model |

Press the drawing button again to leave tagging mode.

### In the tag dialog

- **🏷 Name** the tag.
- **↗ Link** it to existing nodes using the checkboxes.
- **➕ Create a new note** on the spot by filling in a title or content.

Click a tag to read its linked notes, edit it (**✏️**) or delete it (**🗑**). Linked cards show an **↩** button that leads back to the tagged node.

👁 **Image tags are hidden by default.** Press **👁 Show tags** to display them.

---

## 🎯 Lessons

A lesson is a small **presentation of your own map**: a list of steps that run in order.

### Create one

1. Press **🎯 Lesson** and give it a title.
2. Press **➕** to add steps.
3. For each step, pick an action and a target.
4. Reorder with **↑**, remove with **✕**, and save with **✓**.

| Step | Effect |
|---|---|
| **Show** | Reveals or highlights a node or tag |
| **Hide** | Makes a node or tag invisible |
| **Cover** | Masks an image region, text phrase or 3D point until the learner taps it |
| **Play segment** | Plays audio or video from a timestamp tag |
| **Wait** | Pauses for a number of seconds (default: 1) |

▶ Press **🎯 title** to run the lesson, **■** to stop it and **↺** to restore the view.

⏱ A played segment stops after the duration you enter. Without one, it stops at the next timestamp tag, or at the end of the file.

### Example: an audio-guided diagram

```text
1. Hide          🏷 Left ventricle
2. Play segment  🔊 Intro explanation
3. Show          🏷 Left ventricle
4. Wait          ⏱ 3
5. Cover         🏷 Aorta
```

Lessons **never change your data**; they only change what you see while they run.

---

## 🧠 Study & Self-Testing

### 🙈 Test me: quick blur mode

Press **Test me**. Titles, contents and labels are blurred. Try to recall each one, then click to reveal it. Press the button again to exit.

### 🎓 Flashcard sessions

Cards are generated **automatically** and shuffled:

| Source | Question | Answer |
|---|---|---|
| Node | Its title | Its content |
| Link | `A → label ❓` | The title of `B` |
| Text tag | The text with the phrase blanked out | The tag and linked notes |
| Image / 3D tag | The spot marked with `?` | The tag and linked notes |
| Timestamp tag | The media from that moment | The tag and linked notes |

1. Press **👁** to reveal the answer.
2. Grade yourself with **✓** or **✗**.
3. See your score at the end.
4. Press **🔁 n** to review only the cards you missed.

Missed cards are remembered between sessions. This is self-graded review, **not** a spaced-repetition scheduler. For that, use the Anki export.

### 🃏 Export to Anki

Press **Anki** to download `amigo-anki.txt`, a tab-separated file covering nodes, links and tags. In Anki, choose **File → Import**. Media files are not included.

---

## 🐍 Visual Python

Press **💻** to create a program. Each card inside it is **one line of code**, and links define the control flow. The generated Python appears live in a panel, and **⬇ .py** downloads it.

### Blocks

| Block | Purpose | What you type |
|---|---|---|
| 📥 **set** | Assignment or expression | `x = 1` |
| 🖨 **print** | Output | `"x =", x` |
| ƒ **def** | Function definition | `area(w, h)` |
| ↩ **return** | Return a value | `w * h` |

The **#** field of a block becomes a comment in the exported file.

### Connecting blocks

| Link type | Condition field | Meaning |
|---|---|---|
| `next` | | Continue with this block |
| `if` / `elif` | `x > 5` | Run the branch when true |
| `else` | | Run when no `if` or `elif` matched |
| `while` | `x < 10` | Repeat while true |
| `for` | `i in range(3)` | Loop over a range |
| `do` | | The body of a `def` block |

**How it runs:** a block executes its own line, then its branches, then its `next` block. Function definitions are processed first; other starting blocks run from top to bottom.

### 🧪 Example: sum of squares

| Block | Type | Content |
|---|---|---|
| A | def | `square(n)` |
| B | return | `n * n` |
| C | set | `total = 0` |
| D | set | `total = total + square(i)` |
| E | print | `"total =", total` |
| F | print | `"big!"` |
| G | print | `"small"` |

```mermaid
graph TD
    A["ƒ square(n)"] -->|do| B["↩ n * n"]
    C["📥 total = 0"] -->|"for i in range(1, 6)"| D["📥 total = total + square(i)"]
    C -->|next| E["🖨 total"]
    E -->|"if total > 50"| F["🖨 big!"]
    E -->|else| G["🖨 small"]
```

Generated code:

```python
def square(n):
    return n * n
total = 0
for i in range(1, 6):
    total = total + square(i)
print("total =", total)
if total > 50:
    print("big!")
else:
    print("small")
```

Output:

```text
total = 55
big!
```

💡 Titles of **number** and **calculator** nodes can be used as variable names in your programs.

### 📏 What the interpreter supports

This is a **learning playground**, not full Python.

| ✅ Supported | ❌ Not supported |
|---|---|
| Integers, decimals, strings, `True` / `False` | Lists written as `[ ]`, dictionaries, `None` literal |
| `+ - * / // %` | `+=` and similar shortcuts |
| `== != < > <= >=` | Chained comparisons (`1 < x < 5`) |
| `and` `or` `not` | `break`, `continue` |
| `range`, `str`, `len`, your own functions | `import`, classes, string escapes (`\n`) |

**Differences and safety limits**

- `4 / 2` shows `2` here, while real Python shows `2.0`.
- Types are strict: mixing them raises `TypeError`.
- Limits: 2,000 execution steps, recursion depth 50, strings of 10,000 characters.
- An error outlines the block that caused it and shows a message.

---

## 🔍 Search, Filter & Check

### Search

Type in the search box and press `Enter`. The view jumps to the **first** node whose title, content or tag name matches. Search ignores letter case and accents, including Arabic diacritics.

### 🔀 Link filter

Show **all links**, **conditional only** or **plain only**, and optionally tick specific labels. This changes only what you see.

### ✅ Check

Reports:

- nodes connected to nothing,
- calculator errors,
- tags with no linked notes.

---

## 💾 Saving, Exporting & Importing

### Automatic saving

Data is stored in your browser (**IndexedDB**, with `localStorage` as a fallback for text only).

> 🚨 **Browser storage is not a backup.** Clearing site data, using a private window, or changing browser or device can leave you with an empty workspace. **Export often.**

### 📤 Export

Press **Export** and choose:

| Option | File | Contents |
|---|---|---|
| **JSON + 🎞** | `amigo.zip` | Everything: recommended for backups |
| **JSON** | `amigo.json` | Structure and text only, **no attached files** |
| **🎞** | `amigo-media.zip` | Attached files only |

Then select:

- **which canvases** to include (`⌂` is the main canvas),
- whether to include their **sub-canvases**,
- an optional **password**.

💡 **For a full backup:** tick **⌂** and keep sub-canvases included. When you export from inside a sub-canvas, only that canvas is pre-selected.

### 📥 Import

Press **Import** and select a `.zip` or `.json` file.

| Mode | Result |
|---|---|
| **Add to current canvas** | Keeps your work and adds the imported cards below it |
| **Replace everything** | Replaces the whole workspace with the file |

A media-only ZIP reattaches files to the nodes that expect them and creates new nodes for any others.

### 🔒 About passwords

- Passwords protect **exported files only**, not the data stored in your browser.
- The encryption is classic **ZipCrypto**, which is **weak**. Do not rely on it for sensitive or personal data (such as patient information).
- A forgotten password cannot be recovered.

Total export size must stay under **4 GB**.

---

## 🎨 Workspaces, Themes & Languages

### 🗂 Workspace tabs

Each tab is a **separate project** with its own data and undo history.

| Button | Action |
|---|---|
| **＋** | New workspace |
| **✎** | Rename the current tab |
| **✕** | Close the tab. **The data is kept** |
| **↺ n** | Reopen closed tabs |

### 🖌 Theme

Press **🎨** to pick a background and an accent colour. Text adapts to light or dark backgrounds.

### 🌍 Languages

`ar` العربية · `en` English · `fr` Français · `de` Deutsch · `es` Español · `pt` Português · `it` Italiano · `ru` Русский · `zh` 中文 · `hi` हिन्दी

Arabic uses a right-to-left layout. A few messages appear only in Arabic or English.

---

## 🎒 Recipes for Students

<details>
<summary>🩺 <b>Anatomy</b></summary>

Attach a diagram or a `.glb` model, tag each structure, link tags to short notes, then press **🎓** to identify them.
</details>

<details>
<summary>💊 <b>Pharmacology or pathophysiology</b></summary>

One node per drug or step. Use link labels such as `inhibits` or `leads to`, and conditions for exceptions. Each link becomes its own flashcard.
</details>

<details>
<summary>🎧 <b>Recorded lectures</b></summary>

Attach the audio, add **⏱** tags at key moments, and link each one to your summary.
</details>

<details>
<summary>📖 <b>Dense texts</b></summary>

Paste a paragraph into a node, highlight key terms with **🏷 Aa**, then review them as fill-in-the-blank cards.
</details>

<details>
<summary>👩‍🏫 <b>Teaching a friend</b></summary>

Build a lesson that hides and reveals your map step by step, switch to Read mode, and share the exported ZIP.
</details>

---

## 🧯 Troubleshooting

| Problem | Try this |
|---|---|
| My data disappeared | Use the same browser, file location and tab as before. Check **↺** for closed tabs. Otherwise import your latest backup |
| "Storage full" message | Export a copy immediately, then remove large files |
| Editing buttons are missing | You are in **Read** mode. Click the button to return to **Edit** |
| Everything is blurred | **Test me** is on. Press it again |
| A link is missing | Check the **🔀 Link** filter, and the eye buttons in Linear view |
| Image tags are invisible | Press **👁 Show tags** |
| "Nothing to play" in a lesson | Edit the step and choose an audio or video node, or an earlier timestamp |
| 3D model does not load | Convert it to an uncompressed `.glb` and check that WebGL2 is enabled |
| I made a mistake | Press **↶**. Undo history lasts only until you reload the page |

---

## ❓ FAQ

**Do I need the internet?**
No. Once you have the file, it works offline.

**Is my data sent anywhere?**
The app makes no external requests. Your data stays in your browser until you export it.

**Is there `Ctrl+Z`?**
There is no custom keyboard shortcut for undo. Use the **↶** button.

**Can I use it on a phone?**
Yes. It supports touch dragging and pinch zoom. A larger screen is more comfortable for big maps.

**Can I sync between devices?**
Not automatically. Export on one device and import on the other.

---

## 🔧 Under the Hood

- **One HTML file:** HTML, CSS and vanilla JavaScript. No build step, no libraries.
- **Storage:** IndexedDB; each attached file is stored once.
- **3D:** custom loaders with a WebGL2 renderer.
- **Archives:** built-in ZIP reader and writer.
- **Safety:** user text is escaped before being displayed.

```text
event ──▶ action ──▶ commit (undo + save) ──▶ render
```

| Object | Main fields |
|---|---|
| Node | `id, p (parent), type, title, body, x, y, w, color, op, kind, steps, tags, file` |
| Link | `id, a, b, dir, label, cond` |
| Tag | `id, label, refs` + region, time, text or 3D point |

The source is commented and divided into numbered sections.

---

## 🤝 Contributing

Bug reports and ideas are welcome. When opening an **issue**, please include:

1. your browser and operating system,
2. the steps to reproduce the problem,
3. what you expected and what happened,
4. a small export file if possible (**without personal data**).

For pull requests, keep the project **dependency-free and single-file**. When adding interface text, add the key to **every** language.

---

<div align="center">

**Happy studying! 🎓✨**

If this tool helps you, consider giving the repository a ⭐

</div>
