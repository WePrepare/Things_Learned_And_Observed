# Forms must not turn away real people

> **Category:** website › landing_and_marketing_pages · **Matters at:** website build · **Sources:** [S031](../../SOURCES.md#s031) · **Updated:** 2026-12-07

## What to learn

- **A form can look healthy while its rules reject the people we want.** If we only count accepted forms, a rejected buyer leaves no trace. (S031)
- **Each rule must protect a real need.** (S031)

  | Field | Don't | Do |
  |---|---|---|
  | Name | Require first and last names, or block accents, apostrophes or other scripts | One full-name field, kept as typed |
  | Email | A long custom rule; blocking "+" addresses; forcing a work domain | A basic check for typos, then a confirmation |
  | Phone | Digits only, one country's length | Accept +, spaces and brackets. Make it optional |
  | Organisation | Only names on a short list | Offer "other" |

- **Say which field is wrong, why, and how to fix it.** Keep everything else the person typed. (S031)
- **Don't show an error before they finish typing,** and clear it once it is fixed. (S031)
- **Test real edge cases all the way through,** from the browser to wherever the record ends up. (S031)
- **Measure attempts, errors and recoveries,** not only completed forms. (S031)

## How it applies to WePrepare

Checked 2026-12-07 on the sign-in, which is the first form a student meets:
- **The email rule is good.** It accepted Gmail, "+" addresses, apostrophes, long college domains and a Hindi address, and rejected two real typos.
- **The wording is not.** The field is labelled "College email" with the placeholder `you@college.edu`. Any address works, but a direct student with Gmail is told otherwise. This now contradicts the decision to let students sign up alone.
- **The name is one optional field.** Good.
- **A student's account is tied to their email for ever.** Their id is calculated from the address, and we found no way to change it. College addresses are often closed after graduation; a student who used one would lose their history.

## Build in from day one

- [ ] The sign-in says "Email", and explains that a personal address works.
- [ ] The enquiry form has one name field, a forgiving phone field (optional), and "other" for the college.
- [ ] The test set runs through the whole route: accents, one-word names, a name in another script, "+" emails, and phone numbers with a country code.
- [ ] Attempts and rejected fields are counted, without storing what was typed.

## Before students can sign up on their own

- [ ] A student can change their email and keep their history.

## Open questions

- Should we suggest a personal address at sign-up, because college ones expire?
