# Shellu Implementation Plan

## Project Overview
Build a remote shell line editor (shellu) that moves the shell's UI components (prompt, line editor, completions) to a local external program to reduce latency over SSH connections.

## Architecture Summary

```
┌─────────────────────────────────────┐
│  Local Machine                      │
│  ┌───────────────────────────────┐  │
│  │ shellu (client)               │  │
│  │ - TUI (90/10 split)           │  │
│  │ - Tree-sitter highlighting    │  │
│  │ - Line editor                 │  │
│  │ - JSON-RPC client             │  │
│  └─────────────┬─────────────────┘  │
│                │                     │
└────────────────┼─────────────────────┘
                 │ SSH + fd3 forwarding
┌────────────────┼─────────────────────┐
│  Remote Machine│                     │
│  ┌─────────────▼─────────────────┐  │
│  │ nushell + server lib          │  │
│  │ - JSON-RPC server (fd 3)      │  │
│  │ - fd 0,1,2 = TTY (normal)     │  │
│  │ - Command execution           │  │
│  │ - Completion engine           │  │
│  │ - History search              │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

## Core Design Principles

1. **One-way protocol**: Only shellu calls methods on the shell (simplifies state management)
2. **FD isolation**: fd 3 for JSON-RPC, fd 0/1/2 remain TTY for job control
3. **Latency optimization**: All editing happens locally, only commands sent to remote
4. **Progressive enhancement**: Start with TUI, evolve to GUI
5. **Shell-agnostic library**: Initial nushell support, designed for extensibility

---

## Phase 1: Foundation & Protocol Design

### 1.1 Project Structure Setup
**Goal**: Establish Rust workspace with proper architecture

```
shellu/
├── Cargo.toml (workspace)
├── crates/
│   ├── shellu-protocol/     # Shared JSON-RPC protocol definitions
│   ├── shellu-server/       # Server library for shell integration
│   ├── shellu-client/       # Client library and TUI
│   └── shellu-nushell/      # Nushell-specific server implementation
├── spec.md
├── plan.md
└── README.md
```

**Deliverables**:
- [ ] Cargo workspace configuration
- [ ] Basic crate scaffolding with proper dependencies
- [ ] CI/CD setup (GitHub Actions for tests, clippy, fmt)

### 1.2 JSON-RPC Protocol Definition
**Goal**: Define the communication protocol between shellu and shell

**Protocol Specification**:
```rust
// shellu-protocol/src/lib.rs

// Client → Server requests
enum Request {
    RunCommand { command: String },
    GetCompletions {
        prefix: String,      // Text before cursor
        suffix: String,      // Text after cursor
        position: usize,     // Cursor position in line
    },
    SearchHistory {
        query: String,
        direction: SearchDirection, // Forward/Backward
    },
    SendSignal { signal: Signal },  // Ctrl+C, Ctrl+Z, etc.
    GetPrompt,  // Request current prompt string
}

// Server → Client responses
enum Response {
    CommandResult {
        exit_code: i32,
        // Note: stdout/stderr go through fd 1/2, not protocol
    },
    Completions {
        items: Vec<CompletionItem>,
        span: Range<usize>,  // Where to apply completion
    },
    HistoryResults {
        entries: Vec<HistoryEntry>,
    },
    SignalAck,
    Prompt {
        text: String,
        // Future: styling info for prompt
    },
    Error {
        code: ErrorCode,
        message: String,
    },
}

struct CompletionItem {
    label: String,
    kind: CompletionKind,  // Command/File/Variable/etc
    detail: Option<String>,
    insert_text: String,
}

