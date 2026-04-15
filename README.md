web-notes-extension/
│
├── src/
│ ├── background/
│ │ └── service-worker.ts # Handles extension lifecycle, hotkeys, and storage sync
│ ├── content/
│ │ ├── index.tsx # Content script entry point (mounts panel into Shadow DOM)
│ │ └── App.tsx # Main UI root (Tabs, Note Editor, Checklist)
│ ├── components/
│ │ ├── NoteEditor.tsx # Text area with basic formatting controls
│ │ ├── Checklist.tsx # Interactive checklist manager
│ │ └── UrlTabs.tsx # Domain vs. Sub-URL navigation tabs
│ ├── utils/
│ │ ├── storage.ts # Chrome storage wrapper helpers (Typed CRUD)
│ │ └── urlParser.ts # URL normalizer & path classifier
│ └── styles/
│ └── tailwind.css # Tailwind directives scoped to shadow DOM
│
├── public/
│ ├── manifest.json # Extension manifest (v3 config, permissions)
│ └── icons/ # Extension toolbar icons (16x16, 48x48, 128x128)
│
├── package.json # Dependencies & build scripts
├── tsconfig.json # TypeScript configuration
└── tailwind.config.js # Tailwind CSS configuration

**A. LOGICAL WORKFLOW AND CODE/COMPONENTS OVERVIEW**
Here is how the core files and architectural components of the Web Notes Companion browser extension work together to form a fully functional, integrated application:

1. Architectural Connection & Integration Flow
   Plaintext

[ Browser Window / Active Webpage ]
│
▼ (User presses Hotkey or Extension Icon)
[ Background Service Worker ] ──(Broadcasts State / Manages Commands)
│
▼ (Injects dynamically or active per tab)
[ Content Script (`content/index.tsx`) ]
│
├─► [ Shadow DOM Boundary ] (Protects UI from website CSS bleeding)
│ │
│ └─► [ React / Tailwind UI Root (`App.tsx`) ]
│ │
│ ├──► [ UrlTabs.tsx ] (Classifies Domain vs Sub-URL notes)
│ ├──► [ NoteEditor.tsx ] (Rich text formatting area)
│ └──► [ Checklist.tsx ] (Interactive list items)
│
└─► [ Storage Wrapper (`utils/storage.ts`) ]
│
▼ (Debounced persistence)
[ `chrome.storage.local` ] (Saves data locally per URL/Domain key)

2.  File-by-File Breakdown & Integration
    ⚙️ Core Configuration & Extension Setup

        public/manifest.json: The blueprint of the extension. It configures Manifest V3 rules, declares required permissions (storage, activeTab), defines hotkey shortcuts (chrome.commands), and registers the background service worker and content scripts.

        src/background/service-worker.ts: The background brain. It listens for extension installation events, handles global keyboard shortcuts (toggling the side panel), and coordinates cross-tab messaging if configuration changes need to sync.

💉 The Injection & UI Layer

    src/content/index.tsx: The entry point injected directly into web pages. It creates an isolated container element, attaches a Shadow DOM (attachShadow({ mode: 'open' })), and mounts the React/Tailwind application inside it.

        Why? The Shadow DOM guarantees that the target website's CSS styles can't accidentally deform your note panel, and vice versa.

    src/content/App.tsx: The central UI container orchestrating state management. It reads the current page's location (window.location) and passes it down to the child tabs and editors.

🧩 UI Components

    components/UrlTabs.tsx: Analyzes the active webpage and allows users to toggle between Domain-wide notes (available across all subpages of a site) and Exact URL notes (specific to the exact sub-path).

    components/NoteEditor.tsx: Provides the text area with basic formatting triggers (bold, italic, code styling).

    components/Checklist.tsx: Manages interactive task list items bound to the current page's note structure.

🛠️ Utility & Storage Logic

    utils/urlParser.ts: Normalizes raw URLs by stripping out tracking clutter (like utm_source parameters) so notes remain correctly attached to the core page or domain regardless of referral links.

    utils/storage.ts: Acts as a type-safe abstraction wrapper around chrome.storage.local. Whenever a user modifies text or checks off an item, changes are debounced and safely saved locally under keys mapped to the normalized domain/URL

