# Roadmap

Each row is one OpenSpec change with one GitHub issue. Changes in the same wave can run in parallel. Issues hold the current scope and status; this page shows the order.

Stage 1 follows an approved design. Later stages settle their open questions in each change's brainstorm.

## Stage 1: macOS core

| Wave | Change | Result | Depends on |
|---|---|---|---|
| 0 | `repo-scaffold` | Set up the Rust workspace, tasks, hooks and CI | – |
| 0 | `latency-experiment` | Measure video latency over iroh, WebSocket and WebCodecs | – |
| 1 | `wire-protocol` | Versioned messages between controller and host | `repo-scaffold`, `latency-experiment` |
| 1 | `machine-identity` | Host key, controller key, Keep this ID and Rotate | `repo-scaffold`, `latency-experiment` |
| 1 | `access-approval` | Approval rules, approved controllers and session takeover | `repo-scaffold`, `latency-experiment` |
| 1 | `macos-app-bundle` | App bundle, stable local signing and macOS permissions | `repo-scaffold`, `latency-experiment` |
| 2 | `peer-network` | Connect two machines over iroh with approval and relay settings | `wire-protocol`, `machine-identity`, `access-approval` |
| 2 | `screen-video` | Capture displays and encode video in hardware on macOS | `wire-protocol`, `macos-app-bundle` |
| 2 | `input-injection` | Mouse and keyboard injection on macOS | `wire-protocol`, `macos-app-bundle` |
| 2 | `clipboard-text` | Text clipboard access on macOS | `wire-protocol`, `macos-app-bundle` |
| 3 | `host-session` | Run a remote control session on the host | `peer-network`, `screen-video`, `input-injection`, `clipboard-text` |
| 3 | `local-viewer-server` | Local viewer server, its protection and browser launch | `peer-network` |
| 4 | `viewer-page` | Browser page to see and control the remote machine | `local-viewer-server`, `host-session` |
| 4 | `app-control` | Single app instance and command line | `host-session`, `local-viewer-server` |
| 5 | `main-window` | Main window, approval dialog and menu bar icon | `app-control` |
| 6 | `settings-window` | Settings for ID, relays and approved controllers | `main-window` |
| 7 | `stage-1-acceptance` | Verify stage 1 end to end and document it | `viewer-page`, `settings-window` |

## Stage 2: macOS daily use

| Wave | Change | Result | Depends on |
|---|---|---|---|
| 8 | `audio-stream` | Hear the remote computer | `stage-1-acceptance` |
| 8 | `file-transfer` | Send files in both directions | `stage-1-acceptance` |
| 8 | `virtual-display` | Create virtual displays on macOS | `stage-1-acceptance` |
| 8 | `adaptive-quality` | Adaptive quality, Data Saver and codec choice | `stage-1-acceptance` |
| 8 | `session-stats` | Connection statistics and Copy for AI | `stage-1-acceptance` |
| 8 | `swap-modifier-keys` | Swap Ctrl and Cmd | `stage-1-acceptance` |
| 8 | `reverse-control` | Reverse the direction of control | `stage-1-acceptance` |
| 8 | `wide-color` | Accurate Display P3 color | `stage-1-acceptance` |
| 8 | `ui-localization` | Translate the app and viewer | `stage-1-acceptance` |
| 9 | `rich-clipboard` | Copy and paste images and files | `file-transfer` |
| 9 | `match-screen` | Match the remote display to the viewer window | `virtual-display` |

## Stage 3: macOS system integration

| Wave | Change | Result | Depends on |
|---|---|---|---|
| 8 | `signed-release` | Signed and notarized macOS releases | `stage-1-acceptance` |
| 8 | `wake-on-lan` | Wake a sleeping computer | `stage-1-acceptance` |
| 9 | `launch-at-login` | Start when the user logs in | `signed-release` |
| 9 | `self-update` | Update from inside the app | `signed-release` |
| 9 | `remote-unlock` | Unlock a locked Mac remotely | `signed-release` |

## Stage 4: Windows

| Wave | Change | Result | Depends on |
|---|---|---|---|
| 8 | `windows-app-shell` | Windows app, tray icon and settings | `stage-1-acceptance` |
| 9 | `windows-video` | Screen capture and hardware encoding on Windows | `windows-app-shell` |
| 10 | `windows-input-clipboard` | Input and clipboard on Windows | `windows-app-shell`, `rich-clipboard` |
| 10 | `windows-virtual-display` | Virtual displays and match screen on Windows | `windows-video`, `match-screen` |
| 10 | `windows-hdr` | HDR10 streaming from Windows | `windows-video`, `wide-color` |
| 10 | `windows-release` | Installer, updates, startup and Wake-on-LAN on Windows | `windows-app-shell`, `self-update`, `launch-at-login`, `wake-on-lan` |
| 11 | `windows-audio-transfer` | Audio and file transfer on Windows | `windows-video`, `windows-input-clipboard`, `audio-stream` |
| 11 | `windows-secure-desktop` | UAC, lock screen and Ctrl+Alt+Del | `windows-video`, `windows-input-clipboard`, `windows-release` |

## Stage 5: Linux Wayland

| Wave | Change | Result | Depends on |
|---|---|---|---|
| 8 | `linux-app-shell` | Linux app, user service and settings | `stage-1-acceptance` |
| 9 | `linux-video` | Screen capture and encoding on Linux | `linux-app-shell` |
| 10 | `linux-input-clipboard` | Input and clipboard on Linux | `linux-app-shell`, `rich-clipboard` |
| 10 | `linux-virtual-display` | Virtual displays and match screen on Linux | `linux-video`, `match-screen` |
| 10 | `linux-release` | Packages, updates and Wake-on-LAN on Linux | `linux-app-shell`, `self-update`, `wake-on-lan` |
| 11 | `linux-audio-transfer` | Audio and file transfer on Linux | `linux-video`, `linux-input-clipboard`, `audio-stream` |

## Stage 6: Phones and tablets

| Wave | Change | Result | Depends on |
|---|---|---|---|
| 8 | `touch-access-decision` | Decide how phones and tablets connect | `stage-1-acceptance` |
| 9 | `touch-viewer` | Control a computer by touch | `touch-access-decision` |