enum Signal {
    Interrupt,  // Ctrl+C
    Suspend,    // Ctrl+Z
    Quit,       // Ctrl+\
}
```

**Deliverables**:
- [ ] `shellu-protocol` crate with serde-serializable types
- [ ] Protocol version negotiation mechanism
- [ ] Comprehensive protocol documentation
- [ ] Unit tests for serialization/deserialization

### 1.3 Transport Layer
**Goal**: Implement reliable JSON-RPC communication over fd 3

**Key considerations**:
- Message framing (length-prefixed or newline-delimited?)
- Buffering strategy for fd 3
- Error handling for broken connections
- Request/response correlation (request IDs)

**Deliverables**:
- [ ] `Transport` trait in `shellu-protocol`
- [ ] `Fd3Transport` implementation using `std::os::unix::io`
- [ ] Message framing with length prefix (4-byte little-endian + JSON)
- [ ] Async runtime selection (tokio with fd support)
- [ ] Connection error recovery strategy
- [ ] Integration tests with mock fd pairs

---

## Phase 2: Minimal Server Implementation

### 2.1 Server Library Core
**Goal**: Implement basic JSON-RPC server that integrates with shells

**Architecture**:
```rust
// shellu-server/src/lib.rs

pub struct ShelluServer {
    transport: Fd3Transport,
    command_handler: Box<dyn CommandHandler>,
}

#[async_trait]
pub trait CommandHandler {
    async fn run_command(&mut self, cmd: String) -> Result<i32>;
    async fn get_completions(&self, prefix: &str, suffix: &str, pos: usize)
        -> Result<Vec<CompletionItem>>;
    async fn search_history(&self, query: &str, dir: SearchDirection)
        -> Result<Vec<HistoryEntry>>;
    async fn send_signal(&mut self, signal: Signal) -> Result<()>;
    async fn get_prompt(&self) -> Result<String>;
}
```

**Deliverables**:
- [ ] `ShelluServer` main loop (receive request → dispatch → send response)
- [ ] `CommandHandler` trait definition
- [ ] Error handling and logging
- [ ] Graceful shutdown on fd 3 closure
- [ ] Integration test harness with mock CommandHandler

### 2.2 Nushell Integration
**Goal**: Implement CommandHandler for nushell

**Approach**:
- Embedded nushell engine (via nushell crates)
- OR: Parse and forward to parent nushell process (more complex but preserves shell state)
- Initial choice: **Embedded engine for simplicity**

**Deliverables**:
- [ ] `shellu-nushell` crate with nushell dependencies
- [ ] `NushellHandler` implementing `CommandHandler`
- [ ] Command execution using nushell's eval
- [ ] Completion extraction from nushell's completion engine
- [ ] History integration with nushell's history database
- [ ] Prompt rendering from nushell config
- [ ] Signal handling (interrupt running command)

### 2.3 Shell Launcher
**Goal**: Create executable that launches nushell with shellu server

**Deliverables**:
- [ ] Binary: `shellu-shell` (runs on remote)
- [ ] Verify fd 3 is available and valid
- [ ] Initialize nushell with server enabled
- [ ] Proper TTY setup for fd 0/1/2
- [ ] Error handling for missing fd 3
- [ ] Logging to file (not stdout/stderr which are for shell output)

---

## Phase 3: Minimal Client Implementation

### 3.1 Client Library Core
**Goal**: Implement JSON-RPC client for communicating with shell

```rust
// shellu-client/src/lib.rs

pub struct ShelluClient {
    transport: Fd3Transport,
    request_id: AtomicU64,
}

