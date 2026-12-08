<h1 align="center">patrol.local</h1>

<p align="center"><strong>A private dashboard of the known vulnerabilities on my own machines, and what I decided to do about each one.</strong></p>

<p align="center">
Every machine checked daily against published CVEs — one row per problem, worst first,
with the decision recorded beside it.
</p>

![Overview](docs/screenshots/overview.jpg)

> **This is a public showcase of the project.** It's here to show what patrol.local does — the
> application source itself is private.
>
> **It isn't a public site.** patrol.local is a single-operator tool that runs on a home LAN
> only, at `https://patrol.local`. There is one user and no public sign-up — this repo exists
> to document the product, not to invite access to it.
>
> **Every machine, address and finding shown here is fake demo data**, seeded specifically for
> these screenshots. The CVE numbers are real public ones; the machines they appear on are
> invented.

---

## What it is

patrol.local keeps a list of the machines I care about, checks each one every day for
published vulnerabilities that have a fix available, and shows the result as a short list I
can act on. Each finding is triaged once — acknowledged, muted, or marked a false positive —
and the decision survives every later scan. When a patch goes in, the next scan marks the
finding fixed on its own.

## The screens

- **Overview** — the whole estate on one screen: a verdict, every machine on a scope, and the trend.
- **Findings** — everything open, worst first, with the affected packages and the fix beside the one you click.
- **Triage** — decide on one finding or many at once, and leave a note saying why.
- **Assets** — the machines being watched, how each is checked, and a button to check one now.

## Overview

One verdict in words, then the detail. Each machine is a blip on the scope — the worse its
worst open finding, the closer it sits to the centre — with the split by severity, a 30-day
trend, the latest scans and a card per machine underneath. An email goes out when a scan turns
up something critical that was not there before.

![Overview](docs/screenshots/overview.jpg)

## Findings

One row per CVE per machine, however many packages it touches. Severity and description come
from the US National Vulnerability Database; the installed and fixed versions come from the
machine itself. For a Debian machine the detail pane offers the exact upgrade command to copy,
and the whole list can be worked from the keyboard.

![Findings](docs/screenshots/findings.jpg)

## Triage

Tick several findings and decide on them together. **Muted** means "real, and I have chosen
not to act"; **False positive** means "the scanner is wrong about this machine". They are kept
apart so the list of accepted risks can be reviewed later.

![Triage](docs/screenshots/triage.jpg)

![False positives](docs/screenshots/false-positives.jpg)

## Fixed

Nobody marks a finding fixed by hand. A finding is fixed when a scan stops reporting it — and
it comes back as new if a later scan sees it again.

![Fixed](docs/screenshots/fixed.jpg)

## Assets

Three ways to check a machine: the server Patrol runs on reads its own package list; another
Debian server is asked for the same report over SSH; and a device that can only be seen from
outside is looked at from the network.

![Assets](docs/screenshots/assets.jpg)

## Sign in

A LAN address filter on the outside, a login on the inside. There is no sign-up page and no
emailed password reset.

![Sign in](docs/screenshots/sign-in.jpg)

## Rules the code keeps

- **Nothing outside the home LAN is ever scanned.** The address is checked when a machine is
  added, again at the moment a scan starts, and the scanning service is blocked from other
  private networks by the operating system as well.
- **A remote server gives up one report and nothing else.** The key Patrol logs in with is tied
  to a single read-only script on the far side: no shell, no file copy, no forwarding.
- **A scan that cannot see everything fails instead of guessing.** A machine that does not
  answer keeps its open findings; it is never mistaken for a clean one.
- **Re-scanning never undoes a decision.** Status and notes belong to the finding, not the scan.
- **A package already at or past every known fix is not a finding** — third-party builds are
  not reported against every CVE their package ever had.
- **Only CVE numbers leave the building** when descriptions are looked up, never which machine
  or package they were found on.

## Built with

Laravel 13 · Inertia 3 · Vue 3 · Tailwind 4 · Vite 8 · PHP 8.5 · MariaDB · Redis · debsecan · nmap

---

<p align="center"><sub>Showcase repository — application source is private. All machines and findings shown are fake demo data.</sub></p>
