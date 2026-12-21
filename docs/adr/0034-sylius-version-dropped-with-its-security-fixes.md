# 0034. A Sylius version is dropped once it no longer receives security fixes

- Status: accepted
- Date: 2026-12-21

## Context

Sylius stops fixing a minor version while shops may still run it. Security advisories then stay open
on that version for good, and Composer refuses to install it by default. Its dependencies keep
moving, their security releases included, and one of them can break a screen of Sylius itself with
nobody left to repair it. This is what happened to Sylius 2.1: a security release of Symfony UX
Autocomplete breaks its product page in the back office.

Supporting such a version would mean promising that the plugin works on a shop that cannot be both
up to date and working.

## Decision

The plugin supports the Sylius versions that receive security fixes. When one no longer does, the
next minor release of the plugin raises its Sylius requirement; it does not wait for a major version.

Sylius 2.1 is dropped on that ground.

## Consequences

- A shop on a dropped version keeps the last plugin release that supports it: Composer does not offer
  it the next ones, so nothing breaks on update.
- That shop receives no further plugin fix until it upgrades Sylius.
- Raising the requirement is not a break of the public contract: no trait, hook, function or schema
  changes.
- This is not a cap: the requirements stay open upwards, as the decision on upstream bugs says.

## Related

- [0032. The plugin does not cap a dependency for an upstream bug](0032-no-dependency-cap-for-an-upstream-bug.md)
