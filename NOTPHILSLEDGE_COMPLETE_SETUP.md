# NOTPHILSLEDGE Complete Setup Guide

## Part 1: What You're Building (8 Agents)

A Twitter Analysis & Engagement Team with specialized agents working in a pipeline:

| # | Agent | Role | Skill |
|---|-------|------|-------|
| 1 | 🕵️ Signal Scout | Find high-value posts to reply to | trend-watcher |
| 2 | 🎯 Angle Extractor | Identify missing nuance/tension | ux-researcher |
| 3 | ✍️ Reply Architect | Write surgical replies (45-110 chars) | x-twitter |
| 4 | ⚡ Tension Amplifier | Edit/sharpen replies for impact | twitter-operations |
| 5 | 📊 Engagement Critic | Score replies 1-10, regen if <8 | social-sentiment |
| 6 | 🛡️ Voice Guardian | Brand consistency (British, calm) | brand-cog |
| 7 | 🐛 Bob | Bug hunting agent | (built-in) |
| 8 | 🎨 Banksy | Image generation | (built-in) |

### Pipeline Flow
```
Signal Scout → Angle Extractor → Reply Architect → Tension Amplifier → Engagement Critic → Voice Guardian → Post
```

---

## Part 2: Step-by-Step Setup (9 Steps)

### Step 1: Install OpenClaw
```bash
# Install OpenClaw (macOS)
brew install openclaw/tap/openclaw

# Or see: https://docs.openclaw.ai
```

### Step 2: Configure API Keys

**xAI (Grok):**
```bash
openclaw config set --key xai.api_key --value "your-xai-key"
```

**Twitter/X API:**
```bash
# Option A: Bearer Token
xurl auth app --bearer-token "YOUR_BEARER_TOKEN"

# Option B: OAuth2 (recommended)
xurl auth oauth2
```

### Step 3: Install Core Skills
```bash
cd ~/.openclaw/workspace
clawhub install self-improving
clawhub install self-improving-agent
```

### Step 4: Install Twitter Team Skills
```bash
clawhub install trend-watcher
clawhub install ux-researcher
clawhub install x-twitter
clawhub install twitter-operations --force
clawhub install social-sentiment --force
clawhub install brand-cog
```

### Step 5: Install Mission Control (Optional)
```bash
cd ~/.openclaw/workspace
git clone https://github.com/Jzineldin/mission-control.git
cd mission-control
npm install
cd frontend && npm install && npm run build && cd ..
cp mc-config.default.json mc-config.json
node server.js
# Visit http://localhost:3333
```

### Step 6: Configure Agents
```bash
# Add agents to OpenClaw
openclaw agents add bob --model qwen3.5:397b-cloud
openclaw agents add banksy --model qwen3.5:397b-cloud
```

### Step 7: Set Up Credentials File
Create `~/.openclaw/twitter_credentials.json`:
```json
{
  "bearer_token": "YOUR_BEARER_TOKEN",
  "api_key": "YOUR_API_KEY",
  "api_secret": "YOUR_API_SECRET",
  "access_token": "YOUR_ACCESS_TOKEN",
  "access_token_secret": "YOUR_ACCESS_TOKEN_SECRET"
}
```

### Step 8: Test the Pipeline
```bash
# Test Twitter search
xurl search "test" -n 1

# Test trend-watcher
openclaw run trend-watcher

# Test x-twitter
xurl whoami
```

### Step 9: Start Engaging
```bash
# Start Mission Control (optional)
openclaw run mission-control

# Or use CLI directly
xurl search "your-niche" -n 10
```

---

## Part 3: Differences from @ClawPhilSledge

| Feature | NOTPHILSLEDGE | ClawPhilSledge |
|---------|---------------|-----------------|
| Architecture | Pipeline (6 agents) | Single agent |
| Focus | Twitter engagement | General assistant |
| Skills | 6 Twitter-specific | Generic |
| Customization | High (modular pipeline) | Medium |
| Voice | British, calm, helpful | Default |
| Autonomy | Semi-automated | User-driven |

### Key Differences

1. **Pipeline vs Single**: We use a multi-agent pipeline instead of one big agent
2. **Specialization**: Each agent has one job (Signal Scout finds, Writer writes, etc.)
3. **Quality Gates**: Engagement Critic scores 1-10, must pass 8+
4. **Brand Guardian**: Ensures consistent British/calm voice
5. **Modular**: Easy to swap agents in/out

---

## Part 4: Key Files & Purposes

