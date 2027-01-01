# Mnhgy · منهجي

**A study platform for one class, built and run by a student.**

Mnhgy puts the five courses of the term in one place for my class in the AI department: each course gets its own videos, quizzes and exams, material and recorded sessions, in one Arabic interface. Access is limited to classmates I approve one by one.

The source code is private. This repository is the public showcase: what the app does and how it is built.

## What it does

- **One page per course.** Expert Systems, Machine Learning, Data Visualization, Semantic Web and IoT, each with tabs for videos, quizzes and exams, material, and recordings.
- **Chapter videos.** Explainer videos per chapter, built from the doctor's own slides, with playback speed control (0.75x to 2x) and a watermark of the viewer's name and email on every frame.
- **Quizzes.** Multiple-choice questions, English question text with an Arabic explanation for every answer, right or wrong shown instantly.
- **Exams.** Timed full exams per course, essay or multiple choice depending on the course.
- **Access.** Google sign-in plus an owner-approved list. One approval opens every course, and revoking someone closes it again.
- **No downloads.** Videos and files open inside the app; there is no download button and no open media link.

## How it works

```mermaid
flowchart LR
  A["Next.js app<br/>course pages"] --> B["Google sign-in"]
  B --> C{"Approved list<br/>Sheets + Apps Script"}
  C -- approved --> D["Course content"]
  C -- pending --> E["Waiting for approval"]
  D --> F["Signed media links<br/>object storage"]
  A --> G["Quiz and exam banks<br/>kept as data in the repo"]
```

The access list is a Google Sheet with an Apps Script backend, so I can approve or revoke a student without a deploy. Media never passes through the app server: the course page asks for a short-lived signed link and the bytes come straight from object storage, which keeps the video traffic off the functions.

## Stack

- Next.js (App Router, TypeScript), Arabic RTL interface
- Google OAuth for identity, Google Sheets and Apps Script for the access list
- Object storage for lecture media, served through short-lived signed links
- Question banks for quizzes and exams kept as data files, so content changes ship without touching the UI
- Deployed with the Netlify Next.js runtime, previously on Vercel

## What it taught me

- **Access is a product decision, not a checkbox.** The first version let anyone in with an email typed by hand. It took one afternoon to see that this let anyone in as anyone, and the fix was to take the email from Google instead.
- **Media traffic has to leave the server.** Proxying video through the app was the reason the first deployment kept hitting hosting limits. Signed storage links fixed it.
- **Content outgrew the UI.** About 24 chapter videos, 22 files, 7 recordings and 19 quizzes with around 390 questions went in over three weeks, which is when keeping questions as data and not as components paid off.

## Status

Running for my class since December 2026. The source stays private; I am glad to walk through it in an interview or a call.
