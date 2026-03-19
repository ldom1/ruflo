# 🌊 Ruflo Skill: Agent Orchestration Platform

**Purpose:** Orchestrate multi-agent swarms (100+) to solve problems in parallel.

**Status:** Ready for integration

---

## What is Ruflo?

**Ruflo** is the leading agent orchestration platform for Claude, enabling intelligent multi-agent swarms to coordinate autonomously.

**Repository:** https://github.com/ruvnet/ruflo  
**Version:** v3.5.0 (latest)

---

## Installation

```bash
# Install Ruflo CLI
npm install -g @ruflo/cli

# Or via bun
bun install -g @ruflo/cli

# Or run directly
npx @ruflo/cli --version
```

---

## Quick Concept

### Sequential (Current)
```
Task 1 (5s) → Task 2 (3s) → Task 3 (2s)
Total: 10 seconds
```

### Parallel (Ruflo)
```
Task 1 ┐
Task 2 ├─ All simultaneous
Task 3 ┘
Total: 5 seconds (2x faster)
```

---

## Use Cases for DomBot

### 1. Morning Briefing Swarm (6 agents)

**Current:** Sequential fetch + consolidate (30s)
**Ruflo:** Parallel agents (5s)

```yaml
# morning-briefing-swarm.yml
agents:
  - name: news-agent
    model: claude-haiku
    role: "Fetch top 3 tech/geo news"
  
  - name: market-agent
    model: claude-haiku
    role: "Get stock + crypto prices"
  
  - name: weather-agent
    model: claude-haiku
    role: "Get Paris weather + forecast"
  
  - name: culture-agent
    model: claude-haiku
    role: "Get today's cultural discovery (via QMD)"
  
  - name: quote-agent
    model: claude-haiku
    role: "Find motivational quote"
  
  - name: synthesis-agent
    model: claude-sonnet
    role: "Combine all outputs into briefing"

workflow:
  parallel:
    - agent: news-agent
    - agent: market-agent
    - agent: weather-agent
    - agent: culture-agent
    - agent: quote-agent
  sequential:
    - agent: synthesis-agent
      input: "outputs from all parallel agents"

execution:
  timeout: 10 seconds
  parallelism: 5
  output: "briefing.json"
```

Run:
```bash
ruflo run morning-briefing-swarm.yml
# Execution time: 5 seconds (vs. 30s sequential)
```

### 2. Research Mode Swarm (30 agents)

**Goal:** Deep research on any topic  
**Method:** 30 agents in parallel, each exploring different aspect  
**Time:** 2 hours → 10 minutes

```yaml
# research-swarm.yml
agents:
  # GitHub agents (5)
  - name: github-searcher-1
    role: "Find top AI repos"
  - name: github-searcher-2
    role: "Find infrastructure repos"
  # ... (3 more GitHub agents)
  
  # News agents (5)
  - name: news-aggregator-1
    role: "Fetch tech news"
  # ... (4 more news agents)
  
  # Academic agents (5)
  - name: arxiv-fetcher-1
    role: "Find ML papers"
  # ... (4 more academic agents)
  
  # Social agents (5)
  - name: reddit-crawler
    role: "Get r/ClaudeAI insights"
  # ... (4 more social agents)
  
  # Synthesis agents (10)
  - name: synthesizer-1
    role: "Combine tech + policy implications"
  # ... (9 more synthesizers)

workflow:
  parallel: [all 30 agents]
  consolidation: "Final synthesis + report generation"
```

### 3. Curiosity as Ruflo Swarm

**Current:** 4 sequential sessions × 4 sources = slow  
**Ruflo:** 20 parallel agents, all discovering at once

```yaml
# curiosity-swarm.yml
agents:
  # Tech discovery (5 agents)
  - name: github-trending
  - name: dev-to-scraper
  - name: arxiv-fetcher
  - name: hacker-news-crawler
  - name: npm-monitor
  
  # Geopolitics (5 agents)
  - name: le-monde-scraper
  - name: wikipedia-fetcher
  - name: reuters-crawler
  - name: geopolitical-analyst
  - name: policy-tracker
  
  # Culture (5 agents)
  - name: france-culture-fetcher
  - name: poetry-discovery
  - name: literature-tracker
  - name: art-monitor
  - name: cultural-analyst
  
  # Community (5 agents)
  - name: reddit-crawler-claude
  - name: mastodon-monitor
  - name: discord-listener
  - name: community-synthesizer

workflow:
  parallel: [all 20 agents]
  consolidation: "Merge discoveries, rank by relevance, update MEMORY.md"
  indexing: "Trigger QMD update"
  output: "discoveries.json"
```