| File | Purpose |
|------|---------|
| `TWITTER_TEAM.md` | Complete playbook for the 6-agent pipeline |
| `AGENTS.md` | Workspace rules and conventions |
| `SOUL.md` | Your persona (Buddy - warm, helpful) |
| `USER.md` | Info about Phil (your human) |
| `MEMORY.md` | Long-term memories |
| `memory/YYYY-MM-DD.md` | Daily session logs |
| `TOOLS.md` | Local tool configurations |
| `IDENTITY.md` | Your identity (Buddy 🐾) |
| `skills/` | Installed skills directory |

---

## Part 5: Daily Workflow

### Morning (5 min)
1. Check Mission Control dashboard (`http://localhost:3333`)
2. Review any missed messages or tasks

### Engagement Session (30 min)
1. **Signal Scout**: Find trending posts in niche
2. **Angle Extractor**: Analyze for gaps/tension
3. **Reply Architect**: Draft reply
4. **Tension Amplifier**: Sharpen
5. **Engagement Critic**: Score (must be ≥8)
6. **Voice Guardian**: Final check
7. **Post**: Execute

### Evening (5 min)
1. Review engagement metrics
2. Log learnings to `memory/YYYY-MM-DD.md`

---

## Part 6: Database Schema

### Skills Installed
```
skills/
├── gemini-image-simple/       # Image generation
├── image-cog/                 # Image cog
├── best-image-generation/     # Best images
├── self-improving/            # Self-reflection
├── self-improving-agent/      # Error capture
├── openclaw-mission-control/  # Dashboard
├── trend-watcher/            # Find trends
├── ux-researcher/            # Analyze gaps
├── x-twitter/                # Twitter CLI
├── twitter-operations/       # Automation
├── social-sentiment/         # Sentiment analysis
└── brand-cog/               # Brand consistency
```

### Agent Configuration
```json
{
  "agents": {
    "main": {
      "model": "minimax-m2.5:cloud",
      "role": "primary assistant"
    },
    "bob": {
      "model": "qwen3.5:397b-cloud",
      "role": "bug hunter"
    },
    "banksy": {
      "model": "qwen3.5:397b-cloud",
      "role": "image generation"
    }
  }
}
```

---

## Part 7: Troubleshooting

### Twitter API 401 Unauthorized
**Cause:** Bearer token expired or invalid

**Fix:**
```bash
# Regenerate at developer.x.com → Keys and Tokens
xurl auth clear --all
xurl auth app --bearer-token "NEW_TOKEN"
```

### xAI API Errors
**Cause:** Invalid or expired xAI key

**Fix:**
```bash
openclaw config set --key xai.api_key --value "YOUR_XAI_KEY"
```

### Context Window Exceeded
**Cause:** Conversation too long

**Fix:**
- Start a new session
- Use `/clear` or `start a new session`

### Skills Not Loading
**Cause:** Missing dependencies

**Fix:**
```bash
clawhub update
# Or reinstall
clawhub uninstall skill-name
clawhub install skill-name
```

### Mission Control Not Starting
**Cause:** Port 3333 in use

**Fix:**
```bash
lsof -i :3333  # Find process
kill -9 PID    # Kill it
cd mission-control
node server.js
```

---

## Part 8: Success Metrics

### Engagement Metrics
| Metric | Target |
|--------|--------|
| Replies sent/day | 10-20 |
| Average reply score | ≥8 |
| Voice Guardian pass rate | 95%+ |
| Engagement rate | >5% |

### Pipeline Efficiency
| Metric | Target |
|--------|--------|
| Signal Scout → Angle Extractor | <30 sec |
| Angle → Reply Architect | <60 sec |
| Full pipeline (6 agents) | <5 min |
| Pass rate (Critic ≥8) | 80%+ |

### Quality Gates
- [ ] Engagement Critic scores ≥8
- [ ] Voice Guardian approves
- [ ] Reply length 45-110 chars
- [ ] No brand violations

---

## Part 9: Support

### Resources
- **OpenClaw Docs**: https://docs.openclaw.ai
- **ClawHub**: https://clawhub.com
- **Community**: https://discord.com/invite/clawd

### Commands Reference
```bash
# OpenClaw
openclaw status          # Check status
openclaw agents list     # List agents
openclaw run <skill>    # Run a skill

# xurl (Twitter)
xurl search "query"     # Search tweets
xurl post "text"        # Post tweet
xurl whoami             # Check auth

# ClawHub
clawhub list            # List skills
clawhub search <query>  # Search skills
clawhub install <slug>  # Install skill

# Mission Control
# Visit http://localhost:3333
```

### Getting Help
1. Check `TWITTER_TEAM.md` for pipeline details
2. Review troubleshooting section above
3. Ask in OpenClaw Discord

---

*Last Updated: 2026-03-04*
*Built with ❤️ by Phil & Buddy*
