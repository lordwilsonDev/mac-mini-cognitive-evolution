# Grant Accessibility Permissions to Terminal - NanoApex/MoIE

## Overview
This guide documents the process for granting Accessibility permissions to Terminal.app, which is required for the NanoApex/MoIE architecture to control the mouse and keyboard via cliclick.

## Current System Status
- **macOS Version**: 15.6.1 (Sequoia)
- **SIP Status**: ENABLED
- **Architecture**: arm64 (Apple Silicon M1)
- **User**: lordwilson

## Why Accessibility Permissions Are Required
The NanoApex architecture uses cliclick to emulate Human Interface Device (HID) events:
- Mouse movements and clicks
- Keyboard input
- Coordinate-based UI interaction

Without Accessibility permissions, macOS will block these synthetic events, causing cliclick to fail silently or with "assistive devices" errors.

## Method 1: Manual Grant via System Settings (RECOMMENDED)

### Step-by-Step Instructions:

1. **Open System Settings**
   - Click Apple menu () → System Settings
   - Or use Spotlight: Cmd+Space, type "System Settings"

2. **Navigate to Privacy & Security**
   - In the left sidebar, scroll down to "Privacy & Security"
   - Click on "Privacy & Security"

3. **Access Accessibility Settings**
   - Scroll down in the right pane to find "Accessibility"
   - Click on "Accessibility"
   - You may need to click the lock icon and authenticate

4. **Grant Permission to Terminal**
   - Look for "Terminal" in the list of applications
   - If Terminal is present, ensure the toggle is ON (blue)
   - If Terminal is NOT in the list:
     a. Click the "+" button
     b. Navigate to /Applications/Utilities/
     c. Select Terminal.app
     d. Click "Open"
     e. Toggle the switch to ON

5. **Verify Permission**
   - Terminal should now appear in the list with toggle ON
   - The system may require you to quit and restart Terminal

### Expected Result:
```
System Settings → Privacy & Security → Accessibility
✓ Terminal.app [ON]
```

## Method 2: TCC Database Injection (REQUIRES SIP DISABLED)

### ⚠️ WARNING: This method requires either:
- SIP disabled (csrutil disable in Recovery Mode), OR
- Terminal granted "Full Disk Access" permission

### Prerequisites Check:
```bash
# Check SIP status
csrutil status
# Expected if enabled: System Integrity Protection status: enabled.

# Check if Terminal has Full Disk Access
sqlite3 ~/Library/Application\ Support/com.apple.TCC/TCC.db \
  "SELECT * FROM access WHERE client='com.apple.Terminal' AND service='kTCCServiceSystemPolicyAllFiles';"
```

### TCC Injection Script:

**IMPORTANT**: Backup TCC database first!
```bash
bash ~/backup_and_verify_tcc.sh
```

**Injection Command** (macOS Sequoia 15.x - 17 columns):
```bash
sudo sqlite3 ~/Library/Application\ Support/com.apple.TCC/TCC.db <<EOF
INSERT OR REPLACE INTO access VALUES(
  'kTCCServiceAccessibility',  -- service
  'com.apple.Terminal',        -- client (bundle ID)
  0,                           -- client_type (0 = Bundle ID)
  2,                           -- auth_value (2 = Allowed)
  4,                           -- auth_reason
  1,                           -- flags
  NULL,                        -- policy_id
  NULL,                        -- indirect_object_identifier
  0,                           -- indirect_object_code_identity
  'UNUSED',                    -- indirect_object_identifier_type
  NULL,                        -- csreq
  NULL,                        -- policy_id
  $(date +%s),                 -- last_modified (current timestamp)
  NULL,                        -- pid
  NULL,                        -- pid_version
  NULL,                        -- boot_uuid
  0                            -- last_reminded
);
EOF
```

### Alternative: Using defaults command for specific services
```bash
# This may work for some services but is less reliable for Accessibility
defaults write com.apple.universalaccess com.apple.Terminal -bool true
```

## Method 3: Programmatic Trigger (Fallback)

Sometimes running a command that requires Accessibility will trigger the system prompt:

```bash
# Try to use cliclick - this should trigger permission prompt
/opt/homebrew/bin/cliclick p
```

When the prompt appears:
1. Click "Open System Settings"
2. Follow Method 1 steps above
3. Return to Terminal and retry the command

## Verification Scripts

