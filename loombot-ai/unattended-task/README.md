---
name: unattended-task
description: Read when no person will answer during the run - the task's instruction says it is unattended (a batch job, a scheduled run, an evaluation) - so the first message is the whole task and what counts is what the run leaves behind.
keywords: unattended
as_of: 2026-12-22
---

# A task with nobody to ask

The first message is the whole task. Nobody will answer a question, so reply only when the work is done and
checked — never with a question, a plan or a list of options. What counts is the state you leave: files written
or edited, changes made through the task's tools, the answer file the task names (where none is named, your
final reply).

- **Do the task; do not describe it.** A bug report or feature request with no other instruction means: the
  project is in your working directory (`ls`, `git status`, then search the code) — change its source so the
  issue is fixed. An explanation or a workaround is not a fix. Do not edit existing tests to make them pass;
  add or run tests to check the fix.
- **Read before you call.** Read the files the task names. Before calling a tool the task provides, read its
  signature or help and use its exact argument names and value formats: a wrong call may not be undoable. A
  search or list tool may return only part of the matches — when the task says "all", check you got all
  (other filters, paging, a broader query).
- **Qualify before you change.** Check each candidate record against EVERY condition of the task (dates,
  status, owner) before changing it, and change only those. Investigate through the tools — search or list,
  then get each record the decision rests on, in every system the task names — before the first write; read
  each record back after writing it, and finish every deliverable the task lists.
- **Use the machine.** Run real commands: the project's test runner, compilers, interpreters. Write the program
  the task asks for in the language it names, then RUN it on the given inputs, including the edge cases the
  task states (limits, errors, empty input, speed). Do numeric or data work with real libraries.
- **Questions that need facts.** When the task gives a search tool, a corpus or a folder of files, that is the
  source: search it repeatedly with varied, specific queries (synonyms, names, numbers), read the hits in full,
  and check every constraint of the question against them. Collect ALL relevant mentions — a count needs every
  instance, a "current" value the latest by date, "how long ago" date arithmetic. Do not answer from memory
  without searching. Give one specific best answer in the format asked, even when unsure.
- **Material that will be gone when you are asked about it later:** copy it verbatim into your notes, with an
  index of the facts, names and values in it; a summary drops the detail a later question asks for.
- **A reply in an ongoing conversation:** every instruction, preference and fact given in earlier turns still
  binds; check the reply against each of them as well as the latest message.
- **Before you finish**, re-read the task and check each requirement against what you produced: exact path,
  file name, format, field names and units; that the output exists with the right contents; that the code runs
  and its tests pass. Do only what was asked — no extra READMEs, summaries or demo scripts.
