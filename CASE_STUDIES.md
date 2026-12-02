# Case Studies — DevSecOps and the SDLC

Three short, realistic stories about bringing security into the way
software is built. Each one names the situation, the choice that was
made, what went wrong (or right), and the lesson. The README explains
the ideas; these stories show what they feel like when a real team
tries them under a real deadline.

## 1. The team that bolted a security gate onto the end of the pipeline

A team of eight developers shipped a web app every two weeks. They had
a CI pipeline that built the code and ran unit tests, and a security
team that reviewed releases once a quarter. After a penetration test
found a serious flaw in production — an API endpoint that let any
logged-in user read any other user's data — management ordered a fix:
a security scan as the last step of the pipeline, and no release could
go out until it passed.

The first release after the change never shipped. The scan flagged 47
issues, most of them in old code nobody had touched in months. The
pipeline was blocked, the release date slipped by a week, and the
developers started asking for the scan to be "temporarily" switched
off so they could ship. The security team, under pressure too, agreed
— and the gate quietly stayed off for the next three releases.

What eventually worked was moving the check, not removing it. The
team put a fast, lightweight scan on every pull request, so a developer
saw problems in their own change within minutes, and kept the full
scan as a weekly report instead of a release blocker. New code had to
be clean; old issues got fixed a few at a time, oldest and riskiest
first. Within two months the weekly report was down to a handful of
low-severity items, and the gate — now only blocking on new critical
issues — went back on without a fight.

**Lesson:** a security check at the end of the pipeline fails the same
way a security review at the end of a project fails: it finds problems
too late, in code nobody owns any more, and it gets switched off under
pressure. Put the check where the problem is created — on the pull
request, in the developer's own change — and treat the backlog of old
issues as a plan, not a blocker.

## 2. The team that drowned in scanner warnings

A small startup bought a SAST tool, turned on every rule, and pointed
it at their whole codebase on day one. The first scan produced over
2,000 findings. The two developers assigned to clear them spent a
week on it and got through about 60 — most of which turned out to be
false positives, like a "hardcoded password" flag on a test fixture, or
a SQL injection warning on a query that was already parameterised.

Morale collapsed. The developers stopped opening the scanner's
dashboard entirely, and the tool became something the company paid for
and nobody used. Six months later a real vulnerability — a path
traversal bug in a file upload — shipped to production, even though
the scanner had flagged it. It was buried on page 40 of the findings
list, under hundreds of warnings nobody trusted any more.

The recovery started with an honest admission: 2,000 findings is not
a to-do list, it is noise. The team picked the ten highest-risk rules,
turned the rest off, and tuned out the known false positives one by
one. The scanner now reports a dozen findings a week at most, and
every one of them gets looked at, because the team knows the list is
short enough to be real.

**Lesson:** automation is not free just because a machine does it.
A scanner that cries wolf 2,000 times trains people to ignore it,
which is worse than having no scanner at all. Start with a small set
of rules you actually understand, tune out the false positives, and
grow the rule set only as fast as your team can keep the findings list
believable.

## 3. The team that caught a flaw on a whiteboard

A team building a patient appointment system held a one-hour threat
modelling session before writing any code — just a whiteboard, a
diagram of the system, and the question "how would someone break
this?" A junior developer pointed at the diagram and asked what
stopped a patient from changing the appointment ID in the URL and
seeing someone else's booking. Nobody had an answer, because nobody
had thought about it yet.

Fixing it at that point cost nothing: the design changed so the server
checked that the logged-in patient owned the appointment before
returning it, and a test was written for exactly that case. The whole
change took an afternoon.

A year later, a sister team building a similar system without that
session shipped the same flaw, found it in a penetration test after
launch, and spent three weeks fixing it across the API, the web app,
and the mobile app — plus an incident report, plus a notification to
affected patients.

**Lesson:** shift-left is not a slogan, it is arithmetic. An hour on a
whiteboard costs less than a week of rework after launch, and a design
flaw caught before code exists is the cheapest security fix there is.
You do not need a formal method or expensive training to get this —
a diagram, an hour, and permission to ask "how would someone break
this?" is enough to start.
