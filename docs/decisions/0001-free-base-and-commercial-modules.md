---
status: accepted
date: 2026-12-28
---

# A free base with commercial modules

## Context and Problem Statement

We are splitting nubarchiva into modules, so a single application can have a free base and optional
modules on top, without two products to maintain. We want other companies to offer nubarchiva and
build on it, without anyone being able to take our work, improve it and keep the result from the
people who use it.

Which part of nubarchiva is free software, and under which license?

## Considered Options

* Everything free software, with no commercial modules
* A free base under Apache 2.0, with commercial modules
* A free base under LGPL 3 or MPL 2.0, with commercial modules
* A free base under AGPL 3, with commercial modules
* A free base under EUPL 1.2, with commercial modules
* A license that forbids competing with us, such as BSL or Elastic

## Decision Outcome

Chosen option: "A free base under AGPL 3, with commercial modules".

* The application is free software, licensed under AGPL 3 only, with an additional permission for a
  few third-party libraries. Anyone can use it, change it and offer it to others, also for money,
  without asking us.
* Whoever offers a modified version to others, also over a network, has to give its users the
  source code of that version.
* What we publish as free software will always be free software, in later versions too.
* We sell some additional modules. They are not free software, and they will not be published here.
* We discarded publishing everything because selling the commercial modules pays for part of the
  work on the application.
* We discarded Apache 2.0 because it allows anyone to close an improved version. LGPL and MPL do not
  cover use over a network. We discarded the EUPL because it lets a combined work move to licenses
  that do not cover it. We discarded the licenses that forbid competing because they are not free
  software.

### Consequences

* Good, because improvements offered to others stay available to the people who use them.
* Good, because anyone can provide services on nubarchiva without our permission.
* Bad, because not everything we make is free software.
* Bad, because a closed module that runs inside the application needs, as we understand the license,
  an agreement with us. Some companies will not want that.
* Contributions to the application will need a permission from their author, explained in
  [how to contribute](../../CONTRIBUTING.md) (in Spanish).
