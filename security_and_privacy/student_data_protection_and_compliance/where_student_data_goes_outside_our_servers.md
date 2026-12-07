# Where student data goes outside our servers

> **Category:** security_and_privacy › student_data_protection_and_compliance · **Matters at:** before deployment · **Sources:** our own check, 2026-12-07, prompted by [S027](../../SOURCES.md#s027) · **Updated:** 2026-12-07

S027 says a buyer should be able to explain "what data moves, in which direction, under whose permissions". This is our answer so far. It corrects an earlier note, which named only the text of answers.

## What leaves

| Data | Goes to | When | Kept by us? |
|---|---|---|---|
| **The student's recorded voice** | Groq (`whisper-large-v3-turbo`), through M11 `asr.py` | Every spoken interview answer, when the voice engine is running | M11 drops it after transcription. Keeping a recording is a separate feature that needs consent |
| **The student's live speech** | The browser's own speech recogniser | While the student talks, for the live caption. It is also the fallback when M11 can't transcribe | No |
| **Answers as text** | Groq and NVIDIA | The interviewer (M06) and the scorer (M13) | Yes, in M06 and M13 |
| **Group discussion speech** | Depends on settings: ElevenLabs, an OpenAI-compatible service such as Groq, or local Whisper | During a group discussion | To check |
| **What the AI participants say in a group discussion** | Microsoft Edge's voice service, used unofficially | When that voice option is on. Their lines can repeat what the student said | — |

**What stays:** the interviewer's voice is made on our own server (Chatterbox), so the questions are not sent to a voice company.

**The browser recogniser needs checking.** As we understand it, Chrome and other browsers send this audio to their own makers' servers. If so, one spoken answer goes to two companies. Confirm it for Chrome, Edge and Safari before writing the privacy notice.

**Not traced yet:** slides for vivas (M20), the counselor (M16), the coding and aptitude modules, and goals (M22).

## How it applies

- **"Student data on your college's servers"** is true for storage only. The public profile's comparison table says it without that limit.
- **A voice is more sensitive than text.** Name it separately in the consent, the privacy notice and the pilot charter.
- **Each provider's terms matter:** does it keep the data, for how long, and may it train on it? We haven't checked any of them.

## Before any real student signs in

- [ ] This table is complete for every module.
- [ ] Each provider's retention and training terms are checked and recorded with the date.
- [ ] The consent screen, privacy notice and pilot charter name the providers, and name voice separately.
- [ ] Decide whether the browser's live caption stays on when the voice engine is already transcribing.

## Keep doing after launch

- [ ] Adding or changing a provider updates this table and the privacy notice before it ships.

## Open questions

- Would a college accept voice going to a provider abroad? If not, transcription has to run on our own server.
