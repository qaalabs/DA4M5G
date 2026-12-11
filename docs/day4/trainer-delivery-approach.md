# Day 4: Delivery Approach & Managing Different Skill Levels

**Delivery:** Virtual via WebEx | **Reactions:** ticks-crosses app for hand-raising

---

## Core Delivery Model: I Do → We Do → You Do

For each lab, follow this pattern rather than introducing then disappearing:

| Phase | Time | What happens |
|-------|------|--------------|
| **I Do** | 5 min | Share your screen and live-demo the first 1–2 queries in the BigQuery console. Talk out loud - "I'm looking at bytes processed here, notice it says 1.2GB..." |
| **We Do** | 10 min | Do the next query together. Ask the group: "What do you think will happen to the bytes if we add this column?" - run it, see if they were right |
| **You Do** | Remaining time | They work independently. You stay on WebEx - available but not hovering |

This means learners are never cold-starting. They have seen the pattern, done one together, and know what success looks like before they go solo.

---

## Checkpoints - Knowing Where Everyone Is

Without being able to see screens, you need to create moments where learners report back.

**Checkpoint 1** (~15 mins into "You Do"): Ask a specific question in chat or verbally:
- *"Type your bytes scanned for Query 2 in the chat"* - you instantly see who has got there and what they got
- Anyone who hasn't responded after 30 seconds is likely stuck - address them by name

**Checkpoint 2** (~30 mins in): A question that requires a real answer:
- *"Who has finished Part 3? Use the reactions app to raise your hand"*
- Or ask one person to share their screen and talk through what they got - others can compare

**Use the ticks-crosses app** for quick pulse checks - e.g. "thumbs up if you've successfully created the partitioned table" - gives you a live read on the room without interrupting everyone.

---

## Managing Different Skill Levels Virtually

### Fast Finishers
- Point them to stretch tasks explicitly: *"If you're done, scroll to the bottom of the lab - there are stretch tasks designed to push you further"*
- Ask them to stay on and be available to help peers: *"X, you're ahead - if anyone gets stuck on Part 4 in the next 10 mins, can you be a first point of contact in the chat?"*
- Keeps them engaged and reduces pressure on you

### Slower Learners
- **Virtual pairs** - put 2 learners in a WebEx breakout room during "You Do". Frame it as collaboration: *"Work through this together and compare your bytes scanned numbers"*. Pair a stronger with a weaker learner
- Ask quieter learners by name at checkpoints - don't wait for them to ask for help, they often won't in a virtual setting
- If someone is falling behind, offer a 1:1 breakout room: *"Jump into breakout room 2 with me for 5 mins"* - fix the blocker and send them back
- It is better to help someone skip to the key concept query than have them stuck on a setup issue for 20 mins

### The Middle Ground (Most Learners)
- These learners are fine independently - the checkpoints and debrief are what they benefit from most
- The comparison tables in Labs 1 and 2 (fill in your bytes scanned) give everyone a shared concrete goal

---

## Keeping the Room Alive Virtually

The biggest virtual risk is learners going quiet and you not knowing if they are working or lost.

- **Name people specifically** when asking questions - "Sarah, what did you get for bytes on Query 2?" rather than open questions to the room
- **Use chat actively** - ask them to post results, errors, or questions in chat. It creates a log you can refer back to
- **Normalise asking for help early**: *"If you hit an error, paste it in the chat straight away - don't sit on it for 10 minutes"*
- **Leave silences** - after asking a question, wait. Virtual silence feels longer but people need time to think and type
- Keep your **video on** throughout - it makes a difference to engagement

---

## Handling Errors Virtually

Errors will happen - BigQuery error messages can be cryptic. A few common ones:

| Error | Likely cause | Quick fix |
|-------|-------------|-----------|
| `Not found: Dataset` | Wrong dataset name / not created yet | Check spelling of `yourname_bq` (Labs 1, 2, 4) or `yourname_dw` (Lab 3) |
| `Access Denied` | Permissions issue | Check IAM roles are applied to the group |
| `Unrecognized name` | Typo in column name | Use Preview tab to check exact column names |
| `Syntax error` | Copy-paste formatting issue (smart quotes, line breaks) | Retype the affected line manually |
| Materialized view fails | SQL restriction (JOIN across datasets) | Check source tables are in same dataset |

If someone pastes an error in chat:
1. Read it first before responding - most BigQuery errors tell you exactly what is wrong
2. If it is a common one, address it to the whole room
3. If it is specific to one person, use a breakout room rather than debugging live in front of everyone

Normalise errors early: *"You will get red errors today - that is normal and expected. Read the message, it usually tells you exactly what is wrong. Paste it in chat if you're stuck."*

---

## Energy Management Across the Day

Virtual fatigue is real - keep sessions interactive.

| Session | Watch out for | Approach |
|---------|--------------|----------|
| Session 1 (Lab 1) | Awkward silence at the start | Strong "I Do" with commentary - set the tone, be enthusiastic |
| Session 2 (Lab 2) | Post-break re-engagement | Quick recap of Lab 1 key finding before starting - 2 mins max |
| Session 3 (Lab 3) | Post-lunch energy dip | Screen share the architecture diagram, talk them through it before they start - heads-up time before heads-down |
| Session 4 (Lab 4) | End-of-day fatigue | ML is novel enough to re-engage. Lean into the business story - "you are now building something a data scientist would have taken weeks to do" |

---

## The Debrief - Make It a Discussion Not a Monologue

End each lab with 2–3 targeted questions. Name people rather than asking the room:

- **Lab 1:** *"Sarah - what was your biggest bytes difference between SELECT * and SELECT 4 columns? Does that surprise anyone else?"*
- **Lab 2:** *"James - if you were designing a table at your employer, what would you partition on and why?"*
- **Lab 3:** *"Who can tell me one situation where you'd use a materialized view rather than a standard view?"*
- **Lab 4:** *"Who in the business would actually use the risk tiers table you just created - and what would they do with it?"*

Get 2–3 people responding per question. Stronger learners will go deeper, others consolidate the basics. Both are valid.

---

## If You're Running Short on Time

Priority order if a session is running over:

| Lab | Must complete | Can skip |
|-----|--------------|----------|
| Lab 1 | Parts 1–3 (cost comparison) | Parts 4–5 (INFORMATION_SCHEMA, saved queries) |
| Lab 2 | Parts 1–4 (partitioned + clustered comparison) | Parts 5–6 (integer partitioning, products table) |
| Lab 3 | Parts 1-4 (Cube0-Cube3 on `yourname_dw` - needed on Friday) | Part 5 (materialized view - demo it instead) |
| Lab 4 | Parts 1–4 (train + evaluate) | Parts 5–7 (weights, predictions, save table) |

Never cut the debrief entirely - even 5 minutes of discussion is worth more than finishing the last stretch task.
