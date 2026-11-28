# Glossary — DevSecOps and the SDLC

A fuller glossary for the terms used in this project. The README has a
short glossary; this file adds the terms that come up when you actually
start working with pipelines, scans, and releases, with a bit more
detail on each one.

## A–C

**Artifact** — The thing a build produces: a compiled program, a
container image, a zip file. The pipeline deploys the artifact, not the
source code. If you can rebuild the same artifact from the same commit,
you know what is running.

**Blameless post-mortem** — A review after an incident that asks what
went wrong in the system, not who to blame. People only report mistakes
honestly if they are not punished for them.

**Build** — Turning source code into something that can run: compiling,
packaging, bundling. A build that fails stops the pipeline before
anything is deployed.

**Canary deployment** — Releasing a new version to a small group of
users first (say 5%), watching it, and only then rolling it out to
everyone. If something is wrong, only a few people are affected.

**CVE (Common Vulnerabilities and Exposures)** — A public list of known
vulnerabilities, each with an ID like CVE-2021-44228. When a scanner
says a library has a CVE, this is what it means.

**CVSS (Common Vulnerability Scoring System)** — A score from 0 to 10
that rates how bad a vulnerability is. 9–10 is critical, 7–8.9 is high.
Teams often block a release only above a certain CVSS score.

## D–M

**Deployment** — Putting a build where users can reach it: a server, a
container platform, a cloud service. Deployment is the step where a
misconfiguration (an open port, a public bucket) does the most damage.

**Drift** — When a running system slowly stops matching what is written
down in code or configuration. Someone fixes something by hand on a
server, nobody writes it down, and months later nobody knows what the
server actually is. Infrastructure as code exists to stop drift.

**Feature flag** — A switch in code that turns a feature on or off
without a new deployment. Useful for rolling out a change gradually,
and for turning off a risky feature fast if something goes wrong.

**Golden image** — A known-good, pre-built image of a server or
container, with all patches and settings already applied. New servers
are built from it, so they all start secure and identical.

**Mean time to detect (MTTD)** — How long, on average, between a
problem starting and someone noticing it. Shorter is better, and it is
mostly a monitoring problem.

**Mean time to recover (MTTR)** — How long, on average, between
detecting a problem and fixing it. Rollback and runbooks are what make
this number small.

## P–S

**Pipeline as code** — Defining the pipeline itself in a file in the
repository (for example `.github/workflows/build.yml`), instead of
clicking around in a web interface. The pipeline is then versioned,
reviewed, and auditable like any other code — and an attacker who can
change it can skip your security checks, so it deserves review.

**Policy as code** — Writing rules ("no deployment without a passing
scan") as code that the pipeline enforces automatically, instead of a
document people are supposed to remember.

**Regression test** — A test that checks something that used to work
still works after a change. Security regressions are the worst kind: a
fix that quietly reopens an old hole.

**SBOM (Software Bill of Materials)** — A list of every library and
component in a piece of software, with versions. When a new CVE is
published, an SBOM tells you in minutes whether you are affected.

**Security champion** — A developer on a team who takes a special
interest in security: they learn a bit more than the others, review
security-sensitive changes, and pass knowledge on. Not a separate team —
one of the team, with extra responsibility.

**Supply chain attack** — An attack that comes through something you
depend on rather than through your own code: a compromised library, a
tampered build tool, a malicious update. Dependency scanning and SBOMs
are the main defences.

**Threat actor** — Whoever might attack a system: a criminal group, a
curious teenager, a disgruntled employee, a nation state. Threat
modelling starts by naming the realistic ones for your system.

## V–Z

**Vulnerability** — A weakness in software that an attacker can use to
do something they should not be able to do. Not every bug is a
vulnerability: a bug that crashes a program is annoying; a bug that
lets someone read other users' data is a vulnerability.

**Zero-day** — A vulnerability that is being exploited before the vendor
knows about it or has a fix. There is no patch yet, so the only defences
are the general ones: least privilege, monitoring, and fast patching
once a fix appears.

**Zero trust** — The idea that nothing inside a network is trusted just
because it is inside. Every request is checked: who is asking, from
where, for what. The opposite of the old "firewall at the edge, open
inside" model.
