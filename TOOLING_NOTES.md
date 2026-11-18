# Tooling notes — what each DevSecOps check actually does

The `README.md` explains the ideas. This file is about the tools:
what each kind of check does, what it catches, what it misses, and
when a small team should bother with it. No specific products are
recommended here — the categories matter more than the brand names,
and most of these have a free option that is good enough to start.

---

## 1. SAST — static analysis (reading the code)

**What it does:** scans your source code without running it, looking
for known bad patterns — SQL built from strings, hardcoded passwords,
unsafe functions, that kind of thing.

**What it catches:** bugs you wrote yourself, in your own code.

**What it misses:** anything in a library you imported, anything that
only goes wrong when the program actually runs, and bad logic that
looks like perfectly normal code.

**When to start:** early. Most code hosts can run a basic SAST scan on
every pull request with almost no setup. The first run will find a lot
of noise — spend an hour sorting real findings from false alarms, or
people will learn to ignore the tool.

## 2. Dependency scanning (checking your libraries)

**What it does:** looks at the libraries your project depends on and
checks them against a list of known vulnerabilities.

**What it catches:** the very common case where *your* code is fine but
a library you use has a known hole in it.

**What it misses:** brand-new vulnerabilities nobody has reported yet,
and problems in how *you* use a library (a safe library used badly is
still bad).

**When to start:** as soon as your project has any dependencies at all,
which is almost immediately. This is the highest-value check for the
least effort — one command, and it usually just works.

## 3. Secrets scanning (finding keys and passwords in code)

**What it does:** searches your code and your git history for things
that look like API keys, passwords and tokens.

**What it catches:** the classic mistake of committing a real key and
only noticing months later.

**What it misses:** a secret that is disguised or split across lines,
and — importantly — it cannot *remove* a secret that is already in
your git history. Once a key has been pushed, assume it is public and
rotate it.

**When to start:** before your first real commit, if you can. At the
very least, turn it on before the repo holds anything real.

## 4. DAST — dynamic analysis (attacking the running app)

**What it does:** runs your application and probes it from the
outside, like an attacker would — trying odd inputs, looking for error
messages that leak information, checking headers and forms.

**What it catches:** problems that only exist when the app is running:
misconfigured servers, missing headers, forms that accept dangerous
input.

**What it misses:** anything behind a login it cannot get past, and
code paths it never reaches. It also tends to be slow.

**When to start:** later than the others. Get SAST and dependency
scanning working first. DAST is worth it once you have a staging
environment that looks like production.

## 5. Container and image scanning

**What it does:** if you ship your app in a container, it checks the
image — the operating system packages and libraries inside it — for
known vulnerabilities.

**What it catches:** outdated base images and system packages with
known holes, which your normal dependency scan never sees.

**What it misses:** your own application code (that is SAST's job).

**When to start:** the day you start using containers. A base image
that is six months old can easily carry dozens of known issues.

## 6. What no tool does for you

No scanner will tell you whether your access control is correct, or
whether your threat model makes sense, or whether your team will
actually follow the process when a deadline is close. Tools find known
patterns. Judgement — what matters most, what to fix first, what the
tool got wrong — is still a human job. That is why the pipeline needs
a person who reads the results, not just a green tick.

---

## A sensible order for a small team

1. Dependency scanning — cheapest win, do it first.
2. Secrets scanning — prevents the most embarrassing mistake.
3. SAST on every pull request — catches your own bugs early.
4. Container scanning — once you use containers.
5. DAST against staging — once you have a staging environment.

You do not need all five on day one. One working check that people
actually look at beats five checks that everyone ignores.
