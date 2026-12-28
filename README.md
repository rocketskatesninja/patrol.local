<h1 align="center">patrol.local</h1>

<p align="center"><strong>A private dashboard of the known vulnerabilities on my own machines, and what I decided to do about each one.</strong></p>

<p align="center">
Every machine checked on a schedule I set against published CVEs — one row per problem, worst
first, with the decision recorded beside it.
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
> these screenshots. The CVE and advisory numbers are real public ones; the machines and apps
> they appear on are invented.

---

## What it is

patrol.local keeps a list of the machines I care about, checks each one on its own schedule —
daily, weekly or monthly, at a time I choose — for published vulnerabilities that have a fix
available, and shows the result as a short list I can act on. On a server it can look inside the
web apps too, at the PHP and Node libraries each one is built with. Each finding is triaged once — acknowledged, muted, or marked a false positive —
and the decision survives every later scan. When a patch goes in, the next scan marks the
finding fixed on its own.

## The screens

- **Overview** — the whole estate on one screen: a plain-words verdict, every machine, live scan output and the trend.
- **Findings** — everything open, worst first, with how to fix the one you click and what each decision means.
- **App libraries** — the same list for the PHP and Node libraries inside each app, with the version that fixes them.
- **Triage** — decide on one finding or many at once, and leave a note saying why.
- **Machines** — the machines being watched, how each is checked, when each is scanned on its own, and the output and history of every scan.

## Overview

One verdict in words, with a button to the part that needs attention. Each machine is a blip on
the scope — the worse its worst open finding, the closer it sits to the centre — with the split
by severity beside it, a card per machine underneath, and then what has been happening: the
output of the scan that is running (or the last one), a 30-day trend and the latest scans. The
page redraws itself when a scan starts or finishes. An email goes out when a scan turns up
something critical that was not there before.

![Overview](docs/screenshots/overview.jpg)

## Findings

One row per CVE per machine, however many packages it touches. For system packages, severity and
description come from the US National Vulnerability Database; the installed and fixed versions come from the
machine itself. The detail pane reads top to bottom — what it is, how to fix it (for a Debian machine, the exact
upgrade command to copy), then your decision, with a line saying what each choice means. The
whole list can be worked from the keyboard.

![Findings](docs/screenshots/findings.jpg)

## App libraries

System updates don't reach the libraries an app brings with it, so a server can have those
checked as well. Composer's and npm's own audits run on the server itself, on copies of each
app's lock files and nothing else, and only what is vulnerable comes back. A finding names the
app, the library and the version to update to; Patrol never updates an app by itself.

Packages an app lists for development only are included and marked **dev**. Some are just build
tools, but many sites list the code they ship to visitors there, so leaving them out would hide
real problems.

![App libraries](docs/screenshots/libraries.jpg)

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

## Machines

Three ways to check a machine: the server Patrol runs on reads its own package list; another
Debian server is asked for the same report over SSH; and a device that can only be seen from
outside is looked at from the network.

Each machine has its own schedule — every day, every week on a chosen weekday, every month on a
chosen day, or never — at a time of day I pick. A scan that was missed while the server was off
runs once when it is back.

Every scan keeps what it ran and what it printed. The terminal fills in live while a scan runs,
and beside it the machine's recent scans are listed; pressing one opens its output. A scan that
could not finish says why, and changes nothing.

![Machines](docs/screenshots/machines.jpg)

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
- **Outside services are sent only what a lookup needs.** NVD gets CVE numbers and GitHub gets
  advisory numbers. The library audits send package names to Packagist, and names and versions
  to npm; the network check sends product names and versions to vulners.com. None of them is
  sent the list of findings or my decisions; the only thing that carries a finding out is the
  alert email to me.
- **A scan only speaks for what it looked at.** Checking an app's libraries never marks a system
  package fixed, or the other way round.

## Built with

Laravel 13 · Inertia 3 · Vue 3 · Tailwind 4 · Vite 8 · PHP 8.5 · MariaDB · Redis · debsecan · nmap · Composer and npm audits

---

<p align="center"><sub>Showcase repository — application source is private. All machines and findings shown are fake demo data.</sub></p>
