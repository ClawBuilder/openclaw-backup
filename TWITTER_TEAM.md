# 🐦 Twitter Analysis Team Workflow

## Your Team Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        TWITTER ANALYSIS TEAM                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐            │
│  │   🕵️ SIGNAL  │───▶│   🎯 ANGLE   │───▶│   ✍️ REPLY   │            │
│  │   SCOUT      │    │  EXTRACTOR   │    │  ARCHITECT   │            │
│  │              │    │              │    │              │            │
│  │ skill:       │    │ skill:       │    │ skill:       │            │
│  │ trend-watcher│    │ ux-researcher│    │ x-twitter    │            │
│  └──────────────┘    └──────────────┘    └──────────────┘            │
│         │                                       │                      │
│         ▼                                       ▼                      │
│  ┌──────────────┐                        ┌──────────────┐              │
│  │   Find high │                        │   Draft      │              │
│  │   value posts│                       │   reply      │              │
│  │   to engage  │                       │   (45-110ch) │              │
│  └──────────────┘                        └──────┬───────┘              │
│                                                  │                      │
│                                                  ▼                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐            │
│  │   🛡️ VOICE   │◀───│   📊 CRITIC  │◀───│   ⚡ TENSION │            │
│  │  GUARDIAN   │    │              │    │AMPLIFIER    │            │
│  │              │    │ skill:       │    │ skill:      │            │
│  │ skill:       │    │social-sentiment│  │twitter-ops  │            │
│  │ brand-cog   │    └──────────────┘    └──────────────┘            │
│  └──────────────┘           │                    │                   │
│         │                   │                    │                   │
│         ▼                   ▼                    ▼                   │
│  ┌──────────────────────────────────────────────────────┐            │
│  │   Ensure brand consistency (British, calm, helpful)  │            │
│  │   Score replies 1-10 (regen if <8)                  │            │
│  │   Edit/sharpen replies for impact                   │            │
│  └──────────────────────────────────────────────────────┘            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Agent Instructions

### 🕵️ Signal Scout
**Role:** Find high-value posts to reply to
**Skill:** `trend-watcher`
**What to do:**
- Monitor trending topics in your niche
- Find tweets with engagement but no good replies
- Look for questions, hot takes, or controversial opinions

### 🎯 Angle Extractor
**Role:** Identify missing nuance/tension
**Skill:** `ux-researcher`
**What to do:**
- Analyze the original tweet for gaps
- Find the tension or controversy
- Identify what the author is missing

### ✍️ Reply Architect
**Role:** Write surgical replies (45-110 chars)
**Skill:** `x-twitter`
**What to do:**
- Draft concise, punchy replies
- Add value, don't just agree
- Leave room for engagement

### ⚡ Tension Amplifier
**Role:** Edit/sharpen replies for impact
**Skill:** `twitter-operations`
**What to do:**
- Tighten weak phrasing
- Add emotional weight
- Make it more memorable

### 📊 Engagement Critic
**Role:** Score replies 1-10, regenerate if <8
**Skill:** `social-sentiment`
**What to do:**
- Score for: clarity, humor, relevance, virality potential
- Reject and regenerate if score < 8
- Provide specific feedback

### 🛡️ Voice Guardian
**Role:** Ensure brand consistency
**Skill:** `brand-cog`
**What to do:**
- Check tone: British, calm, helpful
- Ensure consistent voice
- Reject anything that doesn't fit brand

---

## Usage

**To activate an agent:**
```bash
# Find posts to engage
openclaw run trend-watcher --categories "ai,automation"

# Analyze angles
openclaw run ux-researcher [tweet-context]

# Post a reply
twclaw reply [tweet-id] "[your-reply]"

# Check sentiment
openclaw run social-sentiment --analyze [reply-text]

# Verify brand voice
openclaw run brand-cog --audit [reply-text]
```

---

## Quick Reference

| Agent | Command | Output |
|-------|---------|--------|
| Signal Scout | `openclaw run trend-watcher` | List of trending posts |
| Angle Extractor | `openclaw run ux-researcher` | Insights & gaps |
| Reply Architect | `twclaw reply [id] "[text]"` | Posted reply |
| Tension Amplifier | `openclaw run twitter-operations --optimize` | Sharper reply |
| Engagement Critic | `openclaw run social-sentiment` | Score 1-10 |
| Voice Guardian | `openclaw run brand-cog --audit` | Pass/Fail |
