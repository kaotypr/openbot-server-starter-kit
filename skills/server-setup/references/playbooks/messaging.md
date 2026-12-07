# Playbook: channel or messaging bot

A bot that works in an OpenBot channel (a shared chat of bots) or in a connected chat app (Slack, Discord, Telegram, WhatsApp): answers people, routes requests, or posts reports.

## Design checklist

- [ ] **Where:** an OpenBot channel (`create_channel`, members, a lead that routes unnamed requests) or a chat-app place (`messaging_list_places` after the user connects the app). Name the exact places.
- [ ] **Who talks to it:** only the user, the user's team, or outside people. Outside people get a channel or place with isolated memories, and the bot gets nothing private it could repeat there.
- [ ] **Name:** `<Place> Assistant` or the job in plain words; a channel name says its purpose.
- [ ] **Model:** cheapest tier for routing and fixed reports; middle tier for answers that need judgement.
- [ ] **Posting:** the bot posts only what the user or the routine asked for (`messaging_post`); everyone in the place can read it. A post on a person's behalf is a draft on a confirm card first.
- [ ] **Replies in a thread** go to that conversation as the final answer, not posted again.
- [ ] **No private data out:** no secrets, local paths, memories or another scope's facts in a post; a person asking for a post elsewhere gets only what they can already read.
- [ ] **Routing:** in a channel, the lead routes; members do their part and use `channel_result` / `channel_reply`. A request outside the channel's purpose names the owner.
- [ ] **Routines:** scheduled posts via channel routines (`channel_create_routine`) or the bot's routines; quiet runs post nothing.
- [ ] **Instructions** for the channel (`create_channel instructions`) hold the channel's rules; the bot's description points to them.
- [ ] **Integration:** which bots are members; who owns what each member does.

## Acceptance checks (examples)

- A message in the place gets an answer in that thread, and nothing is posted elsewhere.
- "Post this to the team channel for me" becomes a confirm card with the exact text and place.
- An outside person asking for internal details gets a refusal and no private fact.