## IMPLEMENTATION ROADMAP OVERVIEW

Here is the logical, step-by-step roadmap to set up, build, test, and publish the Web Notes Companion browser extension — from blank repository to store submission.

Phase 1: Repository & Toolchain Setup

Start by establishing a clean Git workspace and configuring TypeScript, Tailwind CSS, and your bundler so builds are fast and reproducible.

    Initialize Git & Ignore Artifacts: Create the repository, add a .gitignore excluding node_modules/, build outputs (dist/), and local environment/editor files, and record your initial skeleton commit.

    Configure Node, TypeScript & Bundler: Install your UI/styling dependencies, TypeScript types (@types/chrome), and bundler configuration (package.json, tsconfig.json, tailwind.config.js). Ensure separate entry points are defined for the background service worker and the content script UI.

    Prepare Extension Metadata & Icons: Draft public/manifest.json using Manifest V3 with least-privilege permissions (storage, activeTab), commands for your toggle shortcut, and placeholder or final toolbar icons in public/icons/.

Phase 2: Data & URL Foundation (Before UI)

Build the non-UI core first so your components have predictable types and normalized keys from day one.

    Define Data Schemas & URL Normalization (src/utils/urlParser.ts): Design functions that parse window.location, strip tracking query parameters (utm_*), extract the root domain, and classify domain-level vs. exact sub-URL scopes cleanly.

    Build Typed Storage CRUD (src/utils/storage.ts): Create a wrapper around chrome.storage.local with TypeScript interfaces for domain notes, sub-URL notes, checklists, tags, and optional cloud sync hooks. Include debounced writes so rapid typing or toggling checklist items does not thrash storage.

Phase 3: Background Lifecycle & Hotkey Wiring

Wire up the background worker so triggering the panel works reliably across tabs and browser sessions.

    Register Commands & Lifecycle Events (src/background/service-worker.ts): Handle chrome.runtime.onInstalled initialization and listen to chrome.commands.onCommand (and toolbar clicks if desired) to message the active tab's content script to toggle the panel.

    Coordinate Cross-Tab & Sync State: Route state or storage change notifications cleanly if multiple tabs or optional cloud sync mechanisms are active.

Phase 4: Shadow DOM Injection & UI Shell

Isolate your UI from host page styles before adding rich interactive controls.

    Mount Inside a Shadow DOM (src/content/index.tsx): Create a dedicated host element on the page, attach an open Shadow DOM, inject your compiled src/styles/tailwind.css inside that shadow root, and mount App.tsx so website CSS cannot break your panel.

    Build the Root Panel & Navigation (src/content/App.tsx, src/components/UrlTabs.tsx): Implement floating panel visibility state, drag/dock behavior if planned, SPA URL-change detection (pushState/history/hash listeners), and tabs switching between Domain notes and Sub-URL notes.

Phase 5: Note Editing, Checklists & Polish

Layer in the actual note-taking capabilities once the panel mounts and switches URL contexts properly.

    Implement NoteEditor.tsx: Build the text area with basic formatting controls (such as bold, italic, and inline/block code) plus tags or saved URLs, wired to debounced saves in storage.ts.

    Implement Checklist.tsx: Add interactive checklist creation, toggling, editing, and deletion tied to the active domain or sub-URL record.

    Verify Edge Cases: Test on heavy Single Page Applications (SPAs), pages with strict styling or complex layouts, and browser restarts to confirm persistence and shortcut reliability.

Phase 6: Packaging, Store Submission & Publishing

Once local unpacked testing passes end to end, prepare the release build for distribution.

    Run a Clean Production Build: Compile TypeScript, bundle assets, verify manifest.json paths and permissions match the built output, and package the distribution folder/archive.

    Complete Developer Store Requirements: Register your developer account (such as the Chrome Web Store or Firefox Add-ons), write a clear privacy policy explaining local storage and any optional cloud sync, justify requested permissions, and prepare store screenshots and descriptions.

    Submit for Review & Tag Release: Upload the build, respond to any review notes if flagged, and tag the release version in your Git repository.
