# Security Policy

This policy applies to every project of Semi System that has no policy of its own.

## Supported versions

Only the latest release of each project gets security fixes. If a project has no releases, that is the latest state of its default branch. Please check that the problem is still there before you report it.

## Reporting a vulnerability

**Please do not open a public issue, discussion or pull request about it.**

Report it privately on GitHub: open the repository of the affected project, then **Security** → **Report a vulnerability**. GitHub describes the steps in [Privately reporting a security vulnerability](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability).

If the repository does not offer that button, open an issue that only asks for a private way to reach us. Do not put any details in it.

It helps to include:

- the affected version and component, and the system it runs on;
- how to reproduce it;
- what an attacker gains, and from where: the internet, the local network, the same computer;
- a proof of concept, if you have one, without real passwords, tokens, keys or other people's data.

## What to expect

- An acknowledgment within **7 days**.
- An assessment within **30 days** and, if the problem is confirmed, a plan for the fix.
- A security advisory published together with the fix. It credits you, unless you would rather not be named.

Please give us reasonable time to release a fix before you tell others.

## Scope

A vulnerability is whatever lets somebody do what they should not be able to, such as running code, reading or changing data, getting around a sign-in, or taking a service down with little effort.

These do not count, unless you can show their effect on one of our projects:

- limits that the project already documents;
- the output of a scanner without a way to exploit it;
- problems in software that is not ours, which belong to its makers. Do tell us if we ship an affected version of it.

Only test on systems that are yours, or whose owner has agreed.
