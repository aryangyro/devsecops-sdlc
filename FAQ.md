# DevSecOps FAQ

Short answers to questions that come up when a team first tries to add
security checks to its delivery pipeline.

## Does DevSecOps mean developers do all the security work?

No. It means security checks and decisions happen where the code is
written, instead of only at the end. Developers fix the findings their
change introduced, while security specialists still set the rules,
review the risky designs, and investigate real incidents.

## Which check should we add first?

Start with the one that catches the most common problem for the least
friction. For most teams that is dependency scanning, because updating
a vulnerable library is usually a small, clear fix. Add secret scanning
next; a leaked key is cheap to prevent and expensive to clean up.

## What if a scan blocks every release with false positives?

Do not turn the scan off. Tune it: mark the known false positives with
a reason and an expiry date, fail the build only on new high-severity
findings, and report the rest. A gate people trust gets fixed; a gate
people hate gets bypassed.

## How is this different from a penetration test?

A penetration test is a deep, occasional check by a specialist. Pipeline
checks are shallow but run on every change. You want both: the pipeline
catches the everyday mistakes early, and the test looks for the clever
attack paths automation cannot see.

## Who owns a vulnerability found in production?

The team that owns the service. Security helps judge severity and
whether it was exploited, but the fix, the deploy, and the follow-up
belong with the service owners, the same as any other production bug.
