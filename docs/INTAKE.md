# What to have ready before your first search

A sentence or two is enough to start: the agent asks what you are after, writes it down, and searches
live postings. This page is the fuller checklist for the two things that make the difference — a brief
specific enough to judge a posting against, and the optional background material that sharpens it.

Nothing here is required up front. Fill what you have, leave the rest, and deepen it later; the brief is
a document the agent rewrites on request, not a form you submit once.

## The five-line minimum

If you give nothing else, give this:

```text
Role:            what you want to do, and at what level
Location:        where, or how remote (country matters — work authorization is usually unstated)
Compensation:    a floor, in words: "at least ~$180K base"
Dealbreaker #1:  what rules a posting out even if everything else fits
Dealbreaker #2:  what you refuse to have in your day-to-day
```

That is enough for a provisional brief and a first search. The rest of this page is what turns it into a
brief that filters well.

## Make every line checkable

The brief is read next to a posting's text, so an item earns its place when a reader could confirm it
from the posting. Feelings do not filter; observable conditions do.

| Instead of | Write |
|---|---|
| "good culture" | "fewer than 20 people, ships weekly, written-first" |
| "decent pay" | "at least ~$180K base, equity noted but not required" |
| "work-life balance" | "no on-call rotation, evening calls with the US not expected" |
| "room to grow" | "a path to staff, or a team with someone senior to learn from" |
| "interesting product" | "developer tools or healthcare infrastructure; not advertising" |

Anything a posting does not state is treated as unknown, never as a negative — that is why an unstated
compensation band does not eliminate a role, and why a must-have that a posting is silent on comes back
to you as a question rather than a rejection.

## The brief, dimension by dimension

For each one, say what you want, how much it matters, and what would break it. Skip anything you
genuinely don't care about — "don't care" is an answer, and leaving a heading empty is fine.

1. **Role** — function, title, seniority, scope, day-to-day, and whether the job is an individual
   contributor or a manager.
2. **Industry, domain, mission** — the kind of product or problem, and the domains that are off the table.
3. **Company** — size, stage, culture in observable words, reputation.
4. **Compensation** — base, bonus, equity, benefits, and the minimum acceptable, stated as text.
5. **Location and arrangement** — remote, hybrid, or onsite; geography; travel; relocation; the
   paperwork you can and cannot work under.
6. **Work-life balance** — hours, intensity, on-call, PTO, flexibility.
7. **Growth** — learning, promotion path, mentorship, skill development.
8. **Team and management** — team size, manager style, reporting lines, access to leadership.
9. **Tools, stack, methods** — what you want to work with day to day, and what you won't.
10. **Stability versus risk** — how early a company you are willing to join, and what would make it a no.
11. **Hard constraints** — anything that is an automatic no.

## Four buckets, not a ranking

Once you have said enough, the items sort into four buckets, and the bucket is the whole of an item's
importance — there are no weights or scores anywhere in this system:

- **Must-haves / dealbreakers** — absent or violated means an automatic reject. Phrase each as a binary
  condition a reader could check.
- **Strong preferences** — a strong match hits most of them.
- **Nice-to-haves** — pluses, not requirements.
- **Red flags** — their presence makes a posting worse.

A posting that clears every must-have but hits only some strong preferences is a *moderate* match, not a
strong one: right role and right location is not the same as the role you actually described.

The exact shape of the document — front matter, Summary, then the four buckets — is the copyable
[preferences template](../skills/job-preference-interview/templates/preferences.example.md).

## Optional: background material

A resume, cover letter, or notes from earlier applications can be shared in the conversation, or kept in
the workspace for later. It is **background evidence**: the agent uses it to judge whether you are
plausibly qualified for a posting and to keep its reasoning honest about your experience. It never
silently becomes a must-have, and where it contradicts what you said, what you said wins.

The workspace reserves a path for it, `workspace.master_resume_path` in
[the config template](../skills/job-search/templates/config.example.yaml), default `resumes/master.md`.
Useful things to have in it:

- A one-line headline: role, stack, years.
- Each of your last three to five roles: company and what it does, title and dates, team and scope,
  two to four results with numbers, the stack, and why you left.
- Skills split into strong, working knowledge, and tools.
- Languages, and your work authorization for the countries you named in the brief.
- Anything that must not be mentioned — a company you left badly, a salary you will not disclose.

## Search parameters

Three more inputs decide what gets pulled, and they live in
[the config template](../skills/job-search/templates/config.example.yaml) rather than in the brief:

- **Queries** — two or three, each a job title or keyword set as job boards write it, plus a location.
  Boards match their own vocabulary, so the terms are usually the English ones a company would post.
- **Sources** — which job boards and company boards to search. The supported ones, and what each
  behaves like, are in the [agent-data reference](../skills/agent-data-reference/SKILL.md).
- **Cadence** — how often the search runs on its own, if at all. It is off until you agree to it, and
  the agent says what a cadence costs to keep before it is installed.

## What the agent does with it

It drafts the brief, shows it to you, and searches. Each posting is either relevant or not, and if
relevant a weak, moderate, or strong match, with a sentence of reasoning that cites the posting against
your brief. There is no score, no weighting, and no auto-apply: it filters and explains, and the
application stays yours.
