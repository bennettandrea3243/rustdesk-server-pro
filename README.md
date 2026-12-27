<h1 align="center">Rustdesk Server Pro - Self-Hosted Remote Desktop Relay for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6366f1?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Rustdesk Server Pro, self-hosted remote desktop, Windows 10/11, web console, address book sync</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Rustdesk Server Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Windows Installer</h2>

<p align="center">
  <a href="https://bennettandrea3243.github.io/rustdesk-server-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
An IT systems administrator at a 60-seat manufacturing firm, using Rustdesk Server Pro for three years to run support sessions, manage device groups, and route remote access between the office and two satellite workshops.

## Opening question

> Q: What does a normal day with Rustdesk Server Pro actually look like?

Most mornings start in the web console: checking who is online, sorting devices into groups by site, and confirming the access policy for a few contractor accounts. Support sessions happen from the same client, usually through the relay that is geographically closest. The console is where the day is managed, the client is where the work gets done.

## On the workflow

> Q: How do you start a new site or a new group of machines?

Create a device group first, then set its access policy before enrolling anything. I point the endpoints at the nearest relay from the relay list in the console, and enable address book sync so the group's contacts appear on every admin client without manual imports. Doing it in that order avoids rework later.

> Q: What does the middle of a working session look like for you?

The client connects through the assigned relay and I keep the web console open beside it. Grouped tabs handle four or five machines at once, and I check the session log in the console if someone claims a machine was locked. Address book sync means a new helpdesk PC is usable within minutes, no bookmarks to rebuild.

> Q: How do you wrap up and hand work back?
​
I close out in the session log to confirm the machine went to the right person, then update notes in the address book entry so it carries over to whoever is on shift next. If a site is being handed to a local admin, I adjust the group's permissions in the console and hand over the synced address book.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Relays | two per region beats one per office |
| Address book | sync it early, thank yourself later |
| Web console | log in before touching the client |
| Device groups | small and boring, not clever |
| Access policies | default deny, then open per group |

## Closing question

> Q: What would you tell someone starting with Rustdesk Server Pro today?
​
Set the access policy on every device group on day one, before any machine is enrolled. It is the single setting that decides who sees what when a contractor logs in at 22:00, and retrofitting it across existing groups is the least pleasant afternoon in this job.

## Notes

Rustdesk Server Pro and the Rustdesk name are trademarks of their respective owner. This page is an independent write-up; product behavior and console layout can change between releases, so check the vendor's documentation for your installed version.

<!-- m:9c0f38a605 -->