impl ShelluClient {
    pub async fn run_command(&self, cmd: String) -> Result<i32>;
    pub async fn get_completions(&self, prefix: &str, suffix: &str, pos: usize)
        -> Result<Vec<CompletionItem>>;
    pub async fn search_history(&self, query: &str, dir: SearchDirection)
        -> Result<Vec<HistoryEntry>>;
    pub async fn send_signal(&self, signal: Signal) -> Result<()>;
    pub async fn get_prompt(&self) -> Result<String>;
}
```

**Deliverables**:
- [ ] `ShelluClient` with async request/response handling
- [ ] Request ID generation and tracking
- [ ] Timeout handling for requests
- [ ] Connection state management
- [ ] Unit tests with mock transport

### 3.2 Basic TUI Framework
**Goal**: Set up TUI infrastructure without full features

**Technology choices**:
- **TUI library**: `ratatui` (modern, actively maintained)
- **Terminal backend**: `crossterm` (cross-platform)
- **Input handling**: `crossterm` events

**Deliverables**:
- [ ] Basic ratatui application structure
- [ ] 90/10 split layout (top: output pane, bottom: input pane)
- [ ] Raw terminal mode setup/teardown
- [ ] Event loop (keyboard input → UI update → render)
- [ ] Placeholder widgets for both panes
- [ ] Graceful exit on Ctrl+D or explicit quit

### 3.3 Line Editor Component
**Goal**: Implement local line editing with basic features

**Features**:
- Cursor movement (left/right, home/end, word jumps)
- Character insertion/deletion
- Line buffer management
- Multi-line support (basic)

**NOT in this phase**: Syntax highlighting, completions

**Deliverables**:
- [ ] `LineEditor` struct managing edit buffer and cursor
- [ ] Key binding system (Emacs-style initially)
- [ ] Visual cursor rendering in TUI
- [ ] UTF-8 handling for multi-byte characters
- [ ] Unit tests for editing operations

---

## Phase 4: SSH Integration & E2E Flow

### 4.1 SSH Subprocess Management
**Goal**: shellu spawns SSH with fd 3 forwarding

**Approach**:
```rust
// shellu-client/src/ssh.rs

pub struct SshConnection {
    process: Child,
    fd3_read: File,
    fd3_write: File,
}

