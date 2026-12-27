---
title: "Can AI Be Trusted in Court? Testing How Often AI Makes Things Up in Investigation Timelines"
date: 2026-12-28
tags: [study-notes, ai-safety, digital-forensics, beginner-friendly]
---

# Can AI Be Trusted in Court? Testing How Often AI Makes Things Up in Investigation Timelines

After a computer break-in, investigators build a timeline: a chronological record of everything the machine did, from opened files and launched programs to website visits and account logins. Even a single laptop can generate hundreds of thousands of timeline lines. Reading through all of it by hand takes hours or days, so it is easy to see why people paste chunks into an AI assistant and ask, *"Summarize what happened here."*

The real question is how often those summaries get the facts wrong, and what safeguards are needed if a case ends up in court.

## Confident mistakes do not hold up under cross-examination

Modern AI tools write smooth, convincing summaries, which makes small factual errors easy to miss. When legal evidence is on the line, two issues cause serious trouble:

1. **Making things up (hallucinations):** An AI can invent an event that never occurred, shift a timestamp by half an hour, mix up two user accounts, or jump to a dramatic conclusion (*"the attacker stole customer records"*) when the log only shows someone zipping a folder.
2. **Changing its story:** Ask an AI the exact same question twice and it can give slightly different answers, sometimes even on its strictest setting.

In court, judges evaluate whether an expert witness's method is scientifically reliable. That means knowing how often a tool makes mistakes, showing that its results are repeatable, and tracing every statement back to the original raw log entry.

## What past studies checked, and what is still missing

Recent studies have tested both cloud AI tools (like ChatGPT) and private local AI models (running offline on a lab computer) for drafting forensic reports and summarizing timelines. Most agree that AI can speed up early review, while warning against sending private case files to external cloud servers.

There is still a major blind spot in how many of those tests grade AI summaries. They often rely on general word-similarity scores that check whether the AI used wording close to a reference summary. A summary can score well on word similarity while getting one timestamp or username wrong, which ruins its value in an investigation.

We still need fact-by-fact measurements showing what kinds of mistakes different AI models make as timelines grow longer and noisier, and how much strict "cite your exact line number" rules actually cut down errors.

## How this project plans to test AI timeline assistants

This project sets up a repeatable test for AI timeline tools:

1. **Compare private offline AI and big cloud AI:** Test three open AI models running privately offline against three commercial cloud AI models across 45 public and synthetic timeline slices.
2. **Turn up the background noise:** Run every model on short clean slices, medium slices, and long noisy slices packed with normal everyday computer activity to see when real clues start getting missed or invented.
3. **Sort mistakes into four clear types:** Break every summary into individual claims and check each one against the raw timeline:
   - *Made-up event:* something that never happened in the log
   - *Wrong time:* a shifted timestamp or scrambled sequence
   - *Wrong person or file:* mixed-up accounts, computers, or filenames
   - *Unsupported leap:* claiming something was proven when the log does not actually say so
4. **Test practical guardrails:** Measure whether strict decoding settings, requiring an exact line number beside every claim, and running an automatic second verification pass lower error rates and improve consistency across three repeated runs.

## What could go wrong with the test itself?

Poking holes in the test design early surfaces three real risks:

- **Letting another AI do all the grading.** If one AI grades another AI's mistakes, both models can share the same blind spots. To avoid that, strict code checks every cited line number first, and human reviewers independently audit a blind sample to verify agreement.
- **Assuming "strict mode" guarantees identical answers.** Even on strict settings, computer math and silent cloud updates can introduce small differences between runs. Rather than assuming repeatability, the test measures it directly across three separate tries.
- **Confusing a good test score with courtroom approval.** Even a low error rate does not turn an AI into a witness. The goal is to establish safe guardrails for human-verified triage, never blind trust.

## Why this matters

For investigators, measured error rates and simple line-number checks replace guesswork and show how to use AI for early review without jeopardizing a case. For legal and policy readers, the results draw a clear boundary between AI-assisted triage and court-ready evidence.
