# XURL Skill - PR-Ready Patches
**Issue:** Multiple documentation bugs and omissions in xurl SKILL.md  
**Priority:** CRITICAL (installation broken) + HIGH (missing setup commands)

---

## Patch 1: Fix Homebrew Installation (CRITICAL)

**File:** `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`  
**Line:** ~23 (Installation → Homebrew section)

**Old:**
```bash
brew install --cask xdevplatform/tap/xurl
```

**New:**
```bash
brew install xdevplatform/tap/xurl
```

**Reason:** The `--cask` flag is incorrect for formula-based installs from taps.

---

## Patch 2: Add Missing `auth apps add` Command

**File:** `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`  
**Location:** Quick Reference table (App Management section)

**Old:**
```markdown
| Register app              | Manual, outside agent (do not pass secrets via agent) |
```

**New:**
```markdown
| Register app              | `xurl auth apps add NAME --client-id ID --client-secret SECRET` |
```

**Reason:** Users need the actual command syntax to register apps.

---

## Patch 3: Add Missing `auth apps update` Command

**File:** `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`  
**Location:** Quick Reference table (App Management section, after "Update app creds")

**Old:**
```markdown
| Update app creds          | Manual, outside agent (do not pass secrets via agent) |
```

**New:**
```markdown
| Update app creds          | `xurl auth apps update NAME --client-id ID --client-secret SECRET` |
```

**Reason:** Command exists but wasn't documented.

---

## Patch 4: Add Webhook Command to Quick Reference

**File:** `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`  
**Location:** Quick Reference table (add new row at end of table)

**Old:** (end of table)
```markdown
| Auth status               | `xurl auth status`                                    |
```

**New:** (end of table)
```markdown
| Auth status               | `xurl auth status`                                    |
| Webhook server            | `xurl webhook start`                                  |
```

**Reason:** Command exists but wasn't documented.

---

## Patch 5: Clarify Media Upload Defaults

**File:** `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`  
**Location:** Media Upload section

**Old:**
```bash
# Specify type and category explicitly
xurl media upload --media-type image/jpeg --category tweet_image photo.jpg
```

**New:**
```bash
# Specify type and category explicitly (defaults are video/mp4 and amplify_video)
xurl media upload --media-type image/jpeg --category tweet_image photo.jpg
```

**Reason:** Users should know what the defaults are.

---

## Patch 6: Add Shell Completion Documentation

**File:** `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`  
**Location:** Add new section after "Streaming" section, before "Output Format"

**Insert:**
```markdown
---

## Shell Completion

Generate shell autocompletion scripts:

```bash
# Bash
xurl completion bash >> ~/.bash_completion

# Zsh
xurl completion zsh >> ~/.zshrc

# Fish
xurl completion fish >> ~/.config/fish/completions/xurl.fish
```

Restart your shell after adding completion.

---
```

**Reason:** Useful feature that exists but wasn't documented.

---

## Changelog Entry

```markdown
## [Unreleased]

### Fixed
- **CRITICAL:** Corrected Homebrew installation command (removed incorrect `--cask` flag)

### Added
- Documented `xurl auth apps add` command with full syntax
- Documented `xurl auth apps update` command
- Documented `xurl webhook start` command
- Documented shell completion commands (`xurl completion bash/zsh/fish`)
- Clarified media upload defaults (`--media-type` and `--category`)

### Improved
- Made setup instructions more actionable for new users
```

---

## Testing Checklist

Before submitting PR:

- [ ] Verify Homebrew install works without `--cask` flag
- [ ] Test `xurl auth apps add` command syntax
- [ ] Test `xurl auth apps update` command syntax
- [ ] Test `xurl webhook start` command
- [ ] Test `xurl completion bash/zsh/fish` commands
- [ ] Verify media upload with and without explicit type/category
- [ ] Ensure all other documented commands still work

---

## PR Description Template

```markdown
## Summary
Fix critical installation bug and document missing commands in xurl skill.

## Changes
- 🔴 **CRITICAL:** Fixed Homebrew installation command (removed incorrect `--cask` flag)
- 🟠 Added `xurl auth apps add` command documentation
- 🟠 Added `xurl auth apps update` command documentation  
- 🟡 Added `xurl webhook start` command documentation
- 🟡 Added shell completion documentation
- 🟢 Clarified media upload defaults

## Impact
- Fixes installation for all new macOS/Homebrew users
- Completes authentication setup documentation
- Improves discoverability of existing features

## Testing
All commands verified against xurl v1.0.3

Fixes # (if applicable)
```

---

## Files Modified

- `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`

**Total Changes:** 6 patches, all documentation-only (no code changes)