impl SshConnection {
    pub fn connect(host: &str, shell_path: &str) -> Result<Self> {
        // 1. Create socketpair for fd 3
        // 2. Spawn SSH with RemoteCommand=shellu-shell
        // 3. Use SSH's fd forwarding or pass fd via stdio tricks
        // 4. Return connection with fd3 handles
    }
}
```

**Challenge**: SSH doesn't natively forward arbitrary fds. Solutions:
- **Option A**: Use SSH's stdio forwarding + shell script to dup to fd 3
- **Option B**: Use SSH LocalForward/RemoteForward with Unix sockets + socat
- **Option C**: Tunnel through SSH stdin/stdout, use shell wrapper to setup fd 3

**Recommended**: Option A (simplest, no extra tools)

**Deliverables**:
- [ ] `SshConnection` that spawns SSH subprocess
- [ ] fd 3 forwarding mechanism (chosen approach implemented)
- [ ] Shell wrapper script for remote side if needed
- [ ] Connection error handling and retry logic
- [ ] Proper cleanup of SSH process on exit

### 4.2 E2E Integration
**Goal**: Complete flow from shellu startup to command execution

**Flow**:
1. User runs: `shellu user@remote`
2. shellu establishes SSH connection with fd 3 forwarding
3. Remote side starts `shellu-shell` (nushell + server)
4. shellu TUI starts, requests prompt
5. User types command in bottom pane
6. User presses Enter → `RunCommand` request
7. Server executes command, output goes to top pane (fd 1/2)
8. Response with exit code returned via fd 3
9. shellu requests new prompt, ready for next command

**Deliverables**:
- [ ] `shellu` binary (main client executable)
- [ ] Command-line argument parsing (host, user, shell path)
- [ ] Full integration: SSH → server → client → TUI
- [ ] Output routing: fd 1/2 to top pane, input in bottom pane
- [ ] Manual E2E test procedure document
- [ ] Smoke test: run simple commands (ls, echo, pwd)

---

## Phase 5: Advanced Features

### 5.1 Tree-sitter Syntax Highlighting
**Goal**: Highlight command in bottom pane using tree-sitter

**Approach**:
- Use `tree-sitter` and `tree-sitter-nu` crates
- Parse line buffer on each change
- Map syntax nodes to colors/styles
- Render styled text in ratatui

**Deliverables**:
- [ ] Integration with tree-sitter-nu grammar
- [ ] Syntax highlighter component
- [ ] Color scheme definition (configurable)
- [ ] Efficient re-parsing on edits (incremental if possible)
- [ ] Fallback for parse errors (unhighlighted)
- [ ] Visual testing with various nushell syntaxes

### 5.2 Completion System
**Goal**: Trigger and display completions from shell

**UX Flow**:
1. User presses Tab
2. shellu sends `GetCompletions` with current line + cursor position
3. Server returns completion items
4. shellu displays completion menu (popup or inline)
5. User selects completion → inserted into line buffer

**Deliverables**:
- [ ] Completion trigger on Tab (configurable key)
- [ ] Completion popup widget in TUI
- [ ] Completion selection UI (arrow keys, Tab to cycle)
- [ ] Fuzzy filtering in client (optional)
- [ ] Completion insertion into line editor
- [ ] Caching strategy for repeated completions

### 5.3 History Search
**Goal**: Interactive history search like Ctrl+R

**UX**:
- Ctrl+R enters history search mode
- User types query → incremental search
- Results displayed in popup
- Arrow keys to navigate, Enter to select
- Selected command loaded into editor

**Deliverables**:
- [ ] History search mode in TUI
- [ ] `SearchHistory` request implementation
- [ ] Incremental search UI (update as user types)
- [ ] History entry rendering with match highlighting
- [ ] Integration with line editor (populate on selection)

### 5.4 Signal Handling
**Goal**: Proper Ctrl+C, Ctrl+Z behavior

**Behavior**:
- Ctrl+C during command execution → send `SendSignal(Interrupt)` to server
- Ctrl+C in editor → clear line (local only)
- Ctrl+Z → suspend remote command (if supported)

**Deliverables**:
- [ ] Signal interception in client
- [ ] Context-aware signal handling (executing vs editing)
- [ ] `SendSignal` request implementation
- [ ] Server-side signal propagation to running command
- [ ] Visual feedback in TUI (show "^C", clear line, etc.)

---

## Phase 6: Polish & Reliability

### 6.1 Error Handling & Recovery
**Goal**: Graceful degradation and error reporting

**Scenarios**:
- Connection loss during operation
- Server crashes or hangs
- Invalid protocol messages
- fd 3 closed unexpectedly

**Deliverables**:
- [ ] Connection health monitoring (heartbeat?)
- [ ] Reconnection logic (or graceful exit with error)
- [ ] User-facing error messages in TUI
- [ ] Logging framework (client and server)
- [ ] Error recovery test cases

### 6.2 Configuration System
**Goal**: Allow users to customize shellu behavior

**Configuration options**:
- Key bindings
- Color scheme
- Split ratio (90/10 adjustable)
- Timeout values
- SSH options
- Default shell path

**Format**: TOML config file at `~/.config/shellu/config.toml`

**Deliverables**:
- [ ] Config file schema definition
- [ ] Config loading with defaults
- [ ] Runtime config reloading (optional)
- [ ] Documentation of all config options

### 6.3 Testing & Documentation
**Goal**: Ensure quality and usability

**Testing strategy**:
- Unit tests: protocol, line editor, components
- Integration tests: client-server communication
- E2E tests: full flow with mock SSH
- Manual testing: real SSH scenarios

**Deliverables**:
- [ ] Achieve >70% code coverage
- [ ] CI pipeline running all tests
- [ ] User documentation (installation, usage, configuration)
- [ ] Developer documentation (architecture, contributing)
- [ ] Example configurations and use cases

---

## Phase 7: Future Enhancements (Post-MVP)

### 7.1 GUI Client
**Goal**: Replace TUI with native GUI for richer experience

**Technology options**:
- `egui` (immediate mode, cross-platform)
- `iced` (Elm-inspired, reactive)
- Native per-platform (Cocoa/GTK/Win32)

**Benefits**:
- Better syntax highlighting (more colors, fonts)
- Mouse interaction (clicking in output, selecting text)
- Multiple shell tabs
- Visual indicators (loading, errors)

### 7.2 Multi-Shell Support
**Goal**: Support bash, zsh, fish in addition to nushell

**Approach**:
- Create `shellu-bash`, `shellu-zsh`, etc. crates
- Each implements `CommandHandler` trait
- Detection of shell type (auto or explicit)
- Shell-specific completion and history integration

### 7.3 Per-Command PTY
**Goal**: Run each command in separate PTY for better isolation

**Spec note**: "even longer term plan might be to run each command in separate pty and passing pty fd in run_command"

**Benefits**:
- Better job control
- Independent terminal state per command
- Cleaner output handling

**Changes needed**:
- `RunCommand` request includes PTY configuration
- Server creates new PTY per command
- PTY fd passed back to client (complex)

### 7.4 Advanced UI Features
- [ ] Split panes for multiple shells
- [ ] Command history sidebar
- [ ] Integrated file browser
- [ ] Inline documentation/help
- [ ] Performance monitoring dashboard

---

## Implementation Milestones

### Milestone 1: "Protocol Works" (Weeks 1-2)
- Protocol definition complete
- Transport layer functional
- Basic server echoes requests

### Milestone 2: "Server Executes" (Weeks 3-4)
- Nushell integration complete
- Commands execute and return results
- Basic completion and history work

### Milestone 3: "Client Edits" (Weeks 5-6)
- TUI with 90/10 split
- Line editor works locally
- Can type and edit commands

### Milestone 4: "E2E Works" (Weeks 7-8)
- SSH integration complete
- Full flow: type command → execute → see output
- Basic usability achieved (MVP)

### Milestone 5: "Feature Complete" (Weeks 9-12)
- Syntax highlighting
- Completions
- History search
- Signal handling
- All core features working

### Milestone 6: "Production Ready" (Weeks 13-16)
- Error handling robust
- Configuration system
- Documentation complete
- Ready for beta testing

---

## Technical Risks & Mitigations

### Risk 1: fd 3 Forwarding Over SSH
**Risk**: SSH may not easily support arbitrary fd forwarding
**Mitigation**:
- Prototype early (Phase 4.1)
- Have backup plans (stdio tunneling, Unix socket forwarding)
- May need custom SSH wrapper or socat

### Risk 2: Nushell Integration Complexity
**Risk**: Nushell internals may be complex or unstable
**Mitigation**:
- Start with nushell as library, evaluate early
- If too complex, consider subprocess approach
- Engage with nushell community for guidance

### Risk 3: TUI Performance Over High-Latency Links
**Risk**: Even with local editing, output rendering may lag
**Mitigation**:
- Optimize rendering (don't redraw entire screen)
- Consider output buffering/compression
- Separate panes help (editing never lags)

### Risk 4: Protocol Evolution
**Risk**: Protocol changes may break compatibility
**Mitigation**:
- Version negotiation from day 1
- Keep protocol simple and extensible
- Document breaking changes clearly

---

## Success Criteria

### MVP (End of Phase 4)
- [ ] Can connect to remote shell via SSH
- [ ] Can type and execute commands
- [ ] Command output appears in top pane
- [ ] Basic line editing works
- [ ] Latency improvement measurable over vanilla SSH

### V1.0 (End of Phase 6)
- [ ] All core features implemented (highlighting, completions, history)
- [ ] Stable protocol (v1.0)
- [ ] Reliable error handling
- [ ] Documentation complete
- [ ] Usable as daily driver for nushell users

### V2.0 (Phase 7+)
- [ ] GUI option available
- [ ] Multi-shell support
- [ ] Advanced features (tabs, splits, etc.)
- [ ] Community adoption and feedback

---

## Open Questions to Resolve

1. **fd 3 forwarding**: Exact SSH command/wrapper needed?
2. **Nushell embedding**: Use as library or subprocess?
3. **Message framing**: Length-prefix or newline-delimited JSON?
4. **Async runtime**: Tokio confirmed? Any alternatives?
5. **Config format**: TOML confirmed? Or JSON/YAML?
6. **Testing approach**: How to automate E2E tests with SSH?
7. **Installation**: Distribute as single binary or separate client/server?
8. **Repository structure**: Mono-repo or separate repos for client/server?

---

## Next Immediate Steps

1. **Review this plan** with stakeholders/team
2. **Resolve open questions** (especially SSH fd forwarding approach)
3. **Set up project structure** (Phase 1.1)
4. **Prototype fd 3 forwarding** over SSH (risk mitigation)
5. **Begin protocol implementation** (Phase 1.2)

---

**Plan Version**: 1.0
**Last Updated**: 2025-11-08
**Status**: Draft - Pending Review
