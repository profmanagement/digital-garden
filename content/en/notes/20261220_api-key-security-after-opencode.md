---
title: "Saturday Morning, 100% Usage: What the OpenCode Incident Taught Me About API-Key Security"
description: Stolen API keys, a distillation attack and an unpatched PHP. Eight practical steps to keep the damage small when a key leaks.
author: Maik
written_by: 80% human
status: published
type: seedling
category: AI
aliases:
  - API-Key Security
  - OpenCode Incident
tags:
  - security
  - api-keys
  - opencode
  - llm
  - open-source
  - local-first
language: en
translation: 20261220_api-key-sicherheit-nach-opencode
source:
related:
  - "[[20261003_opencode-meets-academic-cloud]]"
created: 2026-12-20
modified: 2026-12-20
version: v01
---

# Saturday Morning, 100% Usage: What the OpenCode Incident Taught Me About API-Key Security

## Introduction

Picture a developer on a quiet Saturday morning. The smell of fresh coffee fills the kitchen. The laptop is still closed, and the phone buzzes once. Then again. Then a third time.

The first message says: _"You have reached 80% of your monthly usage."_ The second says 100%. The third is an invoice.

Nobody has touched the laptop overnight. No agent was left running, no forgotten loop, no runaway script. And yet all night long, something has been using the developer's API key, asking a frontier model hard questions, one after another, in endless loops, like a swarm of bots that never sleeps.

That is roughly what some OpenCode users woke up to in October 2026. I keep thinking about it, because it could easily have been me.

## Why would anyone attack an open-source coding tool?

Why OpenCode? It's not a bank. That was my first thought.

API keys are the real currency in the AI world. A key to a frontier model, or to a distribution provider such as OpenCode that gives you access to a range of models, is like a prepaid card that anyone can use. Stolen keys can be resold, used to run expensive workloads for free, or combined with harvested payment data and tokens.

OpenCode linked the incident to a "large-scale distillation attack". This means that you put complex questions to a strong model, record its detailed reasoning, and use those answers to train a cheaper model of your own. What usually costs a fortune in API fees can be done at scale, and someone else pays the bill. To be fair, OpenCode hasn't explained in detail how the breach and the distillation attack are connected, or whether this is organised crime or a black market. But the economic motive is obvious.

Attackers look for prey where the most valuable things sit and where a leak is easy to exploit. OpenCode doesn't have the walled garden and in-house AI infrastructure of the big platforms. Its value is the platform itself, which connects thousands of people and gives them access to a range of powerful models. Yeah, and once those keys were collected on one server, that server became a very attractive target.

OpenCode cannot be seen as an isolated case. A few days later, PHP had its own wake-up call: PHP2Shell, two flaws that let attackers take over servers without logging in, affecting versions going back more than a decade. The mechanism is different, but the pattern is the same. A single open component sits underneath millions of servers, the underfinanced PHP developer team carries a huge responsibility, and old versions keep running in places where nobody can check them anymore. Open source is attractive prey not because it's weaker, but because it's _everywhere_, and because so much of it rests on so few shoulders.

## What I take away from it

This could mean that we should look for more local-first strategies, and I'm part of that crowd. But **local-first doesn't automatically mean safe.** The real catch of this story is that it moves the responsibility to me. What follows are some preliminary thoughts on what I can learn from the incident. I developed them with Claude at my side, to expand my knowledge as a non-technical person worried about data safety.

**1. Take inventory of my keys**

- Write a simple table with these columns: _key name, provider, where it's stored, which tool uses it, created on, spending limit_.
- Go through the obvious places: editor settings, agent config files, `.env` files, shell profiles (`.zshrc`, `.bashrc`), browser extensions, and web tools I've signed up for.
- Scan my project folders and repos with a secret scanner such as _gitleaks_ or _trufflehog_ to find keys I've forgotten to hide.
- Delete every key I can't explain.
- ✅ Done when: every active key has a row in the table, and the table has no unknowns.

**2. Keep keys local and out of shared places**

- Be cautious before entering a key into any web service, and ask: _does this tool also work with a local config?_ If it does, use that.
- Store keys in a password manager or the system keychain, not in plain-text notes on my computer.
- Add `.env` to `.gitignore` in every project, and never paste keys into chats, issues, forms or screenshots.
- If a key has ever appeared in a repo or chat, revoke it, even if I deleted the message.
- ✅ Done when: no key of mine is stored on a third-party server unless I need it there.

**3. Shut down legacy systems for good**

- List everything I've ever set up: VPS instances, test deployments, old domains, cloud projects, trial accounts.
- For each one, decide: _keep and maintain_, or _delete_. "Later" isn't an option.
- When deleting: revoke its keys, delete its data, close the account, and remove its DNS entries.
- Put a reminder in my calendar to repeat this check once a year.
- ✅ Done when: everything still running has a reason to run and someone (me) who looks after it.

**4. Cap the damage with limits**

- Open the billing settings of each AI provider I use and switch to prepaid credit or set a hard spending limit where they offer one.
- Set usage alerts at 50% and 80% of what I normally spend.
- Pick the limit by asking: _what am I willing to lose if this key leaks tonight?_
- ✅ Done when: no key of mine is connected to unlimited billing.

**5. Build my red button before I need it**

- Make a one-page note in my password manager listing each provider with a direct link to its key-revocation page.
- Write down how to stop running agents: which processes, which servers, which scheduled tasks.
- Do a test run: revoke and replace one key and time it.
- ✅ Done when: I can revoke every key in under five minutes, even from my phone.

**6. Use one key per job and more than one provider**

- Create a separate key for each tool and project, named so I can recognise it (e.g. `opencode-laptop-blog`).
- Make sure I have at least one alternative provider or a local model set up, so one revoked key doesn't stop all my work.
- ✅ Done when: revoking any single key breaks only one thing.

**7. Give agents only the access they need**

- Before installing an agent, check what it can reach: files, terminal, network, credentials.
- Run agents in a project folder, not my home directory, and use the permission prompts instead of turning them off.
- Remove agents, plugins and extensions I no longer use.
- ✅ Done when: I could explain to someone else what each agent on my machine is allowed to do.

**8. Patch what I run**

- List the open source software that runs exposed on my servers (PHP, CMS, plugins, libraries).
- Subscribe to security announcements for each one, or enable automatic security updates.
- Replace versions that no longer get updates instead of hoping nobody notices them.
- ✅ Done when: nothing I run is on an unsupported version.

---

## Saturday morning, a few weeks later

Back to that Saturday morning. Same coffee, same quiet kitchen, and the phone buzzes once.

This time it says: _"Your key for project X has reached its 10-euro prepaid limit (or the 5h limit of your subscription) and is now being paused."_

Maybe that's an agent I forgot to stop. Maybe it's something worse. Either way, the key is capped, it's only one of several, and I know exactly where to revoke it. I finish my coffee first and will complete the work later.

Security doesn't mean closing every tiny hole. It means that when one is open, the damage stays small, and I know where my keys are, including the ones I left in an old drawer.
