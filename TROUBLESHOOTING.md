# Troubleshooting DevSecOps Problems

Things go wrong when you add security to a pipeline. Most of the
time the problem is not the tool — it is a setting, a missing step,
or a check that was set up stricter than anyone realised. This file
covers the problems that come up most often, what usually causes
them, and what to try first.

---

## 1. The pipeline is blocked and nobody can ship

**Symptom:** every build fails at a security step, releases stop,
and developers start asking how to skip the pipeline.

**Likely cause:** the scan is blocking on findings that are not
actually serious — low-severity issues, or findings in code that
is not reachable in production.

**What to check first:**

- Read the failing step's output properly. Which rule failed, and
  on which file and line? "Security check failed" on its own tells
  you nothing.
- Count how many findings are blocking. If it is dozens, the rule
  set is probably too strict, not the code.

**Fix:**

- Change the gate so it blocks only on high and critical findings.
  Put the rest on a fix list with a deadline (see section 5 of the
  README). A gate that blocks everything teaches people to work
  around the pipeline, which is worse than a gate that blocks only
  the serious stuff.

---

## 2. Dependency scanning flags a library with no fix available

**Symptom:** the scanner reports a vulnerable library, but there
is no newer version to update to yet.

**Likely cause:** the vulnerability is real but the fix has not
been released, or the library is no longer maintained.

**What to check first:**

- Is the vulnerable part of the library actually used? A library
  can have a vulnerable function that your code never calls.
- Is there an advisory with a workaround, such as a configuration
  change that avoids the vulnerable feature?

**Fix:**

- If the vulnerable code is not reachable, record that decision
  (which library, which version, why it is not reachable) and move
  on — but set a reminder to re-check when a new version appears.
- If it is reachable and there is no fix, look for a maintained
  replacement library. If there is none, add a compensating control:
  extra input validation in front of the vulnerable feature, or
  extra monitoring around it. Do not just silence the warning and
  forget about it.

---

## 3. The secrets scanner flags something that is not a secret

**Symptom:** a build fails because the scanner thinks a test
string, an example key in the docs, or a random-looking ID is a
real password or API key.

**Likely cause:** scanners match patterns, not meaning. A string
that looks like a key will be flagged even if it is a placeholder.

**What to check first:**

- Open the flagged file. Is the value real, or is it an example?
  A real secret is one that actually grants access to something.

**Fix:**

- Replace example secrets in docs and tests with obviously fake
  values, like `EXAMPLE-KEY-DO-NOT-USE`, so the scanner stops
  matching them.
- For the rare genuine false positive, add an explicit allow-list
  entry for that exact string, with a comment saying why it is
  safe. Never allow-list a whole folder or a whole rule — that
  hides the next real leak too.

---

## 4. A deployment fails a configuration check that passed in testing

**Symptom:** the same build passes all checks in the test
environment and fails in production, usually on a settings check.

**Likely cause:** the production environment was set up by hand,
or someone changed a setting directly in production, so it no
longer matches the checked template.

**What to check first:**

- Compare the production settings with the infrastructure-as-code
  files. The difference is usually one setting someone changed
  "just for now" and forgot to put back.

**Fix:**

- Change the setting in the template, not by hand in production,
  and redeploy from the template. That way the fix is recorded and
  the next deployment does not undo it.
- If people keep changing production by hand, take away direct
  access and make the pipeline the only way to deploy. That sounds
  strict, but it is the only way the checks mean anything.

---

## 5. Alerts fire all day and nobody reads them

**Symptom:** the monitoring channel gets hundreds of alerts a day.
People mute it. A real problem then sits unread for days.

**Likely cause:** alerts were set up for everything that *could*
go wrong, instead of for the things that *need a person right now*.

**What to check first:**

- Pick the last 50 alerts and sort them: how many needed action,
  and how many were just information? If most were information,
  the alert rules are the problem, not the system.

**Fix:**

- Split alerts into two groups. Things that need action now
  (a login from a new country on an admin account, a storage
  bucket becoming public) stay as alerts. Everything else becomes
  a dashboard or a daily summary that someone reads once a day.
- Review the rules every month. Every alert that fires and is
  ignored is a rule to fix or delete.

---

## 6. A legacy system cannot be scanned or put in the pipeline

**Symptom:** an old system has no automated tests, no build
pipeline, maybe hardcoded secrets, and nobody left who fully
understands it. The team does not know where to start.

**Likely cause:** the system was built before any of this existed,
and rebuilding it is not an option.

**What to check first:**

- What is the highest-risk thing about it? Usually it is one of
  three: it is reachable from the internet, it holds sensitive
  data, or it has accounts nobody has reviewed in years.

**Fix:**

- Do the cheap protections first, in this order: put monitoring
  on it, review who has access and remove the accounts that should
  not be there, and patch what can be patched. That covers the
  worst cases without touching the code.
- Then improve it gradually, one piece at a time. Add a pipeline
  for the next change instead of for the whole system at once.
  "Start small" is not a compromise — it is the only approach
  that actually gets finished.

---

## 7. Two tools disagree about the same code

**Symptom:** one scanner says a file is fine and another flags it,
or the same tool gives different results on two developers'
machines.

**Likely cause:** the tools are running different rule sets or
different versions, or one of them is scanning an old copy of
the code.

**What to check first:**

- Check the versions. If one machine runs an older scanner, its
  results are out of date.
- Check which rules are enabled in each tool. Two tools with
  different rules will always disagree sometimes — that is normal.

**Fix:**

- Pin the tool versions in the pipeline so every run uses the
  same versions. Do not let each machine use whatever version
  happens to be installed.
- When two tools genuinely disagree, read the flagged code
  yourself. A tool is a hint, not a verdict. If the code is
  safe, record why; if it is not, fix it.

---

## A quick checklist when something breaks

1. Read the actual error message, not just "it failed".
2. Find out what changed since the last time it worked.
3. Check versions — of the tool, the rules, and the code.
4. Fix the cause, not the symptom. Silencing a check is not a fix.
5. Write down what you found, so the next person does not start
   from zero.

---

*Written as a personal learning project. The fixes here are the
ones that work in practice on small projects — bigger teams will
have more formal versions of the same ideas.*
