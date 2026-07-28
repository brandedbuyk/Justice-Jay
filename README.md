# ⚖️ Rights Defender — Brownsville Edition

> **A browser-based AI civics game built by a 7th grade Social Studies teacher. No developers. No budget. Just Claude and a vision.**

![Rights Defender](https://img.shields.io/badge/Subject-Civics%20%2F%20Bill%20of%20Rights-orange?style=flat-square)
![Grade](https://img.shields.io/badge/Grade-7th-black?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-HTML%20%2F%20JS%20%2F%20Supabase%20%2F%20ElevenLabs-orange?style=flat-square)
![Built With](https://img.shields.io/badge/Built%20With-Claude%20(Anthropic)-black?style=flat-square)
![School](https://img.shields.io/badge/School-BCMS%20Brooklyn%20NY-orange?style=flat-square)

---

## 🎮 Play the Demo

**[▶ Play Rights Defender (Public Demo)]([justicejay.netlify.app](https://justicejay.netlify.app))**

*4 playable scenarios · No login required · Works on any device*

> The full classroom version includes 12 scenarios, AI voice narration (Justice Jay + Mia), real-time Supabase database, and a live teacher dashboard. The demo above is sanitized for public viewing — no credentials, no data collection.

---

## What Is This?

Rights Defender is a browser-based educational game that teaches the Bill of Rights through Brownsville-grounded scenarios — situations drawn directly from the community where my students live.

Instead of reading about the 4th Amendment in a textbook, students play as the lawyer defending Jaylen, a 16-year-old stopped and searched on Sutter Avenue with no legal justification. They pick the strongest constitutional argument, back it up in writing, and hear the jury's verdict.

**The game was built entirely through conversation with Claude — an AI assistant by Anthropic. I wrote zero lines of code manually.**

---

## The Problem It Solves

Standard civics instruction presents rights as abstract legal concepts. For students in Brownsville — a community with deep experience with policing, housing courts, and the juvenile justice system — that abstraction is a barrier, not a scaffold.

Rights Defender makes it personal:

- **Jaylen** gets stopped on Sutter Avenue (4th Amendment)
- **Marcus** is questioned for 5 hours without Miranda warnings (5th Amendment)
- **Andre** waits 8 months on Rikers without trial (6th Amendment)
- **Keisha** is ordered to stop filming a police arrest on a public sidewalk (9th Amendment)

These are not hypotheticals to my students. These are Tuesday.

---

## Features

| Feature | Description |
|---|---|
| **12 Scenarios** | All 10 amendments, Brownsville-grounded, 7th grade reading level |
| **Tricky NOT-violated cases** | 2 scenarios where the right was NOT violated — students must identify which |
| **Three-argument system** | One strong argument, one plausible, one wrong — students must choose and defend |
| **Raised writing bar** | Min 80 characters + must name the amendment, cite a case fact, and use reasoning language |
| **Bonus point system** | +1 for citing real Supreme Court cases (Miranda, Terry v. Ohio, Gideon, etc.) |
| **Justice Jay** | AI avatar guide in BCMS orange blazer — coaches students through every phase |
| **Mia (Read to me)** | ElevenLabs voice reads any section aloud — built for multilingual learners |
| **Real-time database** | Every response saved to Supabase as students play |
| **Teacher dashboard** | Live filterable table of all student responses, arguments, and written work |
| **CSV export** | One-click download of all student data |
| **School branding** | BCMS orange and black throughout, Justice Jay wears the school blazer |

---

## Tech Stack

| Tool | Role | Cost |
|---|---|---|
| **HTML / CSS / JavaScript** | Entire game — single `.html` file | Free |
| **Claude (Anthropic)** | Wrote all code through conversation | claude.ai subscription |
| **Supabase** | Real-time database for student responses | Free tier |
| **ElevenLabs** | AI voice for Justice Jay and Mia | ~$6/month Starter |
| **Netlify Drop** | Hosting — drag and drop deployment | Free |
| **Google Sites** | Classroom embed (game works; voice requires Netlify URL) | Free |
| **Adobe Firefly / Canva AI** | Justice Jay avatar image generation | Free tier |
| **Python (Pillow)** | Background removal on avatar PNG | Free |

---

## The 12 Scenarios

| Level | Amendment | Case | Verdict |
|---|---|---|---|
| 1 | 1st Amendment | Fire in the Cafeteria — Marcus's bomb prank | ⚠️ NOT Violated |
| 2 | 2nd Amendment | The Corner Store Owner — Mr. Raymond's license denied | Violated |
| 3 | 3rd Amendment | Tents in Betsy Head Park — National Guard base camp | ⚠️ NOT Violated |
| 4 | 4th Amendment | Stopped on Sutter Ave — Jaylen searched without cause | Violated |
| 5 | 5th Amendment | Questioned Without a Lawyer — Marcus, 5 hours, no Miranda | Violated |
| 6 | 6th Amendment | Waiting on Rikers — Andre, 8 months, no trial | Violated |
| 7 | 7th Amendment | The Landlord's Court — Johnson family denied jury trial | Violated |
| 8 | 8th Amendment | Solitary for a Teenager — Darius, 45 days isolation | Violated |
| 9 | 9th Amendment | The Right to Record — Keisha films police arrest | Violated |
| 10 | 10th Amendment | Federal School Takeover — Congress mandates curriculum | Violated |
| 11 | 4th Amendment | The Gun on the Desk — officer enters locked classroom | NOT Violated |
| 12 | 4th Amendment | The Weapon in the Window — officer enters private home | Violated |

> Levels 11 and 12 are designed as a pair — the same plain view doctrine leads to opposite legal results depending on whether the space is a school or a private home. This is the highest-order thinking in the game.

---

## Pedagogical Design

### Why Brownsville Scenarios?
Students engage more deeply when they see themselves in the content. Every character, location, and situation in Rights Defender was chosen because it reflects something real in the Brownsville community.

### The Three-Argument System
Each scenario presents three arguments:
- **Strong** — uses the amendment correctly and specifically
- **Okay** — identifies the right issue but argues too vaguely
- **Weak** — reflects a common misconception

### Raised Writing Bar
The final version requires:
1. The amendment named specifically
2. A fact from the case cited
3. A reasoning word used (because, therefore, this means, which proves)

Live checkboxes show students which criteria they've met as they type.

### NOT Violated Scenarios
Two scenarios are designed as traps for students who have learned the pattern "government action = rights violation." Students who read carefully will identify these. Students who pattern-match will lose — and learn something more durable than the right answer.

---

## How It Was Built

Every line of code was written by Claude through conversation with the teacher:

1. **Described the game concept** to Claude in plain English
2. **Designed scenarios** together — Claude wrote drafts, teacher revised for community accuracy
3. **Iteratively improved** — pasted screenshots of bugs, described what was wrong, Claude fixed it
4. **Added features one at a time** — voice, avatar, teacher dashboard, scoring
5. **Deployed** to Netlify via drag and drop

Total teacher time investment: approximately 10-12 hours spread over two weeks.

---

## Repository Contents

```
rights-defender/
├── rights_defender_demo.html     # Public demo — 4 scenarios, no credentials
├── rights_defender_case_study.docx  # Full build documentation
└── README.md
```

---

## Running Locally

No setup required:

```bash
git clone https://github.com/brandedbuyk/Justice-Jay.git
open rights_defender_demo.html
```

Works in Chrome, Safari, Firefox, and Edge. Optimized for Chromebooks.

---

## Replication Guide

1. **Create a Supabase account** (free) — set up a `game_responses` table
2. **Create an ElevenLabs account** (~$6/month) — get two voice IDs
3. **Open Claude** at claude.ai — describe your game concept, subject, and scenarios
4. **Iterate** — paste screenshots of anything that looks wrong, Claude fixes it
5. **Deploy** to Netlify Drop — drag, drop, done

---

## About the Builder

**Kendrea Griffith** — 7th Grade Social Studies Teacher, Brownsville Collaborative Middle School, Brooklyn, NY

I built this because my students deserve to see their community in their curriculum. I built it with AI because I had a vision and no budget, no developers, and no time to learn to code.

---

## License

MIT License — free to use, adapt, and build on.

---

*Built ByK at Cultura AI Studio · Powered by Claude (Anthropic)*
