# Banned Commands Safety Feature

Add a webview-based settings panel for managing command auto-accept behavior with pattern-based control to prevent dangerous operations.

## API Research Findings

**Critical Discovery:** VS Code's extension API does **NOT** provide hooks to intercept or inspect commands before execution. The following APIs were investigated:

1. ❌ **`onCommandWillExecute`** - Does not exist
2. ❌ **`onCommandDidExecute`** - Requested in 2017 & 2019, never implemented ([Issue #71700](https://github.com/microsoft/vscode/issues/71700))
3. ❌ **Terminal command inspection** - `terminal.sendText()` has no read/intercept capability
4. ❌ **Antigravity custom APIs** - No documented extension points for command inspection

**Implication:** We cannot extract the command text before calling `antigravity.terminal.accept`.

## Revised Approach: Selective Auto-Accept

Since we cannot inspect commands before accepting them, we use a **selective auto-accept strategy**:

### Option A: Terminal Pause Mode (Recommended)
- **Agent Steps (File Edits)**: Continue auto-accepting ✅
- **Terminal Commands**: STOP auto-accepting, require manual approval ⏸️
- **Configuration**: Let users configure terminal behavior (always pause / auto-accept all / custom patterns for future)
- **UI**: Settings panel to toggle terminal auto-accept ON/OFF

### Option B: Rate Limiting with Manual Override
- Auto-accept for X seconds, then pause and require user confirmation
- Reset timer after user manually accepts/rejects
- Prevents runaway dangerous command sequences

### Option C: Command History Logging
- Log all auto-accepted commands to a review panel
- Users can audit what was accepted
- Add "undo last accept" functionality
- Post-execution safety net rather than prevention

**Recommended:** **Option A** - Simplest, safest, most user-controllable

## Requirements Summary (Revised)

**Goal:** Give users granular control over auto-accept behavior to prevent dangerous terminal commands from executing without review.

**User Experience:**
- Users can configure auto-accept behavior separately for agent steps vs terminal commands
- Settings panel provides quick toggles: "Auto-accept file edits" and "Auto-accept terminal commands"
- Status bar shows current mode: "✅ Full Auto", "⚠️ Terminal Paused", "🛑 OFF"
- Optional: Future enhancement to add pattern-based filtering when/if API allows

**Technical Approach:**
- Store preferences in VS Code workspace/global settings
- Modify `startLoop()` to conditionally call `antigravity.terminal.accept` based on settings
- Create webview panel for configuration UI
- Update status bar to show current auto-accept mode

---

## Implementation Tasks (Revised)

### Task 1: Add Configuration Schema

**Files:**
- Modify: `package.json` (add configuration properties)
- Modify: `extension.js` (add config helper functions)

**Changes:**

1. Add configuration to `package.json`:
```json
"configuration": {
  "title": "Antigravity Auto Accept",
  "properties": {
    "antigravity-auto-accept.autoAcceptAgentSteps": {
      "type": "boolean",
      "default": true,
      "description": "Automatically accept agent steps (file edits, code changes)"
    },
    "antigravity-auto-accept.autoAcceptTerminal": {
      "type": "boolean",
      "default": false,
      "description": "Automatically accept terminal commands (CAUTION: May execute dangerous commands)"
    }
  }
}
```

2. Add config helpers in `extension.js`:
```javascript
function getConfig() {
    const config = vscode.workspace.getConfiguration('antigravity-auto-accept');
    return {
        agentSteps: config.get('autoAcceptAgentSteps', true),
        terminal: config.get('autoAcceptTerminal', false)
    };
}

function saveConfig(agentSteps, terminal) {
    const config = vscode.workspace.getConfiguration('antigravity-auto-accept');
    config.update('autoAcceptAgentSteps', agentSteps, vscode.ConfigurationTarget.Global);
    config.update('autoAcceptTerminal', terminal, vscode.ConfigurationTarget.Global);
}
```

---

### Task 2: Update Auto-Accept Loop with Selective Behavior

**Files:**
- Modify: `extension.js` (update `startLoop()` function)

**Changes:**

```javascript
function startLoop() {
    autoAcceptInterval = setInterval(async () => {
        if (!enabled) return;
        
        const config = getConfig();
        
        // Agent steps (file edits, code changes)
        if (config.agentSteps) {
            try {
                await vscode.commands.executeCommand('antigravity.agent.acceptAgentStep');
            } catch (e) { }
        }
        
        // Terminal commands
        if (config.terminal) {
            try {
                await vscode.commands.executeCommand('antigravity.terminal.accept');
            } catch (e) { }
        }
    }, 500);
}
```

---

### Task 3: Enhanced Status Bar with Mode Display

**Files:**
- Modify: `extension.js` (update `updateStatusBar()` function)

**Changes:**

```javascript
function updateStatusBar() {
    if (!statusBarItem) return;
    
    const config = getConfig();
    
    if (!enabled) {
        statusBarItem.text = "🛑 Auto-Accept: OFF";
        statusBarItem.tooltip = "Click to Resume";
        statusBarItem.backgroundColor = new vscode.ThemeColor('statusBarItem.warningBackground');
    } else if (config.agentSteps && config.terminal) {
        statusBarItem.text = "✅ Full Auto";
        statusBarItem.tooltip = "Auto-accepting: Agent Steps + Terminal\nClick to Pause | Right-click for Settings";
        statusBarItem.backgroundColor = undefined;
    } else if (config.agentSteps && !config.terminal) {
        statusBarItem.text = "⚠️ Safe Mode";
        statusBarItem.tooltip = "Auto-accepting: Agent Steps Only\nTerminal: Manual Approval Required\nClick to Pause | Right-click for Settings";
        statusBarItem.backgroundColor = new vscode.ThemeColor('statusBarItem.warningBackground');
    } else if (!config.agentSteps && config.terminal) {
        statusBarItem.text = "⚠️ Terminal Only";
        statusBarItem.tooltip = "Auto-accepting: Terminal Only\nAgent Steps: Manual Approval Required\nClick to Pause | Right-click for Settings";
        statusBarItem.backgroundColor = new vscode.ThemeColor('statusBarItem.warningBackground');
    } else {
        statusBarItem.text = "⏸️ Manual Mode";
        statusBarItem.tooltip = "All actions require manual approval\nClick to Resume | Right-click for Settings";
        statusBarItem.backgroundColor = new vscode.ThemeColor('statusBarItem.errorBackground');
    }
}
```

---

### Task 4: Create Settings Webview Panel

**Files:**
- Modify: `extension.js` (add webview panel creation and message handling)
- Modify: `package.json` (add settings command)

**Changes:**

1. Register settings command in `package.json`:
```json
{
  "command": "unlimited.settings",
  "title": "Auto-Accept Settings"
}
```

2. Add webview panel creation in `extension.js`:
```javascript
let settingsPanel = null;

function createSettingsPanel(context) {
    if (settingsPanel) {
        settingsPanel.reveal(vscode.ViewColumn.One);
        return;
    }

    settingsPanel = vscode.window.createWebviewPanel(
        'autoAcceptSettings',
        'Auto-Accept Settings',
        vscode.ViewColumn.One,
        {
            enableScripts: true,
            localResourceRoots: []
        }
    );

    settingsPanel.webview.html = getWebviewContent();
    
    // Handle messages from webview
    settingsPanel.webview.onDidReceiveMessage(
        async message => {
            switch (message.command) {
                case 'load':
                    const config = getConfig();
                    settingsPanel.webview.postMessage({ 
                        command: 'setConfig', 
                        agentSteps: config.agentSteps,
                        terminal: config.terminal
                    });
                    break;
                case 'save':
                    await saveConfig(message.agentSteps, message.terminal);
                    updateStatusBar(); // Refresh status bar display
                    vscode.window.showInformationMessage('Settings saved successfully.');
                    break;
            }
        },
        undefined,
        context.subscriptions
    );

    settingsPanel.onDidDispose(() => {
        settingsPanel = null;
    }, null, context.subscriptions);
}
```

3. Register command in `activate()`:
```javascript
let settingsDisposable = vscode.commands.registerCommand('unlimited.settings', function () {
    createSettingsPanel(context);
});
context.subscriptions.push(settingsDisposable);
```

---

### Task 5: Build Simplified Webview Settings UI

**Files:**
- Modify: `extension.js` (add `getWebviewContent()` function)

**Changes:**

```javascript
function getWebviewContent() {
    return `<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Auto-Accept Settings</title>
    <style>
        body {
            font-family: var(--vscode-font-family);
            color: var(--vscode-foreground);
            background-color: var(--vscode-editor-background);
            padding: 20px;
            max-width: 600px;
        }
        h1 { margin-top: 0; }
        .setting-section {
            margin: 24px 0;
            padding: 16px;
            background: var(--vscode-editor-inactiveSelectionBackground);
            border-radius: 6px;
        }
        .setting-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 12px 0;
        }
        .setting-label {
            flex: 1;
        }
        .setting-title {
            font-weight: 600;
            margin-bottom: 4px;
        }
        .setting-description {
            font-size: 0.9em;
            opacity: 0.8;
        }
        .toggle-switch {
            position: relative;
            width: 48px;
            height: 24px;
            margin-left: 16px;
        }
        .toggle-input {
            opacity: 0;
            width: 0;
            height: 0;
        }
        .toggle-slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: var(--vscode-input-background);
            border: 1px solid var(--vscode-input-border);
            border-radius: 12px;
            transition: .3s;
        }
        .toggle-slider:before {
            position: absolute;
            content: "";
            height: 16px;
            width: 16px;
            left: 3px;
            bottom: 3px;
            background-color: var(--vscode-foreground);
            border-radius: 50%;
            transition: .3s;
        }
        .toggle-input:checked + .toggle-slider {
            background-color: var(--vscode-button-background);
        }
        .toggle-input:checked + .toggle-slider:before {
            transform: translateX(24px);
        }
        .warning-box {
            margin-top: 16px;
            padding: 12px;
            background: var(--vscode-inputValidation-warningBackground);
            border: 1px solid var(--vscode-inputValidation-warningBorder);
            border-radius: 4px;
            font-size: 0.9em;
        }
        .danger-box {
            margin-top: 16px;
            padding: 12px;
            background: var(--vscode-inputValidation-errorBackground);
            border: 1px solid var(--vscode-inputValidation-errorBorder);
            border-radius: 4px;
            font-size: 0.9em;
        }
        .btn {
            padding: 8px 20px;
            background: var(--vscode-button-background);
            color: var(--vscode-button-foreground);
            border: none;
            cursor: pointer;
            border-radius: 4px;
            font-size: 14px;
            margin-top: 20px;
        }
        .btn:hover {
            background: var(--vscode-button-hoverBackground);
        }
    </style>
