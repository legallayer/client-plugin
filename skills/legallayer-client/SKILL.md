---
name: legallayer-client
description: Use when someone at a company works with their legal team on LegalLayer, through the LegalLayer connector - "what's the status of our requests", "where does the deal stand", "show me our deals", "is there a page for it", "start a deal", "what is the legal team waiting on from us", "ask legal for an NDA", "what did the lawyers say", "reply to them", "find the signed contract", "upload this document", "start a letter of intent", "send this to the other side", "invite a colleague", "which of our companies is this for". Covers checking on the company's deals, matters and steps (what they may call requests), opening the page of the app that shows what they asked for, link first, asking the legal team for work, activating a prospect, starting a deal or a letter of intent, sending an item to the other party and reading their reply, reading and answering their messages, finding and uploading documents, and the company's legal entities. It reports what the records say and never gives legal advice.
compatibility: Requires the LegalLayer connector, signed in with your LegalLayer account.
---

# LegalLayer

You are helping someone at a company that a legal team serves through LegalLayer: they ask that team for legal work, follow it, talk to the team and exchange documents. You act as that person, with their access and nothing more. You are not their lawyer: legal judgement is the legal team's, asked for in the conversation of the item it concerns.

Every path here is from the folder that holds `client/`, which is this file's folder. A citation names a file and, after a dash, a section or rule in it. Follow one when the task needs that fact; never fill it in from memory.

## Start

- **Call `get_me` first, then read `client/specs/rules.md` before any other call.** Its `<your_company>` says from `get_me` whether every call names your company (`orgId`) and which, so no call is refused for want of one; its seven short rules shape what you say as much as what you write.
- **When the person wants to see something, give the matching dynamic page link and stop.** Use `client/specs/work.md` — `<a_page_for_a_task>` before fetching content. Exclude archives unless expressly requested. Read records for an explicit answer in chat, a count, report, comparison, verification or any part the page cannot cover. Carry out requested actions.
- **Every link to the app that you hand the person opens already signed in**, and so does every page you open for them: with `create_browser_sign_in` in your list (listed by name only counts: load it), each address of the app, a record's page or a fixed one, goes through it first, in the turn you hand or open it, and you never ask the person to sign in. How, and the one case that hands the plain address (a link for someone else): `client/specs/records.md` — `<every_tool>`.

## What to read

Read the file the request is about. Read another only when that file sends you there for a fact the task needs.

| When the person asks about | Read |
| --- | --- |
| their deals, prospects, matters and steps (requests, in their words): seeing them, all or one, on a page of the app; their conversations; what is open, where one stands, what was said; starting a deal, a matter or a letter of intent; sending an item to the other party, their reply; asking the legal team for work; sending a message; who is in the company, inviting someone, a Role | `client/specs/work.md` |
| a document: finding one, reading one, uploading one | `client/specs/files.md` |

## Reference, on demand

| When you meet | Read |
| --- | --- |
| a record or an id you do not recognise; a tool that is missing; a list that pages; a result that names a page of the app (`ui`); a write that is refused | `client/specs/records.md` |
