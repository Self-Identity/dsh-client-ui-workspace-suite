# dsh-client-ui-workspace-suite

[中文](README.md) | [English](README.en.md)

[![npm](https://img.shields.io/npm/v/dsh-client-ui-workspace-suite.svg)](https://www.npmjs.com/package/dsh-client-ui-workspace-suite)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Workspace suite for the DSH Web client: an explorer-style picker, a nested workspace tree, a per-workspace overview page, and a root-level conversation workspace menu.

> Target host: `@deepseek-ai/dsh-desktop-runtime 0.3.0-rc.4` · renderer-only bundle (no host tools, no network requests)

## Screenshots

### Multi-level workspace list

Workspaces nest by directory hierarchy; sessions and sub-workspaces form one tree, each row shows its latest activity time, and one control collapses every sub-workspace.

![Multi-level workspace list](https://raw.githubusercontent.com/Self-Identity/dsh-client-ui-workspace-suite/master/src/assets/workplace-list-view.png)

### Workspace picker

An explorer-style picker: browse level by level, create a sub-folder inline, type a path, check a hierarchy, then choose which workspace to enter.

![Workspace picker](https://raw.githubusercontent.com/Self-Identity/dsh-client-ui-workspace-suite/master/src/assets/workplace-select-window-view.png)

### Workspace overview page

One workspace's overview: subtree token totals with a per-model split, the fully expanded session tree, turn jumps, the dependencies/environment card and the README.

![Workspace overview page](https://raw.githubusercontent.com/Self-Identity/dsh-client-ui-workspace-suite/master/src/assets/workplace-overview-page-view.png)

## Modules

Four independently switchable modules, enabled by default. Each can be turned off in **Plugins → Configure** to return to the shipped behaviour.

| Pain point | What the plugin does | Switch |
|---|---|---|
| The directory picker is a native dialog: no hierarchy, no folder creation | Explorer-style picker: browse level by level, create a folder inline, type a path, then choose which workspace to enter | `modulePicker` |
| The workspace list is flat, so monorepo sub-projects blur together | Nested workspace tree: folder hierarchy, collapse all, inline session creation, cascade delete | `moduleTree` |
| No way to see what a workspace contains or how many tokens it has spent | Workspace overview: subtree token totals with per-model detail, fully expanded session tree, turn jumps, dependencies card, README | `moduleOverview` |
| The conversation workspace menu lists every `src` / `lib` sub-folder | Root-level only; when the chosen item has registered sub-workspaces, ask which one to start in | `moduleHeroMenu` |

### 1. Explorer-style picker

- Both entry points (`Add workspace` in the hero, `＋ Add` in the sidebar) open it.
- Tree: click a row to expand or collapse; double-click or click the checkbox to pick; picking a folder expands it automatically.
- **Inline folder creation**: hover the `＋` at the end of a row, type a name, press `Enter` (or click elsewhere). Empty names are refused; duplicates are reported inline.
- **Path input**: paste an absolute path and press `Enter`; the ancestor chain is expanded only down to that level and focused.
- **Nestable selection**: a new pick must be comparable with the current selection (ancestor, descendant or sibling). Siblings pull in their common parent but never the whole drive root.
- **Drive roots are not selectable**: a partition root (e.g. `F:\`) can only be expanded for browsing; its checkbox is disabled, double-click/Enter never selects it, and typing it as a path is refused.
- After confirming, choose which workspace to enter; the root is selected by default and `Skip` only registers the selection.

### 2. Nested workspace tree

- Workspaces nest by their nearest registered ancestor directory; the order inside a level is folder icon → parent workspace → parent sessions → sub-workspaces.
- Pin / unpin reorders a session to the top of its workspace with a 180ms FLIP animation that respects `prefers-reduced-motion`.
- The collapse button next to the search field folds every sub-workspace; the state persists.
- Rows are `role=treeitem` with `aria-expanded`, so the tree is keyboard navigable.
- Deleting a workspace cascades from the deepest level until the subtree is clean, and reports what refuses to go.
- Ungrouped sessions form their own section at the end of the list: a hairline divider plus a small section header, not a fake workspace row.

### 3. Workspace overview

Entry: workspace row → **More** → **Workspace overview**.

- Header: folder icon, name, absolute path, and the token total of the workspace **and all its sub-workspaces** (hover for the per-model split).
- Fully expanded session tree; token numbers appear here only.
- Dependencies card (optional): one directory listing plus fixed probes for `package.json`, `tsconfig.json`, `Dockerfile` and `.nvmrc`. It never recurses and never reads lockfiles.
- Recent turns per session, linked back into the session.
- Root `README.md` rendered by the plugin's own lightweight Markdown renderer (no HTML injection; `javascript:` links are not clickable).

### 4. Conversation workspace menu

- Lists root-level workspaces only.
- Choosing an item that has registered sub-workspaces asks which one to start the session in.
- `Add workspace` is pinned to the top and opens the explorer-style picker.

## Settings

| Group | Keys |
|---|---|
| Modules | `modulePicker`, `moduleTree`, `moduleOverview`, `moduleHeroMenu` |
| Picker | `pickerDepth` (levels expanded on open, 0 = current level only) |
| Workspace list | `treeMaxHeightPct`, `treeScroll`, `collapseAllByDefault`, `includeArchived`, `includeSubagent` |
| Overview | `showTokens`, `showTurns`, `showEnv`, `readme`, `readmeMaxHeightPct` (15–90) |
| Appearance | `scrollbarWidth` (4–20px, default 8px) for this plugin's own scroll areas |

The scrollbar width chain is `--suite-scrollbar-width` → the global `--dsh-scrollbar-width` → 8px, so it follows `dsh-client-ui-thick-scrollbar` when that plugin is installed.

## Boundaries

### What it takes over

| Kind | Target | Note |
|---|---|---|
| Slot (shadow) | `sidebar.workspaces` (priority `-100`) | Replaces the whole workspace list |
| Slot (shadow) | `conversation.hero.workspace` (priority `-1`) | Replaces the conversation workspace menu |
| Slot (placeholder) | `sidebar.workspaces.directoryFlow`, `conversation.hero.workspace.directoryFlow`, `workspace.picker.directoryFlow` | The add-workspace dialog seats (the third is the seat of the reusable workspace picker added in 0.3.0) |
| Composition row | `directory-picker` disabled; only the browse backend is mounted by this package's host half once the seam is free (browser surfaces are always-registered in the web-app bundle since 0.3.0) | See below |

### How the picker backend is pinned

The shipped `directory-picker` row is the **adaptive chooser** (`dsh-host-directory-picker-auto`): at boot it samples the host situation. Since 0.2.3-alpha.3 / 0.3.0 it mounts only its resolved Host backend as a dynamic Loader entry and advertises the choice through the page global `__DSH_DIRECTORY_PICKER_BACKEND__`; both browser surfaces (`directory.browser.web` / `directory.browser.native`) are **always-registered Component Factories** in the web-app bundle, and the chooser's browser half fills the directoryFlow holes based on that advertisement. A desktop loopback Host resolves to `native` (system dialog only, no listing), while this plugin's in-app explorer needs the browse backend's `list` / `createDirectory`. The adaptive row therefore stays disabled, and this package's host half (`lib/index.js`) mounts only `@deepseek-ai/dsh-host-directory-picker-browse` once `ctx.directoryPicker` is free — it does **not** mount `@deepseek-ai/dsh-client-ui-directory-picker-browse` any more: 0.3.0 already registers its factories, so a second mount would duplicate them.

The backend cannot be a static patch row: on a live enable the loader creates the new row and disables the chooser row in the same update, while the dynamically mounted backend's unregistration is asynchronous — a statically inserted browse row would register the same `directoryPicker` service before that finishes and fail with `service "directoryPicker" has been registered at <NativeDirectoryPicker>`. Mounting after the seam is free keeps both a cold boot and a live enable green; disabling the bundle unmounts this backend first and restores the adaptive chooser.

### Global side effect: the native directory dialog disappears

The directory-picker service is mutually exclusive: the `native` backend offers the system dialog but cannot list directories, while the `browse` backend lists directories but has no dialog. To build the in-app explorer, this bundle pins the service to `browse`. Therefore, while the bundle is enabled, no part of the application opens the system directory dialog. Switching off the picker module does **not** restore it — the browse backend is still composed. Disable (or uninstall) the whole bundle and restart to get the system dialog back.

### What it does not do

- It does not modify session content, model behaviour or any network request.
- It does not write files, except creating a sub-folder when you explicitly press `＋`.
- It does not read the contents of your project files: the overview reads only `README.md`, and the dependencies card reads only the four files above. Directory listings carry names, not file contents.
- It does not move sessions between workspaces: a session belongs to the `cwd` it was created with, and the host exposes no API to reassign it.
- It never registers a drive/partition root as a workspace; on startup an accidental root workspace with no sessions is removed automatically, and the workspaces that were nested under it appear as independent entries again.

### Known limitations

1. **Host contracts**: slot ids, primitive names, composition row ids and service methods come from the client implementation. A client upgrade may change them.
2. **Conflicts**: several shadow registrations on the same slot compete by priority (`-100` / `-1` here). Only one wins.
3. **Preferences are browser-local**: `dsh-workspace-suite.settings.v1` and the boot record `dsh-workspace-suite.boot` live in `localStorage`; changing machines or clearing storage resets them.
4. **Not affiliated with DeepSeek**: this is a community plugin, not an official package.

## Install

1. Client sidebar → **Plugins** → **Add plugin**.
2. Enter `dsh-client-ui-workspace-suite@1.3.0` (or choose the local source directory).
3. **Install** → **Enable now**; restart the client if it says the change takes effect on the next start.
4. The card must read **Enabled / Mounted**. The workspace list then switches to the tree view.

Enabling the bundle disables the shipped `directory-picker` row (see Boundaries); disabling the bundle restores the native dialog.

## Compatibility

Verified against `@deepseek-ai/dsh-desktop-runtime 0.3.0-rc.4` (`engines.dsh` is `^0.3.0-rc.4`; clients still on 0.2.x should install 1.2.6):

| Contract | Status |
|---|---|
| Platform seeds `react` (React 19 since 0.2.3-alpha.2), `@deepseek-ai/dsh-client-store`, `@deepseek-ai/dsh-client-ui-primitives` | Present; the plugin uses no React 19 removed APIs |
| Slots `sidebar.workspaces`, `sidebar.workspaces.directoryFlow`, `conversation.hero.workspace`, `conversation.hero.workspace.directoryFlow`, `workspace.picker.directoryFlow` (new in 0.3.0) | Present; all three directoryFlow seats are occupied by this package (priority `-1`) |
| Composition row `directory-picker` (`@deepseek-ai/dsh-host-directory-picker-auto`) | Present; once disabled, this package's host half mounts only the `dsh-host-directory-picker-browse` backend (since 0.3.0 both browser surfaces are always-registered Factory rows in the web-app bundle and are no longer mounted here) |
| Directory-picker seam `@deepseek-ai/dsh-host-directory-picker` (`ctx.directoryPicker` service base) | Backends register as subclasses; the host half mounts by seam availability instead of registering the service itself |
| `workspace-files` row (`remote.workspaceFiles`) | Present; used by the README card and dependencies card |
| Primitives `Menu` (portaled lists) / `MenuItemButton` / `Modal` / `HoverCard` / `MarkdownText` / `Tooltip` and the icons | Present; missing primitives fall back to built-in renderers. `Menu` positions with CSS anchor positioning (`anchorRef` / `anchorPoint`) |
| Services `slots` / `locale` / `sessions` / `workspaces` / `uiWorkspace` / `layout` / `remote` | Present; every call goes through a tolerant wrapper |
| `directoryPicker` service and `plugins.bundle.config` / `plugins.row.config` slots | Present; enabling and disabling the bundle both apply live, without a restart |
| Factory / list row roots and `data-slot-*` wrappers added to slot rendering (0.2.3-alpha.2) | This plugin writes no cross-slot direct-child selectors; verified unaffected |

After a client upgrade, rebuild and run the test suite before assuming a contract is still valid.

## Troubleshooting

The browser half writes its boot progress into `localStorage` under `dsh-workspace-suite.boot` (ASCII JSON, last three failures kept).

| Record | Meaning |
|---|---|
| `apply-ok` / `registered` | Host row applied, registrations complete |
| `services-at-apply` | A service was not ready at apply time; it self-heals on first use |
| `overview-failed` | The overview page failed to render; the page shows a failure card |
| `factory-failed` / `entry-inert` | The browser half failed to load; the plugin degrades to a no-op |

Common causes: the client was not restarted; the package is missing from `dsh.profile.bundles`; another plugin shadows the same slot; the client upgrade moved a path.

> If the Plugins page still shows the 1.2.0-era failure `(@deepseek-ai/dsh-host-directory-picker-browse): Error: service "directoryPicker" has been registered at <NativeDirectoryPicker>`, that was a live enable racing the old static pair. 1.2.1 mounts the pair only after the seam is free; upgrade to 1.2.1 and restart the client once to clear the stale failure state.
>
> If a menu appears in the window's bottom-right corner: the menu's anchor (the "More" button) lives in a strip that is rendered only while the row is hovered, so moving into the portaled menu hides the anchor and the list falls back to the CSS default corner. Since 1.2.3 the strip stays rendered while its menu is open (and the row time stays hidden), so the anchor no longer disappears.

## Development

```powershell
node tools/build.mjs          # assemble lib/client.js from src/*.js
node --check lib/client.js
npm test                      # manifest / styles / host / util / i18n / smoke
node tools/release.mjs --check
```

`src/` is assembled in file-name order (`00-` → `90-`); every file except `10-i18n.js` must stay pure ASCII (the build enforces it). The browser half must not import any `@deepseek-ai/*` package: capabilities arrive through `ctx` and the seat props, and only platform module seeds are resolved.

## Uninstall

1. Plugins → this bundle → **Disable** (or uninstall) → restart. Disabling the bundle also withdraws the composition patch, so the native directory dialog returns.
2. Optionally clear `dsh-workspace-suite.settings.v1` and `dsh-workspace-suite.boot` from `localStorage`.

## License

MIT. Not affiliated with DeepSeek.
