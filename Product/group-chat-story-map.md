---
status: draft
owner: TBD
date: 2026-12-14
---

# Group chat story map

## What is this doc?

A story map of one core White Noise task: starting a group chat and keeping it working. Read the table left to right as the story. Each step lists what exists today, where it breaks, and the smallest fix that would let someone finish the story.

The map is a trial. The steps come from the current app and open issues, and still need checking against people using the app. Correct the map whenever watching someone use White Noise shows it's wrong.

> [!CAUTION]
> This repo is public. Record only anonymous findings here, never names or identifying details of the people we watch.

## The story

**Who:** someone setting up a private group for friends, family or a team.
**Starts:** they decide to create a group.
**Ends:** weeks later, everyone in the group still sends and receives messages, including people who went offline, changed phones or joined late.
**It worked when:** every invited person joins, every message reaches every member, and nobody has to understand relays or key packages to get there.

## The map

| Step | What the person does | What exists today | Where it breaks (open issues) |
| --- | --- | --- | --- |
| **G1** Start a group | Taps new group, names it, adds a photo | New group flow with setup, photo and recovery from a failed creation | None known |
| **G2** Add people | Finds friends by name, npub or QR | Recipient search, follow indicator, large-group warning | Nobody is told when a member's app lacks group features ([android#4389](https://github.com/marmot-protocol/whitenoise-android/issues/4389)). Personal invites open to the app, not the inviter ([android#4412](https://github.com/marmot-protocol/whitenoise-android/issues/4412)). Oslo 2025: "No contacts found" confused people on first load ([[ux-testing-off-2025]]) |
| **G3** Invitees join | Friends see the invite and join | Invites appear in the chat list | Invites can disappear ([android#2452](https://github.com/marmot-protocol/whitenoise-android/issues/2452)). A recovery rejoin looks like an ordinary invite ([android#4987](https://github.com/marmot-protocol/whitenoise-android/issues/4987)) |
| **G4** Everyone talks | Sends text, photos, video and voice notes | Messaging, replies, reactions, media | Large attachments are held in memory ([android#2284](https://github.com/marmot-protocol/whitenoise-android/issues/2284)). Some video and media retry failures ([android#4902](https://github.com/marmot-protocol/whitenoise-android/issues/4902)) |
| **G5** Hear about new messages | Gets notified while the app is closed | Background notifications | Reliability and battery ([android#2692](https://github.com/marmot-protocol/whitenoise-android/issues/2692), [android#3290](https://github.com/marmot-protocol/whitenoise-android/issues/3290)). Deleted messages stay in notifications ([android#3323](https://github.com/marmot-protocol/whitenoise-android/issues/3323)) |
| **G6** Fall behind and catch up | Goes offline, changes phone or reinstalls, then comes back | Group recovery and catch-up | Sync problems go unexplained ([android#3152](https://github.com/marmot-protocol/whitenoise-android/issues/3152)). The catch-up question is long and frequent ([android#4359](https://github.com/marmot-protocol/whitenoise-android/issues/4359)). Old messages alert as new after recovery ([android#2212](https://github.com/marmot-protocol/whitenoise-android/issues/2212)). Admins have no way to re-sync a stuck member ([android#4897](https://github.com/marmot-protocol/whitenoise-android/issues/4897)). Oslo 2025: 10 of 14 people completed "move to a new phone" |
| **G7** Change who's in the group | Adds or removes people, changes admins, leaves | Member and admin management | Membership and admin state can disagree between devices ([android#1946](https://github.com/marmot-protocol/whitenoise-android/issues/1946)) |

Relay problems sit underneath G4 to G6. People shouldn't have to notice them ([android#3165](https://github.com/marmot-protocol/whitenoise-android/issues/3165), [android#2509](https://github.com/marmot-protocol/whitenoise-android/issues/2509)).

Issue links are from a first pass over issue titles. Confirm each during triage and move it if it belongs to a different step.

## Release line

**Smallest successful release:** every step either succeeds or shows what went wrong.

- G3: invites never vanish without a visible state (android#2452).
- G5: notifications arrive reliably (android#2692).
- G6: a member who fell behind is told what's wrong and how to fix it (android#3152, android#4359, android#2212).

**Below the line for now:** improvements that help no step finish, such as following everyone in a group (android#4015), a member's last message on their profile (android#4892), sender photos in wide bubbles (android#5269), pinned messages (android#1368), scheduled messages (android#1369) and auto-joining trusted invites (android#3441).

## How we'll know it's working

- Share of invites that end in a join
- Share of messages that reach every member, and how long they take
- How often groups need recovery, and how often recovery succeeds

These depend on opt-in usage data, so read them alongside what we see when people use the app.

## For agents using this map

- Before building a user-facing group feature, name the step it serves (for example "G6").
- If no step fits, say so and leave the decision to the owner. Don't add a step yourself.
- Treat "below the line" as out of scope unless the owner moves it.
- Propose map changes in a pull request. Don't change the release line without owner approval.
