# Stage-by-stage checklist

A short, practical checklist for each stage of the pipeline. It is
not a list of tools to buy — it is the minimum question each stage
should be able to answer before work moves to the next one. If a box
cannot be ticked, that is information, not a failure to hide.

## Plan

- [ ] The data this feature touches is named (what it is, how
      sensitive, who may see it).
- [ ] The abuse case is written down in one sentence: "a user could
      misuse this by …"
- [ ] Security requirements are acceptance criteria, not a separate
      document nobody reads.

## Code

- [ ] No secrets in code or config committed to the repo; secrets
      come from a secret store or environment.
- [ ] Input from users, files and other services is validated on
      the server side.
- [ ] Dependencies added in this change are pinned and were checked
      before being added, not after.

## Build

- [ ] The build runs in a clean environment, not on a developer's
      laptop.
- [ ] A list of what went into the artifact (dependencies and
      versions) is produced with the build.
- [ ] The artifact is signed or checksummed so later stages can tell
      it is the one that was built.

## Test

- [ ] Security tests cover the abuse case from the Plan stage, not
      only the happy path.
- [ ] A dependency scan and a static scan run here, and their
      findings have an owner and a date, not just a report.
- [ ] Test data contains no real customer records.

## Release

- [ ] Every scan finding above the agreed severity is either fixed
      or accepted in writing by a named person.
- [ ] The release notes say what changed in a way a support person
      could act on.
- [ ] Rollback is a tested step, not a hope.

## Deploy

- [ ] The thing deployed is byte-for-byte the artifact that passed
      the tests.
- [ ] Production configuration (keys, endpoints, debug flags) is
      checked, not assumed to match staging.
- [ ] The deploy can be watched: someone knows which dashboard or
      log says it worked.

## Operate

- [ ] Patching has a cadence and an owner, including for libraries
      nobody remembers adding.
- [ ] Backups are restored on a schedule to prove they work.
- [ ] Access to production is reviewed when people change roles,
      not once a year.

## Monitor

- [ ] Failed logins, permission denials and error spikes are logged
      and actually looked at.
- [ ] Alerts go to a person who can act, with enough context to
      start.
- [ ] Incidents feed back into the Plan stage: the next feature's
      abuse case is written by someone who read the last incident.

## How to use this

Do not try to tick every box in week one. Pick the stage where your
last surprise came from, tick its boxes for the next few changes,
and add one stage at a time. A checklist that is half honest is
worth more than one that is fully ticked and fictional.