</head>
<body>
    <h1>⚙️ Auto-Accept Settings</h1>
    <p>Configure which types of actions should be automatically accepted.</p>

    <div class="setting-section">
        <div class="setting-item">
            <div class="setting-label">
                <div class="setting-title">🔧 Agent Steps (File Edits)</div>
                <div class="setting-description">
                    Automatically accept file edits, code changes, and agent actions
                </div>
            </div>
            <label class="toggle-switch">
                <input type="checkbox" id="agentStepsToggle" class="toggle-input" onchange="onSettingChanged()">
                <span class="toggle-slider"></span>
            </label>
        </div>
        <div class="warning-box" id="agentStepsWarning" style="display: none;">
            ⚠️ Agent steps disabled. You will need to manually approve all file edits.
        </div>
    </div>

    <div class="setting-section">
        <div class="setting-item">
            <div class="setting-label">
                <div class="setting-title">💻 Terminal Commands</div>
                <div class="setting-description">
                    Automatically accept terminal commands
                </div>
            </div>
            <label class="toggle-switch">
                <input type="checkbox" id="terminalToggle" class="toggle-input" onchange="onSettingChanged()">
                <span class="toggle-slider"></span>
            </label>
        </div>
        <div class="danger-box" id="terminalWarning" style="display: none;">
            ⚠️ <strong>DANGER:</strong> Terminal auto-accept is ENABLED. Dangerous commands like 
            <code>rm -rf /</code>, <code>dd if=/dev/zero</code>, etc. will execute without confirmation.
            Only enable if you fully trust the agent's actions.
        </div>
    </div>

    <button class="btn" onclick="saveSettings()">Save Settings</button>

    <script>
        const vscode = acquireVsCodeApi();

        // Load settings on startup
        window.addEventListener('load', () => {
            vscode.postMessage({ command: 'load' });
        });

        // Handle messages from extension
        window.addEventListener('message', event => {
            const message = event.data;
            if (message.command === 'setConfig') {
                document.getElementById('agentStepsToggle').checked = message.agentSteps;
                document.getElementById('terminalToggle').checked = message.terminal;
                updateWarnings();
            }
        });

        function onSettingChanged() {
            updateWarnings();
        }

        function updateWarnings() {
            const agentSteps = document.getElementById('agentStepsToggle').checked;
            const terminal = document.getElementById('terminalToggle').checked;
            
            document.getElementById('agentStepsWarning').style.display = agentSteps ? 'none' : 'block';
            document.getElementById('terminalWarning').style.display = terminal ? 'block' : 'none';
        }

        function saveSettings() {
            const agentSteps = document.getElementById('agentStepsToggle').checked;
            const terminal = document.getElementById('terminalToggle').checked;
            
            vscode.postMessage({ 
                command: 'save', 
                agentSteps: agentSteps,
                terminal: terminal
            });
        }
    </script>
