# Common Mistakes in DevSecOps

The README has a short table of these. This file goes one step further: each mistake with a small story of how it actually happens, what it costs, and what to do instead.

## 1. Buying a scanner and calling it DevSecOps

**How it happens:** A team installs a security scanner, ticks a box, and keeps working exactly as before. Code is still reviewed for features only, secrets still end up in commits, and nobody owns the findings the scanner produces.

**What it costs:** The scanner finds real problems and nobody fixes them. After a few months the findings list is so long that everyone ignores it, and the team is less secure than before — because now they think they are covered.

**Do this instead:** Change the process around the tool. Decide who reads the findings, how fast a serious one must be fixed, and what blocks a release. A scanner with an owner and a deadline is a control. A scanner without either is decoration.

## 2. Blocking every release on every finding

**How it happens:** The pipeline is set to fail on any finding, including low-risk ones. Releases start failing daily. Developers cannot ship, so they start deploying by hand, skipping the pipeline entirely.

**What it costs:** You lose the pipeline — the one thing that was actually enforcing the checks. The team now ships with no checks at all, and blames security for it.

**Do this instead:** Block only on serious findings. Put the rest on a fix list with real deadlines, and review the list weekly. A check people can live with survives. A check they cannot live with gets worked around.

## 3. Ignoring false positives instead of fixing them

**How it happens:** A tool flags the same harmless pattern on every build. Nobody tunes the rule, because tuning feels like extra work. People learn to click past the alerts without reading them.

**What it costs:** Alert fatigue. The day a real finding appears in the same list, it gets clicked past too, because it looks like all the others.

**Do this instead:** When a rule cries wolf, fix the rule. Turn it off for that project, narrow it, or fix the code it keeps flagging. A quiet alert list is one people actually read.

## 4. Treating security as the team that says "no"

**How it happens:** Security sits apart, reviews things at the end, and mostly sends back rejections. Developers start seeing security as the enemy and stop asking questions early, when questions are cheap.

**What it costs:** Problems are found late, when they are expensive, and developers hide risky shortcuts instead of asking for help with them.

**Do this instead:** The security team should act like coaches, not gatekeepers. Build guardrails — secure defaults, templates, fast feedback — and answer questions quickly. If the safe way is also the easy way, people take it without being told.

## 5. Trying to do everything at once

**How it happens:** A team reads about DevSecOps and tries to add threat modelling, five scanners, secrets management, and full monitoring in one month.

**What it costs:** Nothing gets finished. Half-configured tools produce noise, nobody trusts any of them, and the team gives up and goes back to how things were.

**Do this instead:** Start with one check and get it working properly — dependency scanning is a good first one. Then add the next. Small, working, and actually used beats big, perfect, and ignored.

## 6. Forgetting the "operate and monitor" stages

**How it happens:** A team secures the build and the release, then moves on to the next feature. Patching, access reviews, and backups are nobody's job.

**What it costs:** The system is secure on launch day and slowly rots. A library with a published vulnerability sits unpatched for a year. A backup that has never been tested fails when it is finally needed.

**Do this instead:** Treat operating as part of the work, not after it. Patching on a schedule, reviewing who still has access, and testing a restore are ongoing jobs with named owners.

## 7. "Everyone is responsible" with no named owner

**How it happens:** The team agrees security is everyone's job. A vulnerability is found, and each person assumes someone else is fixing it. Weeks pass.

**What it costs:** The issue sits open while everyone waits for someone else. Shared responsibility without a name attached becomes nobody's responsibility.

**Do this instead:** For each system, write down who owns security decisions and who fixes what, by when. Shared responsibility still needs a named owner.

## How to use this file

If you are starting out, pick one mistake from this list that sounds familiar and fix just that one. Then come back for the next. Fixing one real habit is worth more than reading about seven.
