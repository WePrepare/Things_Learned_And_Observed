# Things Learned and Observed

What we read, what it says, and what it means for WePrepare. Everything is sorted by topic, so when we finalize the deployment and build the website, every relevant lesson sits in one obvious place.

## Where to look

| When you are… | Open |
|---|---|
| Finalizing the deployment | [deployment/](deployment/), [security_and_privacy/](security_and_privacy/), then [checklists/deployment_readiness_checklist.md](checklists/deployment_readiness_checklist.md) |
| Building the website | [website/](website/), then [checklists/website_launch_checklist.md](checklists/website_launch_checklist.md) |
| Looking for an article we read | [SOURCES.md](SOURCES.md) |

## Categories

| Folder | Holds |
|---|---|
| [deployment/](deployment/) | Hosting, environments, CI/CD, databases, logs and metrics, scaling, backups, infrastructure cost |
| [security_and_privacy/](security_and_privacy/) | Sign-in, roles, API hardening, secrets, student data and the law, vulnerable dependencies |
| [website/](website/) | Being found (SEO, AI search), landing pages, app UX, frontend speed, accessibility |
| [ai_and_llm/](ai_and_llm/) | Models and providers, prompting, evaluation, token cost and rate limits, guardrails, retrieval and agents |
| [voice_video_and_realtime/](voice_video_and_realtime/) | Text-to-speech, speech-to-text, turn-taking and latency, faces and avatars, streaming |
| [testing_and_quality/](testing_and_quality/) | End-to-end tests, API and contract tests, load tests, release gates |
| [product_and_growth/](product_and_growth/) | Onboarding, retention, user research, the interview-prep domain, competitors, go-to-market |
| [business_and_legal/](business_and_legal/) | Model and asset licences, terms and privacy policy, pricing (internal only), incubation |
| [engineering_practice/](engineering_practice/) | Architecture, code organization, team workflow, open-source practice |
| [checklists/](checklists/) | Every action the notes call for, in the order we would do them |

Each category's README lists its subtopic folders and every note in them.

## How notes work

- **One file per topic, not per article.** When a second article covers the same topic, it goes into the existing note under its own source ID.
- **An article that covers several topics is split.** Each part goes to the note it belongs to.
- **What the source says and what it means for us stay apart.** Every note has both sections. Numbers we have not checked are marked *unverified*.
- **Observations, not copies.** Notes hold the points and short quotes. The article stays at its link in [SOURCES.md](SOURCES.md).
- **Every action is in a checklist.** A "Do this" item in a note is also in the matching checklist, linked back to the note.

Each note opens with one line: its category, **Matters at** (`before deployment`, `website build`, `after launch` or `reference`), its sources and the date it was last updated.

Template: [_templates/note_template.md](_templates/note_template.md).

## Naming

- Folders and files use lowercase `snake_case`, with no dates and no numbers.
- A file name states the topic or the conclusion precisely: `serve_html_not_javascript_to_ai_crawlers.md`, not `perplexity_article.md` or `seo_notes.md`.
- A subtopic folder is created when its first note arrives. Its name is the one already listed in the category README.
- Sources are numbered S001, S002, … in the order we read them.
