# Shared environment validation

Validated on the Mac Studio on 2026-11-12.

- Two Git worktrees from one disposable repository ran independent full nginx/
  PostgreSQL stacks. Their Compose project IDs and dynamic host ports differed.
- A row written to one database was absent from the other. Both databases held
  their own distinct values afterward.
- Destroying one worktree removed its volumes while the other database and HTTP
  application stayed healthy. Both owned stacks were cleaned up afterward.
- Staging and production templates rendered with distinct project identities.
  Generated private configuration had mode 0600.
- Validation rejected global container names, fixed worktree host ports,
  source-mounted staging runtime, dirty stable builds and normal destruction of
  persistent staging data.
- Skill frontmatter, Python syntax, shell syntax, central links and unique stable
  port reservations passed validation.

The runtime check used `postgres:14-alpine`. The reference template defaults
to PostgreSQL 17 and allows a product-specific image.

The reference test now checks all three stable configurations. Product-specific
adoption and live deployments are tracked separately in the product runbook.

The discovery installer passed `python3 tests/verify-install.py`, including
existing global overrides, preserved product guidance, repeat installation,
conflicting skill preservation, and rejection of a missing product directory.
It installed the global instruction reference and user-level skill symlink on
this Mac. A subsequent instruction refresh included the managed global block
alongside AGBot's existing project guidance.

The shared repository versions the canonical skill and installer. Generated
global references live in the user's profile. Existing product instruction
references remain changes in those individual repositories.
