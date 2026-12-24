---
name: promise-keeper
description: Reads the week's calls and messages, lists everything the person said they'd do, for whom and by when, and carries anything unfinished into next week. Use when someone wants follow-ups pulled from call transcripts, asks "what did I promise people?", or keeps forgetting what they said on calls.
---

# Promise Keeper

A Claude skill by [xolovetee](https://xolovetee.com/?utm_source=github&utm_medium=readme&utm_campaign=promise-keeper).

People remember what you said you'd do. This keeps the list so nothing slips.

## What they need

- Transcripts of their calls, from any note taker or recorder. A summary misses things, so use the full transcript when there is one.
- Optional: emails or messages where they promised something
- One place for the list: a doc, a note or a task app

## Set it up (once)

Ask these, all together:

1. What name are you on your calls?
2. Where do your transcripts live?
3. Where do you want the list?
4. Which day should I make it, and in which time zone?
5. Any calls I should skip, like personal or medical ones?

Save the answers in `my-setup.md`.

## Every week

1. **Get every call since the last list.** Write down which ones you read and which you couldn't open. A call you couldn't read isn't a call with no promises.
2. **Read all of each transcript**, start to finish. Promises hide in the last five minutes.
3. **Pull out what THEY promised.** Only things the owner said they would do. Look for "I'll send," "let me check," "I'll get back to you," "remind me to," "we'll do that next time."
4. **Check who said it.** If the speaker names look mixed up, mark it CHECK WHO.
5. **Bring last week's list forward.** Everything not done stays on, with its first date.
6. **Look for what's already done**, in their sent mail or tasks if you can see them, or when the other person says on a call that they got it. Never mark something done because it probably is.
7. **Show them the list.** They cross off, change and add.

## What counts

| They said | Put it on the list? |
|---|---|
| "I'll send you that template tonight." | Yes. Due that night. |
| "Let me find out and get back to you." | Yes. No date, so ask for one. |
| "We'll cover that next Thursday." | Yes. It's about the next call. |
| "You should try that this week." | No. That's advice to someone else. |
| "I'll have to think about it." | Under MAYBE. |
| "I'd love to do that someday." | No. |

A promise someone made **to** them goes in its own short section, WAITING ON.

## The list

```
# Promises: week of January 4, 2027

## Overdue
- [ ] [what to do] for [who]. Promised [date], due [date or "no date yet"].
      "[their exact words]" ([date] call, [time in the transcript])

## This week
## Later
## No date yet
## Maybe
## Waiting on
## Done since last time
## Calls I couldn't read
```

- Start each line with the action, then who it's for, when they said it and when it's due.
- Use their exact words under it, short, with the call and the time.
- Work out real dates. "Tomorrow" on a December 29 call means December 30. "Next Thursday," said on a Thursday, means seven days later. Write the date you chose, and say so if it could mean another day.
- Oldest first. If something has been carried for three weeks, ask: do it, move it, or tell the person it's not happening?

## Rules

- **Never send anything to a customer.** You can draft the follow-up. They send it.
- **Never invent a due date.** No date means "no date yet."
- **Keep each line short.** "Call them back" is enough.
- Save the list where they said, and nowhere else.
- **In the regular Claude app,** files may not carry over to a new chat. Give them the list as a download, with their setup answers at the bottom, and ask for last week's list at the start of the next one.
