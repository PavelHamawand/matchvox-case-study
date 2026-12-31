# MatchVox
> A voice-first assistant that helps football coaches in smaller teams report matches, plan training and remember their squad.

## At a glance
- **What:** A web app where the coach talks and gets back a match report, a training session or an answer about the team.
- **My part:** My own project. I design and build all of it.
- **Status:** A hobby project under development. It is not sold, and billing is not switched on.
- **Built with:** Next.js, React, TypeScript, Supabase (Postgres, auth, row level security), Claude API, ElevenLabs speech-to-text and text-to-speech, Zod, Vitest, Playwright, GitHub Actions, Vercel.

## The problem
Coaches in smaller teams often do everything themselves. After the match they are supposed to write down what happened, follow up with players and plan the next session. Much of it never gets written, so the same observations are made again a few weeks later and then forgotten.

This project joins two of my interests, AI and football. I have also taken referee training with Skånes Fotbollförbund. My goal is to make analysis, reporting and follow-up as easy as talking about the match.

## What it does
- **Voice match reports.** The coach talks about the match in their own words. The app turns it into a structured report in Swedish or English that can be shared with a link.
- **Many spoken languages.** The coach can choose the language they speak, for example Arabic, Somali or Persian, and it is passed to the speech-to-text service.
- **Training plans.** It builds a session from the team profile, recent matches, the age group and a drill library with diagrams.
- **An assistant that looks things up.** The coach can ask about form, players or the next opponent. The assistant fetches the team's data with tools before it answers, and it can create a plan or a scouting report on request.
- **Memory that the coach can see.** It stores lasting facts about the team, such as preferences and principles, and uses them in later reports and plans. The coach has a page for that memory.
- **Match preparation.** Before a match the coach can create a plan with focus points and share it.

## How it works
The app is a Next.js project with server routes on top of Supabase. Speech goes to ElevenLabs for transcription. Claude does the language work, and ordinary code handles matching, counting and permissions. Report generation runs as a job with retries, so a failed model call does not lose what the coach said.

A match report from start to finish:

- The coach picks the match, sets the result and records a short voice note.
- The audio is transcribed, and the coach can edit the text.
- The model sorts the text into fields such as what worked and what to improve. It also lists follow-up questions for anything that is missing.
- The coach reviews the draft and submits it.
- A job writes the report. The coach can edit it and share it.
- After submitting, the app looks for patterns across matches and tidies the team memory in the background.

## Three decisions I would make again

### The coach is the author
A language model will happily fill an empty section with something that sounds right. For a match report that is the worst failure, because the coach no longer recognises their own team. So the model is told to sort and edit, and empty parts stay empty. There is a review step before the report is written, and the app asks questions where it lacks material.

When the coach edits a finished report, the app looks for lasting preferences in the change and can save them to memory. Fixing a wrong goalscorer is not treated as a preference.

### Code does the counting and the name matching
Early on it was tempting to hand everything to the model. But season totals added up by a model can be wrong while sounding confident. The assistant therefore gets those numbers from a function that calculates them. When a player is mentioned by name, code matches the name against the squad. If the match is ambiguous, the name stays as text and no player is guessed.

### Models are chosen per task, with tests
I do not use one model for everything. Text that the coach reads and internal sorting tasks have different needs. I keep a set of fixed test cases for the main tasks and compare models on them before switching. The tests look for invented content, names that were never in the input and empty sections that got filled.

This changed real choices. A newer small model was better at updating memory, but it sometimes dropped a goalscorer when reading a transcript. That task stayed on the older model.

## What I learned
- The hard part of a voice product is what happens after transcription: deciding what the model may change, and showing the coach what it understood.
- Memory needs maintenance. Saving facts is easy. Merging duplicates and retiring old ones took its own job, and the coach has to be able to see the result.
- External football data is not always there. The app has to say what it does not know and let the coach enter it by hand.

---

The source code is private. More about me and my other projects: [pavelhamawand.com](https://pavelhamawand.com)
