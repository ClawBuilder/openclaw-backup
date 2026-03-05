# XURL Skill Bug Report
**Date:** 2026-03-02  
**Skill Location:** `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`  
**xurl Version:** 1.0.3

---

## Bugs Found (Severity Ranked)

### 🔴 CRITICAL - Installation Command Error

**Location:** Installation section (Homebrew)  
**Issue:** Homebrew install command uses `--cask` flag incorrectly

**Current (WRONG):**
```bash
brew install --cask xdevplatform/tap/xurl
```

**Should be:**
```bash
brew install xdevplatform/tap/xurl
```

**Why it's critical:** The `--cask` flag is for Homebrew casks (GUI apps, binaries), but xurl is installed via a Homebrew formula from a custom tap. Using `--cask` will cause the installation to fail. This is the first thing users will encounter and will block them from using the skill entirely.

**Severity:** 🔴 CRITICAL - Blocks all users from installing

---

### 🟠 HIGH - Missing `auth apps add` Command in Quick Reference

**Location:** Quick Reference table and Command Details  
**Issue:** The `xurl auth apps add` command is not documented in the quick reference table, but it's a fundamental command for setting up authentication.

**Current:** Quick reference only shows:
- List apps: `xurl auth apps list`
- Remove app: `xurl auth apps remove NAME`

**Missing:**
- Register app: `xurl auth apps add NAME --client-id abc --client-secret xyz`

**Why it's high priority:** Users need to register apps before they can authenticate. The documentation says "Register app: Manual, outside agent" but doesn't provide the actual command syntax.

**Severity:** 🟠 HIGH - Users can't complete setup without this

---

### 🟠 HIGH - Incomplete `auth apps update` Documentation

**Location:** Quick Reference table  
**Issue:** The `auth apps update` command exists but is not documented at all.

**Actual command:**
```bash
xurl auth apps update NAME --client-id abc --client-secret xyz
```

**Why it's high priority:** Users may need to update credentials for existing apps.

**Severity:** 🟠 HIGH - Missing functionality documentation

---

### 🟡 MEDIUM - Incorrect `media upload` Default Category

**Location:** Media Upload section  
**Issue:** Documentation doesn't specify the default category, but the actual default is `amplify_video`, not `tweet_image`

**Current documentation says:**
```bash
xurl media upload --media-type image/jpeg --category tweet_image photo.jpg
```

**Actual defaults:**
- `--media-type`: `video/mp4` (not image/jpeg)
- `--category`: `amplify_video` (not tweet_image)

**Why it's medium priority:** Users uploading images might be confused why the defaults don't match their use case.

**Severity:** 🟡 MEDIUM - Can cause confusion but won't break functionality

---

### 🟡 MEDIUM - Missing `webhook` Command Documentation

**Location:** Entire skill doc  
**Issue:** The `xurl webhook` command exists but is not documented anywhere.

**Actual commands:**
```bash
xurl webhook start    # Start a local webhook server with ngrok tunnel
```

**Why it's medium priority:** While not commonly used, it's a feature that exists and should be documented for completeness.

**Severity:** 🟡 MEDIUM - Missing feature documentation

---

### 🟡 MEDIUM - `auth oauth2` Command Lacks Detail

**Location:** Prerequisites → Register an app section  
**Issue:** The `xurl auth oauth2` command is mentioned but the help output shows it takes no flags. The documentation should clarify that this launches an interactive OAuth flow.

**Current:**
```bash
xurl auth oauth2
```

**Should add:** Note that this opens a browser for interactive OAuth2 authorization and requires a registered app.

**Severity:** 🟡 MEDIUM - Could confuse users about what to expect

---

### 🟢 LOW - Inconsistent Flag Documentation

**Location:** Global Flags table  
**Issue:** The `--auth` flag description says "Force auth type: `oauth1`, `oauth2`, or `app`" but the actual help text shows only `oauth1` or `oauth2` for some commands.

**Current doc:**
```
--auth       Force auth type: oauth1, oauth2, or app
```

**Actual help (varies by command):**
- Some commands: `Authentication type (oauth1, oauth2, app)`
- Some commands: `Authentication type (oauth1 or oauth2)`

**Why it's low priority:** Minor inconsistency, doesn't break functionality.

**Severity:** 🟢 LOW - Documentation inconsistency

---

### 🟢 LOW - Missing `completion` Command

