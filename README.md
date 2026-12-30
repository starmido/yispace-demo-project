# CircleChatDemo®

Chat App User & Admin Guide — a sample DITA documentation project 123

## 📖 About This Project

**CircleChatDemo®** is a fictional team-messaging desktop application used as the subject of this sample DITA documentation project. The project demonstrates real-world DITA authoring patterns including conditional filtering, content reuse, key references, and multi-platform task authoring.

The application lets users create named *Talks* (persistent chat rooms), exchange direct messages, share files, react with emoji, and manage their account — all from a cross-platform desktop client available on Windows, macOS, and Linux.

## 📁 Project Folder Structure

```
├── circle-chat.ditamap        — root DITA map (TOC + key definitions)
├── README.md                  — this file
├── topics/                    — concept, reference, troubleshooting and glossary topics
├── tasks/                     — installation, account and user management procedures
├── reusables/                 — shared/conref content fragments
├── filters/                   — DITAVAL conditional filtering files
├── classification/            — subject scheme (allowed audience values) and topic categories
├── links/                     — relationship table (related links between topics)
├── images/                    — screenshots and graphics
├── .contentfusion/            — publishing deliverables (ditaProject.xml)
└── .agents/skills/            — AI assistant skill for this project
```

## ⚙️ DITA Features Demonstrated

### Conditional Filtering (DITAVAL)

Topics are tagged with the `audience` attribute and filtered at publish time using two DITAVAL profiles:

#### 🔧 administrator.ditaval

Includes administrator-only content (system requirements, installation, user management) and excludes end-user-only topics.

#### 👤 enduser.ditaval

Includes end-user-facing content (getting started, UI, keyboard shortcuts) and excludes administrator-only topics.

### Content Reuse (conref)

Shared content fragments live in the `reusables/` folder and are pulled into multiple topics via DITA `conref` attributes, avoiding duplication:

- `r_common_notes.dita` — product introduction, password requirements, network port list, proxy note
- `r_installation.dita` — uninstall advice (reused by all three platform installation tasks), installation result and proxy
  post-requisite

### Key References (keyref)

The DITA map defines the following keys, allowing topic content to reference them symbolically rather than hard-coding values:

- **product** — Resolves to the product name **CircleChatDemo®**. Used throughout topics via `<keyword keyref="product"/>`.
- **download_site** — External link to `https://circlechat.example.com` — the product download page.
- **account_portal** — External link to `https://circlechat.example.com/account` — the account management portal.
- **support_site**, **installation-label**, **configure-label** — the support site link and two UI labels.
- **gl_talk** — the glossary entry of *talk*, linked from the product introduction with `<term keyref="gl_talk">`.

### Relationship Table (reltable)

`links/relationship_table.ditamap` declares which topics are related, so the topics themselves carry no
hard-coded links. Publishing adds a *Related information* list to every topic in a row, pointing to the
other topics of that row. Its rows connect:

- the installation overview, the three platform installation tasks (linked to each other too, through a
  `collection-type="family"` cell), system requirements and troubleshooting
- getting started, account management, keyboard shortcuts and settings
- account management and the administrator-only user management — the User guide filters that topic
  out, and the link to it disappears with it

### Topic Types

- **Concept** — background and explanatory content (Getting Started)
- **Task** — step-by-step procedures (platform-specific installation, account and user management)
- **Reference** — look-up information (system requirements, settings, keyboard shortcuts, release notes)
- **Troubleshooting** — problems, causes and remedies (Troubleshooting)
- **Glossary** — the terms of the application (Glossary)
- **Topic** — overviews and screen descriptions (Installation, UI, the two screens)

## Publishing

`.contentfusion/ditaProject.xml` defines four deliverables: the **Admin** and the **User** guide, each to
WebHelp and PDF, filtered by `filters/administrator.ditaval` and `filters/enduser.ditaval`, each to its own
output folder.

- **Content Fusion**: publish them from the **Deliverables** view.
- **Oxygen XML Editor**: the project has four transformation scenarios for `circle-chat.ditamap`, using the
  same filters: **User Guide - WebHelp Responsive** (the default), **User Guide - PDF**, **Admin Guide -
  WebHelp Responsive** and **Admin Guide - PDF**. Run them from the **Configure Transformation Scenarios**
  dialog; the output goes to `out/`.

## Try it

- **Compare the two guides.** Publish the User and the Admin WebHelp. Only the Admin guide has System
  Requirements, Installation, Managing Users and the Network settings; only the User guide has the
  Application UI and Keyboard Shortcuts. *Getting Started* and *Troubleshooting* are in both, each showing
  the steps of its own reader.
- **Rename the product.** Change the `product` key in `circle-chat.ditamap`: every topic picks up the new
  name.
- **Edit reused content.** Change `uninstall_advice` in `reusables/r_installation.dita`: the three
  installation tasks show the new text.

## Ask the AI

The project skill `.agents/skills/project-conventions/` teaches the AI assistant the conventions of
this project. Ask for example:

- Where should I add a procedure for exporting a chat history?
- Make this paragraph visible only in the Admin guide.
- Check that every topic is in the map and uses only declared audience values.
