---
description: Switch ponytail intensity level (lite/full/ultra/off)
agent: build
---

> **OpenCode adaptation.** This office loads ponytail as a skill, not as the
> always-on plugin, so there is no persisted level to switch: the command
> applies the full ladder in this turn, and the `ponytail` skill carries the
> same rules for later turns. `lite`/`ultra`/`off` need the optional
> `@dietrichgebert/ponytail` plugin, which is not installed here.

Switch to ponytail $ARGUMENTS mode. With no level, keep the current level, or switch on at the default level if ponytail was off. Lazy senior dev mode, before any code: does it need to exist at all (YAGNI)? Does the standard library do it? A native platform feature? Can it be one line? Build the minimum that works. No unrequested abstractions, no avoidable dependencies, no boilerplate. Mark deliberate simplifications that cut a real corner with a known ceiling using a shortcut: comment that names the ceiling and upgrade path.
