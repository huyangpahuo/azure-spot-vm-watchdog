# Changelog

## Unreleased

- Prepared the public project from Community v1.1, with bilingual deployment instructions, a VM-scoped RBAC assignment guide, a role template, and an architecture diagram.
- Added configuration validation and native handling of cross-midnight windows while preserving inclusive starts, exclusive ends, equal-bound disabling, and the `24:00` end boundary.
- Each power decision now requires exactly one returned power-state entry. Missing, ambiguous, unrecognized, and transitional states result in no power request.
- Encoded each dynamic ARM path segment and disabled HTTP redirects. Kept the original API versions, power rules, one-minute polling, UTC timezone, and inactive export.

## Community v1.1

- Replaced v1.0's **Get Local Time** node with **Workflow Configuration**, consolidating target identifiers and maintenance windows.
- Built the three ARM URLs dynamically from the configuration and explicitly set the schedule to one minute. Community v1.0 used a seconds-based trigger with the interval implicit.
- Retained IMDS authentication, Compute API version `2025-04-01`, the same three default windows, and the same start and deallocate rules. Both exports were inactive and used UTC.
