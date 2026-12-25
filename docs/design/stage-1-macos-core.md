# iroh-remote: Stage 1 design (macOS core)

Status: approved by the owner on 2026-12-25.

Items marked **[call]** were chosen by the author, not requested by the owner.

## Intent

A lightweight remote desktop with the features of [TailRemote](https://github.com/LewisOrton/tailremote), connected by [iroh](https://github.com/n0-computer/iroh) instead of Tailscale. There are no accounts and no device management: a machine has a node ID, and another machine uses that ID to connect.

Two uses drive the design **[call: inferred, not stated by the owner]**: helping someone on any machine quickly, and reaching your own machine from elsewhere.

"Node ID" is the user-facing name for iroh's `EndpointId`.

## Goals

- One small macOS app that can both be controlled and control others.
- A random node ID on each launch, with an option to keep it.
- Unknown controllers need approval at the controlled machine. Approved ones connect without asking.
- Direct connections when possible, relayed ones otherwise, with the current path visible.
- Hardware-encoded video up to 120 fps where the display and the link allow it.
- Connection, access and viewer code that Windows and Linux can reuse.

## Non-goals for stage 1

Everything assigned to later stages in the parity table, plus Intel Macs **[call]**.

Stage 1 is for local builds with a stable local signing identity, not for handing to other people **[call]**. Helping someone on their own machine becomes practical with the signed, notarized release in stage 3.

## Anti-goals

- Knowing a node ID must never be enough to get in.
- No Electron, Tauri, bundled browser or third-party UI framework.
- No code copied from TailRemote (AGPL-3.0). It is a behavior reference only.

## Roadmap and parity

Stage 1 is designed here. Later stages are designed per change; see [roadmap.md](roadmap.md). Parity means equivalent user-visible behavior.

| Capability | Stage |
|---|---|
| iroh connection, approval, approved list, settings | 1 |
| HEVC/H.264 hardware video, up to 120 fps | 1 |
| Mouse, keyboard, text clipboard, display selection | 1 |
| Fullscreen, fit/actual size, special-key buttons | 1 |
| CLI | 1 |
| Audio | 2 |
| File transfer, image and file clipboard | 2 |
| Virtual displays, match screen | 2 |
| Full adaptive quality, Data Saver, codec choice, stats overlay, Copy for AI | 2 |
| Swap Ctrl/Cmd, reverse control direction, wide color, localization | 2 |
| Remote unlock, Wake-on-LAN, launch at login, updates, signed releases | 3 |
| Windows, including UAC, Ctrl+Alt+Del and HDR10 | 4 |
| Linux Wayland, matching TailRemote's Linux feature set | 5 |
| Phones and tablets, touch input | 6 |

Replaced rather than matched: Tailscale and LAN/VPN modes, and the tailnet machine list. Wake-on-LAN from another network needs an awake iroh-remote peer on the target's network.

## Constraints

- Rust. macOS 13.0 or later, Apple Silicon **[call: same floor as TailRemote]**.
- `iroh` 1.7, default features off, `tls-ring` on.
- Size: a probe with iroh and an AppKit window was 3.2 MB, 1.9 MB zipped. Target at most 3 MB zipped for stage 1; explain any excess **[call]**.
- iroh's default public relays are rate-limited and intended for development and hobby use. Relayed sessions may be slow, which is why custom relay URLs are supported.
- Screen Recording and Accessibility permission are granted to a code signature. Development builds need one stable local signing identity, or macOS asks again after rebuilds.

## Approaches considered

| Approach | Trade-off | Outcome |
|---|---|---|
| Rust core, small AppKit window, viewer page in a browser `--app` window | Small, direct connections; each OS needs its own small window | **Chosen by the owner** |
| Swift with the official iroh package | Simpler Apple API calls; 11.9 MB probe (5.3 MB zipped); core not shared with other OSes | Rejected on size |
| Tauri with a web UI | One UI for all OSes; heavier and unlike TailRemote | Rejected by the owner |
| Hosted web page running iroh in the browser | Nothing to install; every connection is relayed | May return in stage 6 |

## What the user sees

```
Main window                          Settings
┌ iroh-remote ───────────────────┐   ┌ Settings ──────────────────────┐
│ ID: 3f9a…c21e    [Copy] [QR]   │   │ [ ] Keep this ID     [Rotate]  │
│ Connect: [paste ID] [Connect]  │   │ Relay URLs (empty = default)   │
│ Ready               [Settings] │   │ [ https://relay.example.com ]  │
└────────────────────────────────┘   │ Approved                       │
Request                              │ MacBook-A 8b1c… today [Remove] │
┌ Connection request ────────────┐   │ PC-B      e07d… 12/12 [Remove] │
│ MacBook-A (8b1c…) wants to     │   │                   [Remove all] │
│ control this computer          │   └────────────────────────────────┘
│       [Deny]        [Allow]    │
└────────────────────────────────┘
```

- The main window shows missing macOS permissions with a button to the right System Settings pane, and the active session with controller name, ID, direct/relay state and **Disconnect**.
- Copy and QR contain the full node ID.
- Closing the window leaves the app running with a menu bar icon that offers Open, Disconnect and Quit. The icon changes while someone is connected **[call]**.
- The UI is English in stage 1 **[call]**.

## Identity

Each machine has two independent keys:

| Key | Used for | Lifetime |
|---|---|---|
| Host key | Being controlled. Its public half is the displayed node ID. | New each launch, unless kept |
| Controller key | Identifying this machine to machines it controls | Created once, always kept |

With a single random key, every relaunch would make the controller a stranger and require approval again.

- **Keep this ID** on: save the current host key, so the displayed ID does not change.
- **Keep this ID** off: delete the saved key now. The current ID lasts until the app exits.
- **Rotate**: after confirmation, create a new host key, end sessions made with the old one, and save the new key if Keep is on. The approved list is unchanged.
- Keys live in `~/Library/Application Support/iroh-remote/`, directory mode 0700 and files 0600 **[call]**. Keychain is revisited in stage 3, once releases have a stable signature. Until then it would prompt after rebuilds.
- If a saved key cannot be read or parsed, report it and do not silently replace it.

## Access

A node ID is public information: relays, address lookup and anyone who can reach the machine may learn it. Authorization therefore relies on the controller's ID, which iroh authenticates during the handshake.

1. The controller connects and sends its protocol version and computer name.
2. If its ID is on the approved list, the session starts.
3. Otherwise the host shows a request. **Allow** saves the ID and starts the session. **Deny** closes the connection.

Rules:

- No screen data, display list, clipboard or input is processed before approval.
- A request is denied after 30 seconds. Enter must not trigger Allow **[call]**.
- Only one request is shown at a time. Others are told the host is busy.
- After three consecutive denials or timeouts, requests from unknown IDs are refused without a prompt for five minutes **[call]**. Approved IDs are unaffected.
- The name is claimed by the other side. Always show the ID next to it, strip control and bidirectional characters, and limit it to 64 characters.
- The approved list stores ID, name, approval time and last connection time.
- Removing an entry ends its active session immediately. The next attempt needs approval.
- If the approved list cannot be read, treat every controller as unknown, report the problem and keep the damaged file.
- One controller at a time. A newly connected approved controller takes over, and the previous one is told why it ended **[call: matches TailRemote across devices]**.
- The app can be controlled while it controls another machine, and can control several machines at once, each in its own window **[call]**. Connecting to its own node ID is refused.

## Session behavior

**Video**
- Capture with ScreenCaptureKit and encode with VideoToolbox hardware, without frame reordering.
- Prefer HEVC if the viewer can decode it, otherwise H.264.
- Capture at the display's native pixel size. If that exceeds what the encoder or viewer supports, scale down keeping the aspect ratio. Stage 1 adapts bitrate and frame rate, not resolution **[call]**.
- "Actual size" maps one captured pixel to one physical pixel on the viewer's screen.
- The frame rate follows the display, up to 120 fps. The cursor is part of the video in stage 1 **[call]**.
- Freshness beats completeness: never build an unbounded queue. When the link falls behind, discard stale video, recover with a keyframe, and lower the bitrate. Raise it gradually when the link recovers.

**Input**
- Mouse movement, buttons, drag, scroll, and keyboard by physical key.
- Input must arrive reliably and in order. Consecutive mouse moves may be merged.
- Release all held keys and buttons when the viewer loses focus or the session ends for any reason.
- A menu sends combinations the browser or OS keeps, such as Cmd+Tab, Cmd+W, Cmd+Q and Cmd+Space. Fullscreen uses Keyboard Lock where available.

**Clipboard**
- Text syncs both ways, up to 1 MB **[call]**, without echo loops. Oversized text is skipped with a notice.
- Clipboard items marked concealed or transient, as password managers do, are not sent **[call]**.

**Displays**
- The viewer lists displays and switches between them. If the current one disappears, switch to the main display and say so.

**Connection**
- Show direct or relayed state and round-trip time, updated live.
- After an unexpected loss, retry for 30 seconds, then offer Reconnect **[call]**. The page also offers it after a takeover, but never retries by itself in that case.
- Connecting wakes a sleeping display, and the computer does not sleep during a session. Without a session, normal sleep settings apply, as in TailRemote. A sleeping Mac cannot be reached until Wake-on-LAN in stage 3, so an unattended Mac must be set not to sleep. A locked Mac shows a clear message, since remote unlock is stage 3.

## Viewer and local server

Connect starts a server inside the controller's app and opens the page with `--app=` in the default browser if it is Chromium-based, otherwise in an installed Chromium browser. If there is none, it opens a normal tab in the default browser.

- Plain JavaScript, embedded in the executable, without a runtime framework.
- Chrome and Edge are the supported browsers in stage 1. Safari and Firefox are best effort **[call]**.
- Video is decoded with WebCodecs. If the browser lacks it, say which browsers work.
- The server listens only on `127.0.0.1`, on a port chosen by the OS.
- The opening URL has a random single-use token, exchanged for an HttpOnly, SameSite=Strict cookie and removed from the address bar.
- Every request checks Host. WebSocket connections also check Origin and the cookie.
- Each viewer window has its own server. Cookies are shared across ports on `127.0.0.1`, so each server uses a distinct cookie name.
- The server outlives a lost or ended connection so that Reconnect works. It closes when its page has been gone for 30 seconds or the app quits.

## Relays

- An empty list uses iroh's defaults. Otherwise only the listed relays are used.
- Accept `https://` URLs only. Reject invalid ones with a message and keep the old settings.
- Saving restarts networking with the same node ID. Confirm first if a session is active.
- The host publishes its relay through iroh's default address lookup, so controllers need no matching setting. Custom relays do not replace that lookup service; the settings window says so.

## CLI

| Command | Effect |
|---|---|
| `iroh-remote` | Open the app |
| `iroh-remote host [--keep-id]` | Run without the main window. Requests still appear on the desktop. |
| `iroh-remote connect <id>` | Open the viewer |
| `iroh-remote status` | Node ID, controller ID, permissions, relay and active session |
| `iroh-remote rotate` | Rotate the node ID |
| `iroh-remote approved list\|add <id>\|remove <id>\|clear` | Manage approvals |
| `iroh-remote stop` | Quit the running app |

- `host` follows the saved Keep setting. `--keep-id` turns that setting on permanently. Starting without the flag never turns it off.
- `approved add` takes a controller ID, so an unattended machine can be prepared over SSH **[call]**.
- Only one app instance runs per user. Commands reach it through a Unix socket accessible only to that user.
- Output is plain `Key: Value` text. Failures print to stderr and exit non-zero.

## Structure

Dependencies point toward the core. Core, Protocol, Network and Viewer must build without macOS APIs.

| Part | Responsibility |
|---|---|
| Core | Identity, approval and session rules, with storage and platform access behind traits |
| Protocol | Versioned messages and limits. Incompatible versions get a clear error. |
| Network | iroh endpoints, streams, path state, relays |
| Viewer | Local server and embedded page |
| macOS platform | Capture, encoding, input, clipboard, displays, permissions |
| App | AppKit windows, menu bar, CLI, wiring |

Treat all peer data as untrusted: bound every length before allocating and reject malformed messages without crashing.

## First step: latency experiment

The main risk is whether video over iroh, a local WebSocket and WebCodecs feels good enough. Before building the product, make a throwaway macOS experiment covering capture, encoding, iroh, WebSocket, decoding and drawing.

Measure time from capture to drawing for at least 60 seconds of moving content at 1440p60, after warm-up:

| Condition | Pass **[call]** |
|---|---|
| Two processes on one Mac, direct | p95 at most 50 ms, at least 58 fps |
| 80 ms round trip, 1% loss | p95 at most 200 ms, no freeze over 500 ms |

Also record the Mac's native resolution at 60 fps, 1440p120 if a 120 Hz display is available, and the same content in TailRemote using one measurement method for both. That comparison is reported, not a pass condition. Two-machine results are added when a second Mac is available.

If a condition fails, stop and bring the numbers to the owner. The leading alternative is a native video window, keeping the rest of the design.

## Testing

- Unit tests for identity, approval, timeout, prompt limiting, removal, takeover and storage failures, using a fake clock and storage.
- Round-trip and malformed-input tests for the protocol.
- Integration tests with two local iroh endpoints, including proof that an unapproved controller receives nothing.
- Local server tests for wrong Host, wrong Origin, missing cookie and reused token.
- Manual end-to-end checks on real macOS for permissions, video, input, clipboard and displays.
- One Mac is enough to build and test: a developer-only option selects another data directory, allowing a second instance. Hole punching between real networks and two-way clipboard need a second Mac, and stay marked unverified until one is used **[call]**.

## Done when

1. A new controller can paste an ID, be allowed, and see and control the Mac.
2. It reconnects without a prompt, including after both apps restart when Keep is on.
3. Without Keep, relaunching gives a new ID. Rotate makes the old ID unreachable.
4. Denied, timed-out and removed controllers get no access, and removal ends an active session.
5. A custom relay works, and the viewer shows direct or relayed state correctly.
6. Text clipboard and display switching work, and no key stays held after a disconnect.
7. The experiment results are recorded and accepted, and the size target is met or explained.

## Left to the builder

Crate names and layout, wire encoding, stream mapping, bitrate values, storage format, HTTP library, Objective-C bindings, exact window layout and page styling.

## Open for the owner

Project license. Proposal: `MIT OR Apache-2.0`. It must be settled before publishing, not before building.