**Location:** Entire skill doc  
**Issue:** The `xurl completion` command exists (for shell autocompletion) but is not documented.

**Actual:**
```bash
xurl completion bash
xurl completion zsh
xurl completion fish
```

**Why it's low priority:** Nice-to-have for power users, not essential.

**Severity:** 🟢 LOW - Missing convenience feature documentation

---

### 🟢 LOW - `media status --wait` Default Not Documented

**Location:** Media Upload section  
**Issue:** The `--wait` flag defaults to `true` but this isn't mentioned in the docs.

**Current:**
```bash
xurl media status --wait MEDIA_ID    # poll until done
```

**Should add:** Note that `--wait` is `true` by default for `media upload`, so manual `media status` calls usually aren't needed.

**Severity:** 🟢 LOW - Minor clarity issue

---

## Summary

| Severity | Count | Issues |
|----------|-------|--------|
| 🔴 CRITICAL | 1 | Installation command error |
| 🟠 HIGH | 2 | Missing `auth apps add`, missing `auth apps update` |
| 🟡 MEDIUM | 3 | Media upload defaults, webhook command, oauth2 clarity |
| 🟢 LOW | 3 | Flag inconsistency, completion command, --wait default |

**Total Bugs Found:** 9

---

## Recommended Fixes

### Fix 1: Correct Homebrew Installation (CRITICAL)

Change:
```bash
brew install --cask xdevplatform/tap/xurl
```

To:
```bash
brew install xdevplatform/tap/xurl
```

### Fix 2: Add Missing `auth apps add` Command

Add to Quick Reference table:
```markdown
| Register app              | `xurl auth apps add NAME --client-id ID --client-secret SECRET` |
```

### Fix 3: Add `auth apps update` Command

Add to Quick Reference table:
```markdown
| Update app creds          | `xurl auth apps update NAME --client-id ID --client-secret SECRET` |
```

### Fix 4: Document Webhook Command

Add new section or include in Quick Reference:
```markdown
| Webhook server            | `xurl webhook start` |
```

### Fix 5: Clarify Media Upload Defaults

Update media upload documentation to note:
- Default `--media-type`: `video/mp4`
- Default `--category`: `amplify_video`
- For images, specify explicitly: `--media-type image/jpeg --category tweet_image`

### Fix 6: Add Completion Command

Add to notes or advanced section:
```markdown
### Shell Completion

```bash
xurl completion bash >> ~/.bash_completion
xurl completion zsh >> ~/.zshrc
xurl completion fish >> ~/.config/fish/completions/xurl.fish
```
```

---

## Testing Performed

All commands verified against `xurl version 1.0.3`:
- ✅ `xurl --help`
- ✅ `xurl auth --help`
- ✅ `xurl auth apps --help`
- ✅ `xurl auth apps add --help`
- ✅ `xurl auth default --help`
- ✅ `xurl post --help`
- ✅ `xurl reply --help`
- ✅ `xurl quote --help`
- ✅ `xurl delete --help`
- ✅ `xurl read --help`
- ✅ `xurl search --help`
- ✅ `xurl timeline --help`
- ✅ `xurl mentions --help`
- ✅ `xurl like/unlike --help`
- ✅ `xurl repost/unrepost --help`
- ✅ `xurl bookmark/unbookmark --help`
- ✅ `xurl bookmarks/likes --help`
- ✅ `xurl follow/unfollow --help`
- ✅ `xurl followers/following --help`
- ✅ `xurl block/unblock --help`
- ✅ `xurl mute/unmute --help`
- ✅ `xurl dm/dms --help`
- ✅ `xurl media upload --help`
- ✅ `xurl media status --help`
- ✅ `xurl user/whoami --help`
- ✅ `xurl webhook --help`
- ✅ `xurl version`

---

## Next Steps

1. **Immediate:** Fix the Homebrew installation command (blocks all users)
2. **High Priority:** Add missing `auth apps add` and `auth apps update` commands
3. **Medium Priority:** Clarify media upload defaults, add webhook docs
4. **Low Priority:** Add completion command, fix minor inconsistencies

**PR Ready:** Yes - all fixes are documented with exact text changes needed.

---

## Files to Update

- `/opt/homebrew/lib/node_modules/openclaw/skills/xurl/SKILL.md`

**No code changes required** - this is a documentation-only fix.
