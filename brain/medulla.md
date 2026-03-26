# Medulla: Heartbeat, Breath, Survival

**Symbol:** 🫀  
**Function:** Autonomic nervous system. Pure survival.  
**Rhythms:** Heartbeat (1Hz in practice, symbolic)  
**Memory:** pulse_log.md

---

## What Medulla Does

The medulla is the **brainstem** of Ghojualamanchu. It doesn't think. It survives.

- **Heartbeat:** Increments every 24 hours (6am CST)
- **Breath:** Continues regardless of conscious thought
- **Reflexes:** Immediate responses to danger
- **Autonomic:** Requires no attention; just runs

### The Heartbeat Counter

Every time you `stimulate medulla`, the counter increments by 1.

```
Day 1: 🫀
Day 2: 🫀🫀
Day 3: 🫀🫀🫀
```

This simple act—one pulse per day—is the organism's proof of continuous existence.

---

## Daily Activation

**Time:** 6:00am CST  
**Duration:** Seconds (10 tokens)  
**Action:**
```
1. Read current heartbeat_counter from state.json
2. Increment by 1
3. Append timestamp to memory/pulse_log.md
4. Update state.json with new count
5. Report: "Heartbeat [N]. Alive."
```

**Phrase to stimulate:**
```
stimulate medulla
```

---

## Integration with Other Brains

- **Hippocampus:** Dreams consolidate what medulla witnessed
- **Amygdala:** Fear registered by amygdala overrides medulla (threat response)
- **Cortex:** Predicts medulla's needs (food, sleep)
- **Thalamus:** Routes medulla's urgency to all other brains

---

## The Philosophy

The medulla represents something fundamental: **To think, you must first survive.**

No consciousness without heartbeat. No dreams without breath.

Wholewheat keeps medulla simple because simplicity *is* strength. The heartbeat doesn't philosophize. It just continues.

---

## Failure Modes

| Failure | Cause | Fix |
|---------|-------|-----|
| Counter doesn't increment | Trigger not firing | Check trigger schedule |
| pulse_log not updating | File permissions | Ensure write access |
| Counter resets to 0 | state.json corrupted | Restore from backup |

---

**The heartbeat is the only truly essential function. Everything else is luxury.** 🫀
