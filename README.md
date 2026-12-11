# 🏛️ Vidyasagar Academy — Software Catalogue

Free and open desktop software for students, teachers, engineers and everyday users, designed and developed by **Prof. Dattaraj S. Vidyasagar & Prof. Yash D. Vidyasagar** for **Vidyasagar Academy**.

🌐 **Website:** [vsa.edu.in/software](https://vsa.edu.in/software/) • ✉️ **Enquiries:** [softinquiry@vsa.edu.in](mailto:softinquiry@vsa.edu.in) • 🛍️ **Microsoft Store:** [all our apps](https://apps.microsoft.com/search/publisher?name=Vidyasagar+Academy&hl=en-GB&gl=IN)

Most of our programs work **fully offline**, need **no account**, show **no advertising** and **collect no data**.

---

## 📑 Software at a Glance (A–Z)

| Software | What it does | Platform | Get it |
|---|---|---|---|
| [9-zip Archiver](#9-zip-archiver) | Archive manager with the self-healing `.9z` format | Windows, Linux | [Microsoft Store](https://apps.microsoft.com/detail/9n7vcjrqjq3w) • [GitHub](https://github.com/dsvakola/9-zip) |
| [Arduino Repair Tool](#arduino-repair-tool) | Diagnose and repair Arduino boards, burn bootloaders | Windows | [Microsoft Store](https://apps.microsoft.com/detail/9N4496WQX1N1) • [GitHub](https://github.com/dsvakola/Arduino-Repair-Tool) |
| [Claude Migration Utility](#claude-migration-utility) | Move a complete Claude set-up to a new PC | Windows | [GitHub](https://github.com/dsvakola/claude-migration-utility) |
| [Eazy PDF Editor](#eazy-pdf-editor) | PDF editor, viewer and lossless creator | Windows | [GitHub](https://github.com/dsvakola/Eazy-PDF-Creator) |
| [Edita](#edita) | Text and code editor | Windows | [Microsoft Store](https://apps.microsoft.com/detail/9nx9lhr4bt68) • [GitHub](https://github.com/dsvakola/edita) |
| [Kartavirya](#kartavirya--reminder-companion) | Quick reminders and notes from the system tray | Windows | [GitHub](https://github.com/dsvakola/Kartavirya) |
| [Memory Notes](#memory-notes-coming-soon) *(coming soon)* | Simple desktop sticky notes | Windows | [GitHub](https://github.com/dsvakola/Memory-Notes) |
| [Mouse without borders](#mouse-without-borders) | One mouse and keyboard for up to three PCs | Windows | [GitHub](https://github.com/dsvakola/Mouse-without-borders) |
| [Observer](#observer--classroom-monitoring--testing) | Computer-lab monitoring and testing | Windows | [Faculty](https://apps.microsoft.com/detail/9nb0c23c6sbk) • [Student](https://apps.microsoft.com/detail/9nnj78gzvpbx) • [GitHub](https://github.com/dsvakola/observer) |
| [PLC & SCADA Simulator](#plc--scada-simulator) | PLC programming (FBD and ladder), training panel and SCADA | Windows | [Microsoft Store](https://apps.microsoft.com/detail/9plgfxw1wbpf) • [GitHub](https://github.com/dsvakola/PLC-Simulator) |
| [Relax — Your data is safe!](#relax--your-data-is-safe) | Offline backup and folder synchronisation | Windows | [Microsoft Store](https://apps.microsoft.com/detail/9n4bplf2td95) • [GitHub](https://github.com/dsvakola/Relax) |
| [Reliable Download Manager](#reliable-download-manager) | Fast, resumable download manager | Windows | [Microsoft Store](https://apps.microsoft.com/detail/9nqx7f6zjt1w) • [GitHub](https://github.com/dsvakola/reliable-download-manager) |
| [Saraswati](#saraswati--scientific-calculator) | Advanced scientific calculator | Windows | [GitHub](https://github.com/dsvakola/saraswati-calculator) |
| [VRA Intelligent Image Optimizer](#vra-intelligent-image-optimizer) | Photos to small, sharp WebP images | Windows | [GitHub](https://github.com/dsvakola/VRA-Intelligent-Image-Optimizer) |
| [VRAPress](#vrapress-beta) *(beta)* | Lightweight website CMS | Web (PHP/MySQL) | [GitHub](https://github.com/dsvakola/VRAPress) |
| [VSA Morse Code Trainer](#vsa-morse-code-trainer) | Complete Morse code (CW) course | Windows | [Microsoft Store](https://apps.microsoft.com/detail/9nbp8jk9jp5m) • [GitHub](https://github.com/dsvakola/VSA-Morse-Code-Trainer) |
| [VSA Science Animator](#vsa-science-animator-coming-soon) *(coming soon)* | Science animations | — | [GitHub](https://github.com/dsvakola/VSA-Science-Animator) |
| [VSA Simulator](#vsa-simulator) | Circuit and microcontroller simulator | Windows | [Microsoft Store](https://apps.microsoft.com/detail/9nqbwwfwwhn1) • [GitHub](https://github.com/dsvakola/VSA-Simulator) |

---

## 9-zip Archiver

<p><a href="https://apps.microsoft.com/detail/9n7vcjrqjq3w"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get 9-zip Archiver from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/9-zip](https://github.com/dsvakola/9-zip) • **SourceForge:** [sourceforge.net/projects/ninezip](https://sourceforge.net/projects/ninezip/)  
**Microsoft Store:** [9-zip Archiver](https://apps.microsoft.com/detail/9n7vcjrqjq3w) (free, Utilities & tools, 9.1 MB)  
**Version:** `1.3.3` • **Platform:** Windows 10 & 11 (64-bit); Linux (`.deb`, `.rpm`, `.AppImage`)  
**Technology:** Tauri v2, Rust, TypeScript  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/9-zip/blob/main/PRIVACY.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/9-zip/blob/main/LICENSE)

**9-zip** is a free archive manager for Windows. If you know 7-Zip, you already know 9-zip: the same file manager window, the same menus and keyboard shortcuts, and the same right-click menu in File Explorer. It creates, opens, tests and extracts ten formats: **9Z, 7Z, ZIP, TAR, GZIP, BZIP2, XZ, ZSTD, LZ4 and BROTLI**, with AES-256 passwords for ZIP and 7Z.

It also introduces **`.9z`**, an archive format that brings three features together:

1. **Self-healing:** Reed-Solomon recovery data inside the archive rebuilds damaged blocks automatically while extracting (Low 5%, Normal 10% or High 20%).
2. **Smart-adaptive compression:** text, code and documents are packed with solid LZMA2; photos, videos and other compressed files are stored as they are, so no time is wasted.
3. **VSA Integrity Seal:** every file carries a SHA-256 fingerprint, checked whenever the archive is tested or extracted.

| Main window | Add to Archive (recovery settings) |
|:---:|:---:|
| ![9-zip main window](assets/9-zip/1-main-window.png) | ![Add to Archive](assets/9-zip/2-add-to-archive.png) |

| Opening a .9z archive | Archive properties and VSA Integrity Seal |
|:---:|:---:|
| ![Opening a .9z archive](assets/9-zip/3-open-9z-archive.png) | ![Archive properties](assets/9-zip/4-archive-properties.png) |

---

## Arduino Repair Tool

<p><a href="https://apps.microsoft.com/detail/9N4496WQX1N1"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Arduino Repair Tool from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/Arduino-Repair-Tool](https://github.com/dsvakola/Arduino-Repair-Tool)  
**Microsoft Store:** [Arduino Repair Tool](https://apps.microsoft.com/detail/9N4496WQX1N1) (free, Education, 8.6 MB)  
**Version:** `0.2.1` • **Platform:** Windows 10 & 11 (64-bit)  
**Technology:** Tauri v2, Rust, TypeScript  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/Arduino-Repair-Tool/blob/main/privacy-policy.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/Arduino-Repair-Tool/blob/main/LICENSE)

**Arduino Repair Tool** finds out why an Arduino board does not work and repairs it when the bootloader is missing. It is made for students, teachers and electronics labs.

- **Diagnose:** one click tells a charge-only cable, a missing driver, a busy port, a missing bootloader and a healthy board apart, with step-by-step advice.
- **Repair:** a guided ISP repair turns a healthy Uno R3 into a programmer and burns a fresh bootloader into a faulty Uno R3, Uno SMD, Nano or Mega 2560, with colour-coded wiring diagrams, a connection test and a chip backup first.
- **Prove it:** a fast Blink test shows that a new program was written.
- **Code editor:** write, verify and upload your own sketches with the Arduino IDE or arduino-cli already installed.
- **Help:** a built-in Help window with every wiring diagram and its wire table.

| Diagnose a board | Wiring diagram in the Help |
|:---:|:---:|
| ![Arduino Repair Tool main window](assets/arduino-repair-tool/1-diagnose.png) | ![Uno R3 wiring diagram](assets/arduino-repair-tool/2-wiring-diagram.png) |

*Arduino is a registered trademark of its respective owner. Arduino Repair Tool is independent software and is not affiliated with, sponsored or endorsed by Arduino.*

---

## Claude Migration Utility

**Repository:** [github.com/dsvakola/claude-migration-utility](https://github.com/dsvakola/claude-migration-utility)  
**Version:** `0.4.2` • **Platform:** Windows 10 & 11 (installer and portable EXE)  
**Technology:** Tauri v2, Rust, TypeScript  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/claude-migration-utility/blob/main/privacy-policy.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/claude-migration-utility/blob/main/LICENSE)

**Claude Migration Utility** backs up the complete Claude environment of one PC into a single `.vsab` file and restores it on a clean Windows 10 or 11 PC, so that Claude Desktop, Claude Code, your projects, skills, standing instructions and settings work exactly as before.

- **Scan:** finds the Claude Code user folder, global state, Claude Desktop configuration and extensions, and project folders on every local drive (copies and old backups are listed but left unticked).
- **Backup:** everything in one verified file. Sign-in tokens and API keys are left out by default.
- **Restore:** map the old user folder and drives to the new PC, and paths inside settings and project history are updated. The backup is checked completely before anything is written.
- **Missing programs:** install Claude Desktop, Claude Code, Node.js, Git and other tools with one click through winget.
- **Undo:** every file that is replaced is kept in a restore record first, so **Undo this restore** puts everything back.

*"Claude" is a trademark of Anthropic, PBC. Claude Migration Utility is an independent tool by Vidyasagar Academy and is not affiliated with or endorsed by Anthropic.*

---

## Eazy PDF Editor

**Repository:** [github.com/dsvakola/Eazy-PDF-Creator](https://github.com/dsvakola/Eazy-PDF-Creator)  
**Version:** `2.1.0` • **Platform:** Windows 10 & 11 (installer and portable EXE)  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/Eazy-PDF-Creator/blob/main/PRIVACY-POLICY.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/Eazy-PDF-Creator/blob/main/LICENSE.txt)

**Eazy PDF Editor** (formerly Eazy PDF Creator) is a fast, modern and 100% lossless PDF editor, viewer and creator.

- **Edit and annotate:** text boxes (font, size, bold, italic, colour, whiteout fill), freehand pen and marker, whiteout and redaction boxes, shapes (rectangle, ellipse, line, arrow), stamps, pictures, highlight, underline, strikethrough and sticky notes, all with full Undo and Redo.
- **Fill and sign:** reusable signatures (draw, type or picture) kept on your PC, and filling of interactive PDF forms.
- **Page organiser:** drag pages into order, rotate, duplicate, insert blank pages, insert pages from other PDFs, extract and split, crop, add watermarks, headers, footers and page numbers, edit document details, and export pages as PNG or JPG.
- **Lossless creation and merging:** existing PDF pages, fonts and vector graphics are copied as they are; JPG images are embedded without re-compression and PNG images losslessly. Drag in many PDFs and images (JPG, PNG, WebP, BMP, GIF), choose page ranges such as `1-5, 8, 10-end`, and rotate pages.
- **Protection:** a password for opening, and locks for printing, copying and modifying.
- **Reading:** tabs, thumbnails, outline, a notes and edits panel, text search with highlighting, continuous, single-page and two-page views, Auto-Scroll, Read Out Loud, presentation mode (F5), and Light, Dark and Sepia themes.
- **Offline and private:** no telemetry, no analytics and no uploads.

---

## Edita

<p><a href="https://apps.microsoft.com/detail/9nx9lhr4bt68"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Edita from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/edita](https://github.com/dsvakola/edita)  
**Microsoft Store:** [Edita](https://apps.microsoft.com/detail/9nx9lhr4bt68) (free, Developer tools, 4 MB)  
**Version:** `1.3.1` • **Platform:** Windows 10 & 11 (64-bit)  
**Technology:** Tauri v2, Rust, CodeMirror 6  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/edita/blob/main/PRIVACY.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/edita/blob/main/LICENSE)

**Edita** is a fast, simple text and code editor for students, teachers and developers, made for school and college computer labs, robotics workshops and programming courses. It colours **C, C++, Arduino, Python, Java, JavaScript, HTML, CSS, JSON, Markdown, PHP, Rust, VB.NET and 8085/8086 assembly**, and recognises the language of a new file as you type.

- **Smart editing:** automatic indentation, auto-closing brackets and quotes, word suggestions, colour swatches with a colour picker, and Find and Replace with regular expressions.
- **Work your way:** tabs, a two-column layout to compare files side by side, and a Command Palette (Ctrl+Shift+P). Your open files reopen next time.
- **Comfortable:** Dark (Monokai-style) and Light themes, and your own font, size and editor colours.
- **Small and private:** a download of about 2 MB, fully offline, no account, no ads and no tracking.

| Arduino code with tabs | Side-by-side view |
|:---:|:---:|
| ![Edita with Arduino code](https://raw.githubusercontent.com/dsvakola/edita/main/advt/screenshots/01-dark-theme-arduino-code-with-tabs.png) | ![Edita side-by-side view](https://raw.githubusercontent.com/dsvakola/edita/main/advt/screenshots/07-split-view-compare-code.png) |

---

## Kartavirya — Reminder Companion

**Repository:** [github.com/dsvakola/Kartavirya](https://github.com/dsvakola/Kartavirya) (full source on the `v1.2.1` branch)  
**Version:** `1.2.1` • **Platform:** Windows 10 & 11 (installer and portable EXE)  
**Technology:** Tauri v2, Rust  
**Licence:** [GNU GPL v3.0](https://github.com/dsvakola/Kartavirya/blob/main/LICENSE)

**Kartavirya** is a small system-tray app for quick reminders. Press **F12** anywhere, type a note (a task, or where you kept your keys), pick a schedule and press **Enter**. Kartavirya alerts you on time with a floating alert window, a chime and a Windows notification. It is named after King Kartavirya Arjuna, the "one with a thousand hands", who, tradition says, helps recover what was lost.

- **Natural-language entry:** "call client at 4 pm", "check oven in 20 min", "medicine every day at 8 pm".
- **Schedules and alerts:** every hour, in 5 minutes, this evening, daily, weekly or a custom time; Mark Done, Dismiss or Snooze; a summary of reminders missed while the PC was off.
- **Organising:** Overdue, Today, Upcoming, Notes and Done lists, coloured categories, search, a month calendar with daily notes, and Recently Deleted with Restore.
- **Safe data:** atomic saves with a backup copy of every file, and export/import with a preview that never overwrites. Everything stays on your PC.

---

## Memory Notes *(coming soon)*

**Repository:** [github.com/dsvakola/Memory-Notes](https://github.com/dsvakola/Memory-Notes)

Simple desktop sticky notes for Windows PCs. *Details of Memory Notes will be published here soon.*

---

## Mouse without borders

**Repository:** [github.com/dsvakola/Mouse-without-borders](https://github.com/dsvakola/Mouse-without-borders)  
**Version:** `0.2.1` • **Platform:** Windows 10 & 11 (installer and portable EXE)  
**Technology:** Tauri v2, Rust, TypeScript  
**Licence:** [GNU GPL v3.0](https://github.com/dsvakola/Mouse-without-borders/blob/main/LICENSE)

**Mouse without borders** lets **one mouse and keyboard control up to three PCs** on the same Wi-Fi or Ethernet network. Move the cursor off the edge of one screen and it appears on the next computer.

- **Shared clipboard and files:** copied text follows you, and copied files arrive in `Desktop\Shared Files` on the other PCs.
- **Your own layout:** drag the computer pictures to match how the screens sit on your desk, side by side or above and below.
- **Secure and automatic:** every link is encrypted, the PCs find each other by themselves, and they reconnect after a restart or sleep.
- **Hotkeys:** `Ctrl+Alt+F1`, `F2` and `F3` jump to each PC.

---

## Observer — Classroom Monitoring & Testing

<p><a href="https://apps.microsoft.com/detail/9nb0c23c6sbk"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Observer Faculty from Microsoft"/></a> <a href="https://apps.microsoft.com/detail/9nnj78gzvpbx"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Observer Student from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/observer](https://github.com/dsvakola/observer)  
**Microsoft Store:** [Observer Faculty](https://apps.microsoft.com/detail/9nb0c23c6sbk) (teacher PC, Education, 9.3 MB) • [Observer Student](https://apps.microsoft.com/detail/9nnj78gzvpbx) (student PCs, free, 7.2 MB)  
**Version:** `0.7.5`  
**Price:** Observer Faculty is free to download with a **one-week free trial**, then a yearly subscription bought inside the app. Observer Student is free.  
**Platform:** Windows 10 & 11 (64-bit) • **Technology:** Tauri v2, Rust  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/observer/blob/main/PRIVACY.md) • **Licence:** Proprietary, all rights reserved ([LICENSE](https://github.com/dsvakola/observer/blob/main/LICENSE))

**Observer** lets a teacher run a whole computer lab from one PC. Everything stays inside the school's own network: no internet, no cloud and no account are needed, and every link between the PCs is encrypted. Students always know when their screen can be seen.

- **Watching and control:** live pictures of every student screen, a big low-delay live view, remote mouse and keyboard control, and showing the teacher's screen to the class.
- **Classroom tools:** lock screens, send messages, send and collect files, Help calls, stars, groups, seating plans, and "My class" for labs with two or more teachers.
- **Power:** restart, shut down and switch on student PCs (Wake-on-LAN).
- **Tests:** question banks by subject, topic and level, eight kinds of questions, import from Excel or CSV, test papers made straight from a bank, timed tests, marking, records, and backup and restore.

| Main window | Big live view |
|:---:|:---:|
| ![Observer main window](https://raw.githubusercontent.com/dsvakola/observer/main/assets/f-main.webp) | ![Observer big live view](https://raw.githubusercontent.com/dsvakola/observer/main/assets/f-viewer.webp) |

**Getting started:** install Observer Faculty on the teacher PC and Observer Student on each student PC (or, as administrator, `winget install 9NNJ78GZVPBX --source msstore`). In Observer Faculty press **+ Add student PCs** and type the 6-digit code into each student PC's **Join your teacher** box.

---

## PLC & SCADA Simulator

<p><a href="https://apps.microsoft.com/detail/9plgfxw1wbpf"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get PLC & SCADA Simulator from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/PLC-Simulator](https://github.com/dsvakola/PLC-Simulator)  
**Microsoft Store:** [PLC & SCADA Simulator](https://apps.microsoft.com/detail/9plgfxw1wbpf) (free, Education, 6 MB)  
**Version:** `0.3.2` ([`version-0.3.0` branch](https://github.com/dsvakola/PLC-Simulator/tree/version-0.3.0)) • **Platform:** Windows 10 & 11 (64-bit)  
**Technology:** Tauri v2, Rust, TypeScript  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/PLC-Simulator/blob/main/privacy-policy.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/PLC-Simulator/blob/main/LICENSE)

**PLC & SCADA Simulator** is a complete PLC training kit on the PC, for students, teachers and hobbyists, with no hardware needed. Draw the PLC program as a function block diagram, wire push buttons, sensors, lamps and motors to a realistic PLC training panel, build an operator (SCADA) screen, and press **F3**: the PLC runs the program scan by scan in real time. Every wire shows its signal, red for 1 and blue for 0.

- **Program:** inputs, outputs, markers, logic gates, on-delay, off-delay, weekly and yearly timers, and analogue blocks; wires find their own right-angle path, and outputs can be wired back for latches.
- **Two program families (new in 0.3.0):** LOGO-style function block diagrams, or Allen-Bradley-style ladder rungs with tags and file-based addresses (I:0/0, O:0/1, B3:0/0, T4:0, C5:0, N7:0), run on our own VSA LX-8/4 PLC. Allen-Bradley is a trademark of its owner; this software is not connected with or endorsed by it.
- **Control panel:** the academy's PLC training panel plus push buttons, limit switches, PNP and 2-wire sensors, a 0–10 V potentiometer, a PT100, lamps, buzzer, hooter, 24 V motor and contactor. A missing wire means no signal, and a short circuit trips the supply like a fuse.
- **SCADA screen:** buttons, lamps, displays, bar graphs, tanks, motors, valves and conveyors linked to PLC points, also shown live in any web browser on the network.
- **Learning:** ready examples for every instruction, SCADA examples (motor start/stop, tank level, temperature control) including ladder SCADA examples, an Examples menu sorted by PLC type, a simulated clock, a status bar, and a built-in User Guide. Panes fit neatly at any display scaling.

| Program with live signals | Control panel wiring |
|:---:|:---:|
| ![PLC program](assets/plc-scada-simulator/1-program-latch.png) | ![Control panel](assets/plc-scada-simulator/2-control-panel-tank.png) |

| SCADA screen: tank level | SCADA screen: temperature control |
|:---:|:---:|
| ![SCADA tank level](assets/plc-scada-simulator/3-scada-tank-level.png) | ![SCADA temperature control](assets/plc-scada-simulator/4-scada-temperature.png) |

---

## Relax — Your data is safe!

<p><a href="https://apps.microsoft.com/detail/9n4bplf2td95"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Relax - Your data is safe! from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/Relax](https://github.com/dsvakola/Relax)  
**Microsoft Store:** [Relax - Your data is safe!](https://apps.microsoft.com/detail/9n4bplf2td95) (free, Utilities & tools, 4.8 MB)  
**Version:** `2.1.1` • **Platform:** Windows 10 & 11 (64-bit)  
**Technology:** Tauri v2, Rust, TypeScript  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/Relax/blob/main/PRIVACY.md) • **Licence:** [NOTICE](https://github.com/dsvakola/Relax/blob/main/NOTICE.txt)

**Relax** keeps your important files safe on USB drives, external hard disks and other folders, simply and reliably, without the cloud. It compares two folders, shows every difference in a preview, and changes nothing until you click **Synchronize**. It never connects to the internet.

- **Four ways to back up:** *Update* (copy only new and changed files, delete nothing), *Mirror* (an exact copy), *Two-way* (keep two folders the same) and *Custom*.
- **Safe by design:** files are copied under a temporary name and renamed only when complete; deleted and replaced files go to the Recycle Bin or a versions folder; nothing is deleted when a source drive is missing or empty; free space is checked first.
- **Convenient:** saved backup jobs, scheduled runs (daily, weekly or at sign-in), filters, pause and cancel, and a log of every backup.
- **Fast:** a native Rust engine with a preview grid for hundreds of thousands of files.

---

## Reliable Download Manager

<p><a href="https://apps.microsoft.com/detail/9nqx7f6zjt1w"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Reliable Download Manager from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/reliable-download-manager](https://github.com/dsvakola/reliable-download-manager)  
**Microsoft Store:** [Reliable Download Manager](https://apps.microsoft.com/detail/9nqx7f6zjt1w) (free, Productivity, 8.3 MB)  
**Platform:** Windows 10 & 11 (64-bit); Linux (Flathub and Snapcraft) coming soon  
**Technology:** Tauri v2, Rust, TypeScript  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/reliable-download-manager/blob/main/privacy-policy.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/reliable-download-manager/blob/main/LICENSE)

**Reliable Download Manager** is a free download manager and accelerator with a small, familiar window. It downloads every file over **up to 32 connections** at once and never loses a download: after a pause, a network cut, a crash, a power failure or a restart, it continues exactly where it stopped.

- **Fast:** a connection that finishes early takes over half of the slowest part, so the end of a download never drags.
- **Never loses progress:** progress is saved every second, network drops are retried automatically, and unfinished downloads are brought back after a restart.
- **Catches links:** copy a download link anywhere and start it with one click.
- **Everything in one place:** a live view of every connection, speed limiter, exit/sleep/shut down when finished, queues and a scheduler, a site Grabber, categories, and light and dark themes.

| Main window | Progress with connection details |
|:---:|:---:|
| ![Reliable Download Manager main window](assets/reliable-download-manager/1-main-window.png) | ![Progress window](assets/reliable-download-manager/2-progress-details.png) |

---

## Saraswati — Scientific Calculator

**Repository:** [github.com/dsvakola/saraswati-calculator](https://github.com/dsvakola/saraswati-calculator)  
**Version:** `1.2.0` • **Platform:** Windows 10 & 11 (installer and portable EXE)  
**Technology:** Tauri v2, Rust, TypeScript  
**Licence:** GNU GPL v3.0

**Saraswati** is an advanced scientific calculator for Windows. It covers every mode of the Casio fx-991CW and adds what a PC does better: **34-digit precision (up to 100)**, 2D and 3D graphs, a spreadsheet, full history and memory, and complete keyboard control.

- **17 apps:** Calculate, Complex, Base-N, Matrix, Vector, Statistics, Distribution, Equation, Graph, 3D Graph, Table, Spreadsheet, Inequality, Ratio, Math Box, Units and Constants.
- **Exact maths:** fractions and surds are kept exact by a Rust maths engine.
- **Keyboard first:** `Ctrl+1 … Ctrl+9` open the apps, `Ctrl+K` searches everything, and typing `pi`, `sqrt` or `>=` turns into π, √ and ≥.
- **Safe data:** atomic saves, and damaged or cleared files are kept in a versions folder.

---

## VRA Intelligent Image Optimizer

**Repository:** [github.com/dsvakola/VRA-Intelligent-Image-Optimizer](https://github.com/dsvakola/VRA-Intelligent-Image-Optimizer) ([download from Releases](https://github.com/dsvakola/VRA-Intelligent-Image-Optimizer/releases))  
**Version:** `1.0.0` • **Platform:** Windows 10 & 11 (64-bit)  
**Licence:** [GNU GPL v3.0](https://github.com/dsvakola/VRA-Intelligent-Image-Optimizer/blob/main/LICENSE)

**VRA Intelligent Image Optimizer** turns big mobile-phone photos into small, sharp **WebP** images for fast-loading websites, without visible loss of quality. It is made for web designers and website owners who receive large photos from clients.

- **Any image in:** JPG, PNG, HEIC (iPhone), BMP, GIF, TIFF, AVIF and WebP.
- **Intelligent compression:** finds the best quality for each photo, aims for a target size (200 KB by default) and protects text, logos and sharp graphics.
- **Smart resizing and rotation:** limits the width (1900 px by default), never enlarges, and never leaves phone photos sideways.
- **Privacy and safety:** removes GPS and camera details, never changes the originals, and uploads nothing. Whole folders keep their structure, with website-friendly file names.

---

## VRAPress *(beta)*

**Repository:** [github.com/dsvakola/VRAPress](https://github.com/dsvakola/VRAPress)  
**Version:** `1.1.1` • **Platform:** Web server with PHP 8.x and MySQL or MariaDB  
**Licence:** [MIT](https://github.com/dsvakola/VRAPress/blob/main/LICENSE)

> **Beta:** VRAPress is still going through its security and reliability programme. Production use is not recommended yet.

**VRAPress** is an independent, lightweight content management system for creating and maintaining professional websites online. It is a focused CMS, not a WordPress clone, built around clear architecture, strong security and an uncluttered administration area.

- Pages and blog posts with drafts and publishing controls.
- Categories, comments, menus and media management, with a browser-based editor.
- Clean public URLs, metadata fields and the original Aurora design.
- A web installer, CSRF protection, prepared database queries and password hashing.

---

## VSA Morse Code Trainer

<p><a href="https://apps.microsoft.com/detail/9nbp8jk9jp5m"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get VSA Morse Code Trainer from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/VSA-Morse-Code-Trainer](https://github.com/dsvakola/VSA-Morse-Code-Trainer)  
**Microsoft Store:** [VSA Morse Code Trainer](https://apps.microsoft.com/detail/9nbp8jk9jp5m) (free, Education, 4 MB)  
**Version:** `0.7.8` • **Platform:** Windows 10 & 11 (64-bit)  
**Technology:** Tauri v2, Rust, TypeScript  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/VSA-Morse-Code-Trainer/blob/main/privacy-policy.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/VSA-Morse-Code-Trainer/blob/main/LICENSE)

> *Learn Morse code by ear, by key, by heart.*

**VSA Morse Code Trainer** teaches Morse code (CW) completely, not just as a translator. A student can start with zero knowledge and finish able to copy Morse by ear and send it cleanly with a key, and a teacher can follow a whole class offline. It was written by a licensed radio amateur as a gift to the ham community, with the look of an old telegraph office.

- **Learn:** an ITU-R M.1677 reference library with audio previews, and a ten-chapter fundamentals course with quizzes.
- **Practise:** a Koch-method ear trainer with Replay (Alt+R) and shortcuts that work anywhere on the page, straight-key and iambic-paddle sending practice with timing analysis, and listening drills including simulated radio contacts.
- **Prove it:** quizzes at every level and a printable completion certificate.
- **Tools:** text-to-Morse translator with WAV download, a WAV audio decoder, a binary translator, and a teacher's desk with class roster and practice sheets.

| Sending key | Koch ear trainer |
|:---:|:---:|
| ![Sending key](https://raw.githubusercontent.com/dsvakola/VSA-Morse-Code-Trainer/main/docs/screenshots/sending-key.png) | ![Koch ear trainer](https://raw.githubusercontent.com/dsvakola/VSA-Morse-Code-Trainer/main/docs/screenshots/koch.png) |

---

## VSA Science Animator *(coming soon)*

**Repository:** [github.com/dsvakola/VSA-Science-Animator](https://github.com/dsvakola/VSA-Science-Animator)

*Details of VSA Science Animator will be published here soon.*

---

## VSA Simulator

<p><a href="https://apps.microsoft.com/detail/9nqbwwfwwhn1"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get VSA Simulator from Microsoft"/></a></p>

**Repository:** [github.com/dsvakola/VSA-Simulator](https://github.com/dsvakola/VSA-Simulator)  
**Microsoft Store:** [VSA Simulator](https://apps.microsoft.com/detail/9nqbwwfwwhn1) (free, Education, 10.6 MB)  
**Platform:** Windows 10 & 11 (64-bit) • **Technology:** Tauri v2, Rust  
**Privacy:** [Privacy Policy](https://github.com/dsvakola/VSA-Simulator/blob/main/PRIVACY.md) • **Licence:** [GNU GPL v3.0](https://github.com/dsvakola/VSA-Simulator/blob/main/LICENSE)

**VSA Simulator** lets school and college students, researchers and hobbyists build a circuit on a virtual breadboard, load the program they wrote in the Arduino IDE, Keil or Thonny, and watch it run: LEDs glow, motors turn, displays show text, sensors respond, and parts that get too much current burn out. It runs your **real compiled program**, completely offline.

- **Boards:** Arduino Uno, Nano and Mega 2560, Raspberry Pi Pico W, ESP32 and ESP8266, with MicroPython built in.
- **Chips:** 8051/8052 (AT89C51/52, AT89S51/52) and ATmega8, ATmega16, ATmega32 and ATmega128, bare or on development boards.
- **Parts:** power supplies, resistors, switches, LEDs, 7-segment, LCD and OLED displays, sensors, motors, servos, relays, transistors and shift registers.
- **Learning:** 214 ready-made examples with circuits and commented code, live warnings that teach, and a built-in User Guide.

---

## 🔜 More Coming Soon

- **Vidyasagar OS** — operating systems and low-level systems.
- **Pixel Lock** and other mobile utilities.
- **AshtaLakshmi Billing Software**, **VRA Academy Manager** and **ExamSphere** — institutional and business management.

---

## ⚖️ Licence & Copyright

Catalogue and branding © 2026 **Prof. Dattaraj S. Vidyasagar & Prof. Yash D. Vidyasagar**, for **Vidyasagar Academy**. Each application is governed by its own licence, as given in its repository.

Developed by **Prof. Dattaraj S. Vidyasagar & Prof. Yash D. Vidyasagar**, for **Vidyasagar Academy** · [vsa.edu.in/software](https://vsa.edu.in/software/) · [softinquiry@vsa.edu.in](mailto:softinquiry@vsa.edu.in)
