# PCChangeTracker Free

PCChangeTracker Free is a Windows desktop app built to help investigate **what changed in the system before a problem started**.

It does not try to repair Windows automatically and does not pretend to guarantee exact causality.

Its purpose is simpler and more useful:

- detect recent system changes
- analyze them according to the selected problem context
- prioritize them
- group them into meaningful recent-change stories
- highlight top suspects
- guide where to start looking first

---

## What problem it solves

When something starts failing in Windows, many users do not know what changed before the issue appeared.

PCChangeTracker Free helps reduce blind troubleshooting by showing recent changes in areas such as:

- startup
- network
- Windows Update
- installed software
- drivers
- services

Instead of treating all changes as equally important, it tries to surface what looks more relevant in the selected context.

---

## What PCChangeTracker is

PCChangeTracker Free is:

- a Windows desktop troubleshooting aid
- a recent-change investigation tool
- a practical way to narrow down what changed before a problem

---

## What PCChangeTracker is not

PCChangeTracker Free is **not**:

- an antivirus
- an EDR
- an automatic repair tool
- a cloud platform
- a multi-user system
- a remote support tool
- a perfect causality engine

It does **not** claim:

- “this is the exact cause”
- “this will fix the problem automatically”

Its value is helping answer a more realistic question:

**What changed in Windows before the problem started, and what deserves review first?**

---

## What the Free version includes

PCChangeTracker Free currently includes:

- detection of recent system changes
- local persistence with SQLite
- contextual analysis based on problem type
- suspicion scoring
- priority labels
- top suspects
- what to check first / next
- grouped recent change stories
- source summary
- event or group detail
- simple TXT export

---

## Detected change sources

PCChangeTracker Free currently tracks changes in:

- Startup
- Network
- Windows Update
- Software
- Driver
- Service

---

## Supported problem types

- General view
- Network / Internet
- After install or update
- Startup / strange behavior

These contexts help the app change priorities and guidance depending on the kind of issue being investigated.

---

## Supported languages

PCChangeTracker Free v1.2 supports:

- Spanish
- English

This applies to:

- interface texts
- generated reasons
- investigation guidance
- recent-change stories
- TXT export

---

## Typical use cases

PCChangeTracker Free is useful when:

- something started failing and you do not know what changed
- network or internet behavior became unstable
- system behavior changed after installing software or updates
- startup became worse
- Windows started behaving strangely without an obvious reason

---

## Screenshots

### Spanish

**Overview**  
![PCChangeTracker Free v1.2 Spanish Overview](assets/screenshots/pcchangetracker_free_v1.2_01_overview_es.png)

**Story + Detail**  
![PCChangeTracker Free v1.2 Spanish Story Detail](assets/screenshots/pcchangetracker_free_v1.2_02_story_detail_es.png)

### English

**Overview**  
![PCChangeTracker Free v1.2 English Overview](assets/screenshots/pcchangetracker_free_v1.2_03_overview_en.png)

**Story + Detail**  
![PCChangeTracker Free v1.2 English Story Detail](assets/screenshots/pcchangetracker_free_v1.2_04_story_detail_en.png)

---

## Current release

Current public release:

**PCChangeTracker Free v1.2**

You can download the latest Windows build from the **Releases** section of this repository.

---

## Version highlights — v1.2

Main improvements in v1.2:

- added Spanish / English support
- improved consistency of visible texts
- guidance, reasons, stories, and export now follow the active language
- internal cleanup of user-facing text generation
- packaging improvements for release quality

---

## Important notes

PCChangeTracker Free is designed to help with investigation, not to replace full diagnosis.

Please keep these limits in mind:

- a detected change is **not automatically** the root cause
- some noisy sources, especially services, may require interpretation
- results are meant to guide investigation, not fake certainty

This is a practical troubleshooting aid, not a system that pretends to know everything.

---

## Why this project exists

Windows problems often begin after something changed, but that change is not always obvious.

PCChangeTracker Free exists to make that investigation less blind by showing recent system changes in a way that is:

- structured
- prioritized
- contextual
- easier to review

---

## Final note

PCChangeTracker Free is built around one practical question:

**What changed in Windows before the problem started?**