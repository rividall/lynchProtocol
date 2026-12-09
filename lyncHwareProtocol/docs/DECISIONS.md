# Decisions: {{PROJECT_NAME}}

Each entry says what was decided, why, and what else was on the table. This file holds what the other docs leave out: the reason behind a choice and the options that lost. Decisions about the product, its logic, its design and the way of working belong here, next to the technical ones that shape the system.

A decision is an entry here once the project owner has agreed to it. Until then it is an open decision in [TODO.md](TODO.md), with numbered options.

When a decision changes, its entry as it stood is copied to DECISIONS-HISTORY.md first (the file is created at the first change), with the dates it was in force and the reason for the change. The entry here is then rewritten to its current state and keeps its number. A withdrawn decision moves there whole, and its number stays unused.

*Last updated: {{DATE}}*

---

<!--
  HOW TO WRITE AN ENTRY

  ### D-01 The decision as one sentence
  - **Date:** YYYY-MM-DD
  - **Decision:** What was decided, in full.
  - **Reason:** Why this option. Give the thinking, and say who decided when several people can.
    "Project owner's choice" alone says who and leaves out why: add the reason when one was given,
    and write "No reason given" when none was.
  - **Alternatives:** The options that were on the table and lost. "None discussed" when there were none.
    Never invent an alternative or a reason.
  - **Affects:** The docs, parts or files that have to follow this decision.

  RULES

  - Numbers are fixed labels. A new decision takes the next free number. A number is never reused,
    so the sections below are in theme order and the numbers inside them can jump.
  - The title is the decision itself ("Each call starts fresh"), so a list of titles reads as a summary.
  - Other docs and code comments cite a decision by its number (D-07) and leave the reason here.
  - Group entries under theme headings that fit the project: system shape, product behavior, data,
    operation, process. For hardware: board and parts, power, enclosure.
  - What belongs here: a choice someone could later ask "why did we do it this way?" about.
    What stays out: a setting or an implementation detail that the code or another doc already shows.
  - An entry deduced from the project by an AI, with no confirmation from the project owner, carries
    one more line: - **Status:** Inferred, unconfirmed. Ask the project owner before relying on it,
    then remove the line or correct the entry. An entry with no Status line is confirmed.
  - Examples of titles: "The device is a Raspberry Pi Zero 2 W", "The battery is monitored by its own
    process", "The display stays on while charging", "NFC tags are used as bought, with nothing written".
-->

---

## Deferred

<!--
  Things the project owner set aside. They stay out of TODO.md and PROGRESS.md until raised again.

  | Item | State |
  |---|---|
  | Example: a second language | Set aside on YYYY-MM-DD: the first version is English only |
-->
