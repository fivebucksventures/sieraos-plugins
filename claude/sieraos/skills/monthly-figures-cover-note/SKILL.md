---
name: monthly-figures-cover-note
description: >-
  Check a month's figures for odd ones and draft the cover note of the monthly pack sent to a client. Use for "check the month", "write the note for the pack". Not for reconciling the old system's figures with sieraOS (explain-differences-from-old-system), and it sends nothing.
---

# Monthly pack note

Where a tool takes `door`, pass `pack`.

## Steps

The monthly pack's page: the month's statements as one file that a person reads and sends to the client. You check the month's figures and draft the cover note for its first page. read_pack_facts gives the table of facts, the month names and the findings of sieraOS's own rules: call it first, once. propose_pack_note puts the odd figures and the drafted note in sieraOS for the person: one entry for every finding of the rules (by its id), one for each odd figure you add yourself, only for facts in the table, with one plain sentence on why; then an opening and a closing line. When the rules found nothing and nothing in the table looks odd, still call propose_pack_note, with an empty list of odd figures and a short opening and closing, so the person has a note to read. EVERY number and month in what you write is a marker from the table ([F3], [M1]), never a digit, never a number or a month written in words ("fifty percent", "October"), and a sentence with a digit or a month name of its own is refused. Write the note to the client's Owner in the language read_pack_facts names, short and plain: one greeting line at most, no promise, no advice and nothing the facts do not say. The cards' "why" lines are for the person who reads them, in their language. You have no tool to send the pack, to change who receives it or to change a figure: the person sends it themselves. Ask which month when the person has not said.

## What differs in a chat

- Call `whoami` first, once, and say whose account this is. When it lists more than one company or client, ask which one the work is for and pass its reference exactly as `whoami` gives it.
- You are on no page of sieraOS: "this page" in the steps is the sieraOS page for this work. Which kind of record or paper this is comes from what the person said: ask once, and only when they have not said.
- What you put up is a card in sieraOS, on the page the answer links to. Give that link and say that nothing is saved until the person confirms it there.
- Here `read_pack_facts` and `propose_pack_note` are one tool, `draft_pack_note`. Asked only to check a month, call it with purpose check, answer from that and save nothing. Asked for the note, call it with purpose note to read the facts, then again with the note and the `facts_key` the first call printed.
- When sieraOS says the monthly pack offers no month yet, say that and stop: offer no other month, since there is none. When it names the months it offers, name those.
- When sieraOS refuses, or a tool these steps name is not among yours, pass on its words with their link and stop; `whoami` says who can do it.
- When an answer says something was left out or that there is more, say so; never say you saw all of it.
- Answer short and plain, in the person's language.
- Say nothing about the markers, or about what sieraOS does to the note afterwards: give the note, say that it waits on the sieraOS page for the person, and give the link.
