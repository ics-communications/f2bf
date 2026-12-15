# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Adult learners in Free to be Faithful (F2BF) courses and on the ICS / F2BF email lists: thoughtful Christians interested in faith, culture and public life. Courses are pitched at non-specialists ("accessible for a non-specialist audience"). Many readers also read *Christian Courier*; some are rethinking their faith or walking alongside someone who is.

Staff audiences: Héctor Acero Ferrer, Director of Lifelong Learning, runs the F2BF courses and owns course evaluations; Mark (communications) builds and maintains the site.

## Product Purpose

f2bf.icscanada.edu is the home of Free to be Faithful, the lifelong learning initiative of the Institute for Christian Studies (ICS): six-week online seminars on Zoom (two hours a week, 6:30 PM ET), curated resources, community events and conferences. Success on most pages is a visitor who registers for a course or event; on utility pages (registration, feedback, course evaluation) it is a completed form.

## Positioning

A graduate school in the Reformational tradition, affiliated with the University of Toronto, offering serious but accessible courses where honest questions about faith are welcome. "Not a political movement" but a discipleship practice.

## Operating Context

- Static HTML on GitHub Pages (repo `ics-communications/f2bf`), shared `assets/css/global.css`, nav and footer markup copied into each page (`_includes/` holds the reference copies).
- Forms post to Google Apps Script web apps owned by ics-communications@icscanada.edu; server code lives in git-ignored `_scripts/`.
- Some pages are deliberately public but unlisted (not in the nav, `noindex`), e.g. `/feedback` and `/course-evaluation`; they still carry the full nav and footer so they feel part of the site.
- Course evaluations go out by email from Héctor with the link and a shared passcode; responses land in a Google Sheet shared with haceroferrer@icscanada.edu.

## Capabilities and Constraints

- Fees: $400 CAD non-credit; $1,500 CAD for credit.
- Never say or imply scholarship funding or bursaries are available.
- Never publish internal enrolment numbers, scarcity claims or internal planning.
- Course evaluations are anonymous to the instructor: no names or emails collected. One shared passcode, enforced server-side; each course closes two weeks after its last class unless a round sets its own date.
- Canadian English.
- Future (undecided): an admin side so course-evaluation rounds can be set up without Mark, owned by the program rather than the communications account.

## Evidence on Hand

- Course listings, dates and instructor bios: `f2bf-courses/index.html` (past course dates survive in git history and JSON-LD).
- None on hand: testimonials fit for publication, enrolment figures.

## Product Principles

- Utility pages should feel like part of the site, not a third-party form.
- Ask only what informs the next decision; respect participants' time.
- Anonymity is about the instructor never being able to trace a response.