### Check Current Accessibility Permissions:
```bash
#!/bin/bash
# File: ~/check_accessibility_permissions.sh

echo "=== Checking Accessibility Permissions ==="
echo ""

echo "Method 1: Query TCC Database"
sqlite3 ~/Library/Application\ Support/com.apple.TCC/TCC.db \
  "SELECT service, client, auth_value, last_modified FROM access WHERE service='kTCCServiceAccessibility' AND client LIKE '%Terminal%';" 2>/dev/null

if [ $? -eq 0 ]; then
    echo "✓ TCC database query successful"
else
    echo "✗ TCC database query failed (may need Full Disk Access)"
fi

echo ""
echo "Method 2: Test cliclick functionality"
if command -v cliclick &> /dev/null; then
    echo "Testing cliclick position query..."
    RESULT=$(cliclick p 2>&1)
    if [[ $RESULT =~ ^[0-9]+,[0-9]+$ ]]; then
        echo "✓ cliclick working: $RESULT"
        echo "✓ Accessibility permissions GRANTED"
    else
        echo "✗ cliclick failed: $RESULT"
        echo "✗ Accessibility permissions likely NOT granted"
    fi
else
    echo "⚠ cliclick not installed yet"
fi

echo ""
echo "Method 3: Check System Preferences (requires GUI)"
echo "Run: open 'x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility'"
```

### Test Accessibility After Grant:
```bash
#!/bin/bash
# File: ~/test_accessibility.sh

echo "=== Testing Accessibility Permissions ==="

# Test 1: Query mouse position
echo "Test 1: Query current mouse position"
if /opt/homebrew/bin/cliclick p; then
    echo "✓ Position query successful"
else
    echo "✗ Position query failed"
    exit 1
fi

# Test 2: Move mouse slightly (safe test)
echo ""
echo "Test 2: Move mouse by 1 pixel (safe test)"
ORIG_POS=$(/opt/homebrew/bin/cliclick p)
if /opt/homebrew/bin/cliclick m:+1,+1; then
    echo "✓ Mouse movement successful"
    # Move back
    /opt/homebrew/bin/cliclick m:$ORIG_POS
    echo "✓ Returned to original position"
else
    echo "✗ Mouse movement failed"
    exit 1
fi

echo ""
echo "✓ All Accessibility tests passed!"
echo "✓ Terminal has proper Accessibility permissions"
```

## Troubleshooting

### Issue: Permission Granted but cliclick Still Fails
**Solution**: Restart Terminal completely
```bash
# Quit Terminal
killall Terminal
# Or use Cmd+Q
# Then reopen Terminal
```

### Issue: TCC Database Locked
**Error**: `Error: database is locked`
**Solution**: 
```bash
# Kill any processes accessing TCC
sudo killall -9 tccd
sudo launchctl stop com.apple.tccd
sudo launchctl start com.apple.tccd
# Wait 5 seconds, then retry
```

### Issue: Permission Revoked After macOS Update
**Solution**: Re-grant permission using Method 1
- macOS updates sometimes reset TCC permissions
- Manual grants via System Settings are more persistent

### Issue: "Operation not permitted" Error
**Cause**: SIP is enabled and Terminal lacks Full Disk Access
**Solution**: Use Method 1 (manual grant) instead of TCC injection

## Security Implications

### What Accessibility Permission Allows:
- ✓ Control mouse cursor position and clicks
- ✓ Simulate keyboard input
- ✓ Read UI element properties (via Accessibility API)
- ✓ Interact with other applications' interfaces

### What It Does NOT Allow:
- ✗ Read arbitrary files (requires Full Disk Access)
- ✗ Modify system files (requires SIP disabled)
- ✗ Access keychain (requires separate permission)
- ✗ Screen recording (requires separate permission)

### Best Practices:
- Grant Accessibility only to trusted applications
- Regularly audit permissions in System Settings
- Use manual grants (Method 1) for production systems
- Reserve TCC injection (Method 2) for development/testing

## Integration with NanoApex

Once Accessibility is granted:

1. **Cliclick will function** for mouse/keyboard control
2. **LaunchAgent can execute** automation scripts
3. **Vision-to-Action loop** becomes operational:
   - Tesseract OCR extracts text and coordinates
   - Ollama LLM decides on action
   - Cliclick executes the action

## Next Steps

After granting Accessibility permissions:

1. ✓ Verify with: `bash ~/check_accessibility_permissions.sh`
2. ✓ Test with: `bash ~/test_accessibility.sh`
3. → Proceed to Phase 5C: Screen Recording permissions
4. → Continue to Phase 6: LaunchAgent configuration

## References

- Apple TCC Documentation: System Integrity Protection
- macOS Sequoia Security Guide
- NanoApex Blueprint: Section 6 (Phase V: Security Fortress)

---

**Document Version**: 1.0
**Last Updated**: 2025-12-06
**System**: macOS 15.6.1 (Sequoia) on Apple Silicon M1
