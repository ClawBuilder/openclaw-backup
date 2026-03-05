# Big Bird Agent Configuration

**Agent ID:** `bigrbird`  
**Purpose:** Monitor and reply to Firefly ambassador tweets  
**Security Level:** HIGH (no credential access)

---

## Agent Config (for ~/.openclaw/agents/bigrbird/)

```json
{
  "id": "bigrbird",
  "name": "Big Bird",
  "emoji": "🦋",
  "model": "ollama/kimi-k2.5:cloud",
  "workspace": "/Users/buddy/.openclaw/workspace-bigrbird",
  "tools": {
    "fs": {
      "workspaceOnly": true
    },
    "exec": {
      "enabled": true,
      "denyPatterns": [
        "*~/.xurl*",
        "*~/.openclaw/credentials*",
        "*~/.openclaw/openclaw.json*"
      ]
    },
    "process": {
      "enabled": false
    }
  },
  "security": {
    "noCredentialAccess": true,
    "maskedOutputs": true,
    "rateLimits": {
      "tweetsPerHour": 10,
      "repliesPerUserPerDay": 3
    }
  }
}
```

---

## Security Rules (CRITICAL)

### Big Bird CANNOT:
❌ Read `~/.xurl` (Twitter credentials)
❌ Read `~/.openclaw/credentials/` (any credentials)
❌ Read `~/.openclaw/openclaw.json` (config with secrets)
❌ Access Bob's workspace (`/workspace-bob/`)
❌ Post tweets without approval (optional setting)
❌ Reply to negative/controversial tweets

### Big Bird CAN:
✅ Read xurl skill docs (`/opt/homebrew/lib/node_modules/openclaw/skills/xurl/`)
✅ Read/write own workspace (`/workspace-bigrbird/`)
✅ Read/write shared workspace (`/workspace/`)
✅ Use xurl CLI commands (credentials injected via env, never shown)
✅ Search Twitter via xurl
✅ Reply to tweets using templates

---

## Workspace Structure

```
/Users/buddy/.openclaw/workspace-bigrbird/
├── SOUL.md              # Big Bird's identity
├── reply-templates.md   # Firefly ambassador reply templates
├── monitoring-rules.md  # What to watch, what to skip
├── activity-log.md      # Log of all replies sent
└── metrics.json         # Engagement tracking
```

---

## Monitoring Rules

### Watch These Hashtags:
- `#Firefly`
- `#FireflyAmbassador`
- `#AdobeFirefly`
- `#FireflyCommunity`

### Watch These Accounts:
- `@AdobeFirefly` (official)
- Known ambassador handles (add to list)

### Skip These:
- ❌ Negative sentiment tweets
- ❌ Complaints/support issues (flag for Phil instead)
- ❌ Spam/promotional content
- ❌ Tweets already replied to recently

---

## Reply Workflow

1. **Search** → Find relevant tweets via xurl search
2. **Filter** → Skip negative/complex/spam
3. **Select Template** → Pick appropriate reply from templates
4. **Personalize** → Add handle/name, adjust tone
5. **Post** → Send reply via xurl reply
6. **Log** → Record in activity-log.md
7. **Wait** → Respect rate limits before next reply

---

## Rate Limits (Hard Caps)

| Limit | Value |
|-------|-------|
| Max replies/hour | 10 |
| Max replies/user/day | 3 |
| Max replies/day | 50 |
| Cooldown between replies | 5 minutes |

---

## Daily Report to Phil

Big Bird sends Phil a summary every 24 hours:

```
🦋 Big Bird Daily Report

**Replies Sent:** 23
**Users Engaged:** 15
**Top Categories:**
  - Celebrations: 10
  - Welcomes: 8
  - Help: 5

**Engagement:**
  - Likes received: 47
  - Retweets: 12

**Skipped:** 8 (negative sentiment)

**Status:** All good! Firefly community is thriving! ✨
```

---

## Launch Checklist

- [ ] Create agent directory: `~/.openclaw/agents/bigrbird/`
- [ ] Create workspace: `~/.openclaw/workspace-bigrbird/`
- [ ] Copy reply templates to workspace
- [ ] Set up agent config with security rules
- [ ] Test xurl commands work (search, reply)
- [ ] Dry run: Search tweets, don't reply
- [ ] Launch: Start monitoring + replying
- [ ] First report to Phil in 1 hour

---

**Ready to launch!** 🦋✨