</body>
</html>\`;
}
```

---

## Testing Strategy (Revised)

### Manual Testing:
1. **Configuration Persistence:**
   - Toggle settings in webview panel
   - Save and verify settings persist across IDE restarts
   - Test both workspace and global settings scope

2. **Auto-Accept Behavior:**
   - **Agent Steps ON + Terminal OFF** (Safe Mode): Verify file edits auto-accept, terminal requires manual
   - **Agent Steps ON + Terminal ON** (Full Auto): Verify both auto-accept
   - **Both OFF** (Manual Mode): Verify all actions require manual approval
   - **Agent Steps OFF + Terminal ON**: Verify only terminal auto-accepts

3. **Status Bar Display:**
   - Verify correct icon/text for each mode
   - Verify tooltips are accurate
   - Test toggle command still works

4. **Settings Panel:**
   - Open panel via command palette
   - Toggle switches update warnings dynamically
   - Save button updates configuration and status bar

### Integration Testing:
- Test webview message passing (load/save)
- Verify settings changes reflect in auto-accept loop immediately
- Test configuration changes via VS Code settings UI

---

## Default Configuration

**Recommended Safe Defaults:**
- `autoAcceptAgentSteps`: `true` (safe - file edits are reviewable)
- `autoAcceptTerminal`: `false` (safe - prevents dangerous commands)

This provides a good balance: automated file edits while requiring manual approval for potentially dangerous terminal commands.

---

## Future Enhancements

When/if VS Code or Antigravity adds command inspection APIs:

1. **Pattern-Based Filtering:**
   - Add regex pattern matching for terminal commands
   - Banned pattern list (rm -rf, dd, mkfs, etc.)
   - Allowlist for specific trusted commands
   - Pattern categories (file operations, network, system)

2. **Command History & Audit:**
   - Log all auto-accepted commands
   - Review panel showing command history
   - "Undo last accept" functionality
   - Usage statistics (acceptance rates by type)

3. **Smart Behavior:**
   - Learn from user manual approvals/rejections
   - Suggest new patterns based on rejected commands
   - Integration with version control (pause for destructive git commands)
   - Time-based rate limiting with confirmation prompts

4. **Export/Import:**
   - Pattern set templates for different risk levels
   - Team-wide configuration sharing
   - Per-project configuration overrides
