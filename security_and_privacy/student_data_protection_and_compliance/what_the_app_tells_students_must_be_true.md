# What the app tells students about their data must be true

> **Category:** security_and_privacy › student_data_protection_and_compliance · **Matters at:** before deployment · **Sources:** our own check, 2026-12-07, prompted by [S027](../../SOURCES.md#s027) · **Updated:** 2026-12-07

## What we found

We read what students see on the Help, Settings and first-run consent screens, and compared it with the code.

| What the app says | What the code does |
|---|---|
| A button labelled **"Delete everything"**, described as removing "your skill graph, every mark and answer it was built from, and your profile" | It clears M04 Memory only. The student's answers stay in M06 (`TurnRecord.text`), and their marks, with a copy of the answer, stay in M13 (`Evaluation`). After deleting, the page itself says "Your interviews' notes stay with the interview engine" |
| Consent screen: "download or delete **all of it** from Settings, any time" | Same gap |
| Help: "**Your browser** turns speech into text" | Where the voice engine is running, the recorded answer is sent to Groq for transcription. The browser's own recogniser runs at the same time for the live caption (see [where_student_data_goes_outside_our_servers](where_student_data_goes_outside_our_servers.md)) |
| Consent screen, "What we keep": answers, marks and the skill graph | Nothing on it says that answers and voice are sent to outside AI providers |
| Help: the placement cell sees "how many practised, **which topics are weak across a batch**" | They see two weekly totals. The topic view isn't built (see [the_platform_does_not_know_about_colleges](../../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md)) |
| Help: "Report a problem" opens "the platform's **public tracker**" | It links to the Platform_Shell repo on GitHub, which has been private since 2026-12-02. Students can't open it |

## Why it matters

- **"Delete everything" is a promise about a legal right.** It is the one to fix first (see [erasure_must_reach_every_module](erasure_must_reach_every_module.md)).
- **Consent only counts for what the student was told.** A student who wasn't told their voice goes to another company hasn't agreed to it.
- **Direct students make it sharper.** They have no college to explain it to them.

## Before any real student signs in

- [ ] "Delete everything" deletes everything, in every module. Until it does, the button and its text say exactly what is removed and what stays.
- [ ] The consent screen says which providers receive answers and voice, and why.
- [ ] The Help answers on speech, on what placement staff see and on reporting a problem match the code.
- [ ] "Report a problem" goes somewhere a student can reach.

## Keep doing after launch

- [ ] When a data flow changes, the sentences that describe it change in the same pull request.

## Open questions

- Where should problem reports go? A form in the app would also work for students with no GitHub account.
