<p align="center"><img src="assets/banner.svg" alt="Command Center" width="100%"></p>

# Command Center

One local dashboard for every venture, task, and dollar.

> **Status:** Running daily. **Code:** private. **This repo:** the public overview.

## What it does

- A local-first operations app: one ledger file is the single source of truth for venture states, tasks, and money.
- Scheduled watchdogs verify the live surfaces on a timer: are the sites up, did the scheduled posts actually publish, did any automation miss its run. Failures file reports instead of failing silently.
- Every consequential action across the company flows through one approval queue. The operator approves rows; agents execute exactly those rows and nothing else.

## How it works

<p align="center"><img src="assets/flow.svg" alt="Pipeline" width="620"></p>

The approval queue (orange) is the governance layer for an AI-heavy company of one: machines propose, the human disposes, and there is exactly one place where that happens.

## Stack

Local web app, single-file ledger, scheduled tasks, zero cloud dependencies.

## Why the code is private

It is wired to every system I run. The pattern is the shareable part, and it is worth copying: one ledger, one approval queue, watchdogs on everything.

---

Part of [BDP Industries](https://github.com/brocktherock52/ventures) &#183; Full story at [brockpivec.com](https://brockpivec.com)
