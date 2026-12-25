<p align="center">
  <img src="banner.png" alt="Assumed Breach" width="100%">
</p>

<p align="center">
  <a href="https://www.assumed-breach.com"><b>assumed-breach.com</b></a> ·
  <a href="https://www.assumed-breach.com/services">Services</a> ·
  <a href="https://www.assumed-breach.com/what-is-assumed-breach">Methodology</a> ·
  <a href="https://www.assumed-breach.com/faq">FAQ</a> ·
  <a href="https://cal.com/ahmedpinger/discovery-call">Book a discovery call</a>
</p>

---

**Assumed breach** is a security testing model that begins from the position
that an attacker is already inside the network, and measures what happens next:
how far they can move, what they can reach, and whether anyone notices.

**Assumed Breach** is a cybersecurity consultancy named after that model. It is
also the model our engagements are built on: we start inside, and we report what
the inside of your network is actually worth to an attacker.

We do one thing. Offensive security is the whole practice rather than one line
on a longer menu, which is why an engagement is scoped by what an attacker
would be after rather than by an asset list, and why every one ends with a
retest.

## Engagements

|  |  |
|---|---|
| **Offensive testing** | [Internal and external penetration testing](https://www.assumed-breach.com/services/penetration-testing) · [Web application testing](https://www.assumed-breach.com/services/web-application-testing) · [API penetration testing](https://www.assumed-breach.com/services/api-penetration-testing) · [Cloud penetration testing, AWS](https://www.assumed-breach.com/services/cloud-penetration-testing) · [AI model penetration testing](https://www.assumed-breach.com/services/ai-model-penetration-testing) |
| **Adversary simulation** | [Red team operations](https://www.assumed-breach.com/services/red-team-operations) · [Phishing campaigns](https://www.assumed-breach.com/services/phishing-campaigns) · [OSINT assessments](https://www.assumed-breach.com/services/osint-assessments) |
| **Review and assurance** | [Source code review](https://www.assumed-breach.com/services/source-code-review) · [Vulnerability assessments](https://www.assumed-breach.com/services/vulnerability-assessments) · [Compliance audits](https://www.assumed-breach.com/services/compliance-audits) |
| **Response and readiness** | [Incident response](https://www.assumed-breach.com/services/incident-response) · [Security awareness training](https://www.assumed-breach.com/services/security-awareness-training) · [Capture the flag events](https://www.assumed-breach.com/services/capture-the-flag-events) |

A penetration test asks what is vulnerable. A red team engagement asks whether
you would notice, and how far somebody would get before you did. Both are
scoped, authorised and reported the same way.

## What a report contains

Findings are ranked by what they let an attacker do rather than by raw CVSS
score, because a medium that chains into domain admin matters more than a high
nobody can reach.

- **Reproduction steps for every finding**, so an engineer can confirm it
  independently rather than take the report on trust.
- **MITRE ATT&CK technique identifiers** against findings, so a detection team
  can turn a report into rules instead of translating it first.
- **An attack path, written as a path.** Where findings chain, the report says
  which ones chain and in what order, because that is the thing that determines
  what an intrusion actually costs you.
- **A separate summary** for the people who will not read the technical detail,
  written to be read on its own.
- **A retest**, because a report you cannot verify against is only half the
  work. Retesting confirms the fix closed the path rather than moved it.

## How an engagement runs

**1. Scope and authorisation.** We need a description of the environment and
what matters most in it, the scope you want covered, written authorisation to
test, and a technical contact reachable if something needs stopping. For
authenticated testing, credentials at the privilege levels you want assessed.

**2. Execution.** Testing proceeds inside the agreed scope, with the technical
contact kept informed. Data encountered is handled only as far as is needed to
demonstrate impact, redacted to the minimum that proves the finding, and not
retained beyond the engagement and its reporting.

**3. Reporting.** A technical report with reproduction steps for every finding,
so an engineer can confirm and fix each one, and a separate summary written for
the people who will not read the technical detail. Findings are ranked by what
they let an attacker do rather than by raw CVSS score, because a medium that
chains into domain admin matters more than a high nobody can reach.

**4. Retest.** A report you cannot verify against is only half the work.
Retesting confirms the fix closed the path rather than moved it.

## Where this is mandated

The model is not a marketing posture. It is encoded in the frameworks that
already govern testing in regulated sectors:

- **DORA** requires threat-led penetration testing every three years for
  designated financial entities in the EU, built on **TIBER-EU**, whose leg-up
  provision explicitly allows granting testers access so the exercise can
  measure what happens after a breach rather than stalling on achieving one.
- **CBEST** is the equivalent framework in the United Kingdom.
- **PCI DSS v4.0** requires segmentation controls to be tested at least annually
  under requirement 11.4.5, and every six months for service providers under
  11.4.6. Segmentation testing is assumed breach in miniature: it can only be
  answered by starting inside an out-of-scope segment.
- **NIST SP 800-207** sets out zero trust architecture. Assumed breach is how
  you find out whether what you built behaves the way the design says it does.

The full account, with citations, is at
[what is assumed breach](https://www.assumed-breach.com/what-is-assumed-breach).

## What we do not do

Stated plainly, because a scope boundary is more useful to you than a longer
capability list.

- **Continuous monitoring.** These are point-in-time assessments. If what you
  need is a monitored estate with an alerting SLA, that is a managed service and
  a different kind of provider.
- **Exploitation beyond what confirms a finding is real.** Impact is
  demonstrated, not maximised.
- **Changes to your systems.** Findings are reported; remediation stays with the
  people who own the systems.
- **Compliance certification.** The output maps cleanly into a compliance
  programme, and gaps are reported where testing exposes them, but an assessor's
  judgement is theirs to make.
- **Publishing a working exploit for a vulnerability that has no public proof of
  concept.** Reproduction detail goes to the affected party, not to a blog post.

## Behind the work

Assumed Breach is led by Ahmed Pinger, a red teamer and offensive security
engineer holding **CRTO**, **PNPT** and **CompTIA Security+**.

The practitioner background the firm is built on, from prior roles and
independent research rather than from client engagements here:

- **Active Directory attack paths** end to end: Kerberoasting, RBCD, Shadow
  Credentials, LAPS, AD CS templates, linked SQL servers and domain trusts.
- **Cloud**, on AWS, with more than 20 critical issues found across five cloud
  environments, including SSRF reached through a Lambda.
- **Detection engineering**, with around 100 TTPs mapped to MITRE ATT&CK in
  Graylog and Blumira, which is why findings arrive in ATT&CK terms.
- **Adversarial product testing**, writing data exfiltration proofs of concept in
  C, Go, Python and JavaScript, down to hand-built packets, against a product
  built to stop them.
- **Security training**, with around 120 professionals trained hands-on and more
  than 12 Active Directory focused CTF events designed and run end to end.
- **Attack ranges as code** in Terraform, Ansible and Docker, which cut exercise
  setup from days to hours across more than 15 corporate exercises.

## Contact

[assumed-breach.com](https://www.assumed-breach.com) ·
[LinkedIn](https://www.linkedin.com/company/assumed-breach/) ·
[Book a discovery call](https://cal.com/ahmedpinger/discovery-call)