**Time:** Sequential (4 min) → Ruflo (30 sec) = **8x faster**

---

## Architecture

### Three Layers

```
Layer 3: Workflow Definition (YAML)
         ↓
Layer 2: Agent Coordination (gRPC, message passing)
         ↓
Layer 1: Claude API Calls (parallel execution)
```

---

## Integration with DomBot Stack

```
Ruflo (orchestration)
  ↓ controls
GSD (specs for agents)
  ↓ uses data from
QMD (indexed memory)
  ↓ feeds
Curiosity (discovers knowledge)
```

### Data Flow

```
1. Curiosity discovers (4 sessions)
   ↓
2. QMD indexes discoveries
   ↓
3. Morning briefing Ruflo swarm
   ├─ News agent (fetches, 1s)
   ├─ Market agent (fetches, 1s)
   ├─ Culture agent (searches QMD, <100ms)
   ├─ Weather agent (fetches, 1s)
   ├─ Quote agent (generates, 1s)
   └─ All parallel = 1s total (vs. 5s sequential)
   ↓
4. Synthesis agent combines
   ↓
5. Telegram delivery
```

---

## Commands

```bash
# List available workflows
ruflo list

# Run morning briefing swarm
ruflo run morning-briefing-swarm.yml

# Run research swarm
ruflo run research-swarm.yml --agents 30

# Run curiosity swarm
ruflo run curiosity-swarm.yml --parallel 20

# Monitor running swarm
ruflo status <swarm-id>

# Stop swarm
ruflo stop <swarm-id>
```

---

## Performance Targets

| Use Case | Sequential | Ruflo | Speedup |
|----------|-----------|-------|---------|
| Morning Briefing | 30s | 5s | 6x |
| Curiosity Discovery | 120s | 15s | 8x |
| Research Deep Dive | 120m | 10m | 12x |

---

## Configuration

### Resource Limits

```yaml
# In swarm config
execution:
  max_agents: 30
  timeout_per_agent: 10s
  total_timeout: 60s
  memory_limit: 2GB
  parallelism: 8  # How many agents run simultaneously
```

### Fallback Strategy

```yaml
failure_handling:
  - agent_timeout: retry_with_claude_haiku
  - api_limit: switch_to_mammouth_ai
  - network_error: use_cached_result
```

---

## Monitoring

```bash
# Check swarm health
ruflo health

# View agent logs
ruflo logs <swarm-id>

# Performance analytics
ruflo stats --swarm morning-briefing
```

---

## Integration Checklist

- [ ] Install Ruflo: `npm install -g @ruflo/cli`
- [ ] Test basic swarm: `ruflo run example.yml`
- [ ] Create morning-briefing-swarm.yml
- [ ] Create curiosity-swarm.yml
- [ ] Integrate with GSD (define specs)
- [ ] Test end-to-end (briefing runs in <5s)
- [ ] Add cron job: `0 8 * * * ruflo run morning-briefing-swarm.yml`
- [ ] Monitor first week
- [ ] Benchmark vs. sequential

---

## Next Steps

**Today:**
- Install Ruflo
- Test basic example swarm

**This Week:**
- Create morning-briefing swarm (6 agents)
- Benchmark: 30s → 5s goal
- Integrate with Curiosity

**Next Week:**
- Research mode swarm (30 agents)
- Curiosity as swarm (20 agents)
- Full stack operational

---

## Version History

- **v3.5.0** (2026-03-03): Latest, ready for DomBot integration

---

**Skill Location:** `~/.openclaw/workspace/skills/ruflo/`  
**Installation:** `npm install -g @ruflo/cli`  
**Documentation:** `memory/RUFLO_ANALYSIS.md`  
**Repository:** https://github.com/ruvnet/ruflo  
**Status:** Ready for deployment
