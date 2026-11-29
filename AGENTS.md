# Repository Guidelines for AI Contributors

## Scope

This repository is a reusable PHP and Laravel SDK supporting PHP 8.1 and
newer. Follow the global Stellar security policy in addition to these rules.

## Safety and dependencies

- Never run `composer install`, `composer update`, or an equivalent dependency
  command without the required security review and explicit user approval.
- Reuse existing standard-library and repository capabilities. Do not add a
  runtime or development dependency merely for convenience.
- Never inspect or modify real credentials, unrelated `.env` files, tokens,
  production data, signing keys, or private keys.
- Never log passwords, bearer tokens, session identifiers, encryption
  material, or sensitive API request and response bodies.
- Keep network behavior explicit, bounded, and limited to the configured
  Stellar API endpoints. Do not add telemetry or unrelated outbound requests.

## SDK design

- Preserve PHP 8.1 compatibility unless the supported platform is explicitly
  changed as part of the task.
- Follow PSR-12 and the existing namespace and package structure.
- Prefer typed parameters and return values where they do not break the public
  API or the supported PHP version.
- Treat public classes, methods, configuration keys, exception types, service
  provider bindings, and facade behavior as compatibility-sensitive APIs.
- Avoid new globals and hidden mutable state. Preserve dependency injection and
  make behavior deterministic and straightforward to test.
- Validate values at the SDK boundary, encode requests consistently, and map
  remote failures without exposing secrets or internal response data.
- Keep retries bounded and safe to repeat. Do not retry non-idempotent requests
  unless the protocol supplies a reliable idempotency mechanism.
- Do not couple the package to application-specific migrations, models, views,
  routes, environment files, or global configuration.

## Verification

- Add focused tests for behavior changes when a test harness exists. Include
  backward-compatibility and failure-path coverage for public API changes.
- Use only test, analysis, or formatting tools already defined and installed in
  the repository. Do not install a missing tool without approval.
- At minimum, syntax-check changed PHP files with the available PHP runtime
  when doing so does not execute application code.
- Report checks that could not be run and do not claim Laravel integration or
  network verification from isolated unit checks.

## Git and documentation

- Keep changes small and focused. Do not modify unrelated user work.
- Prefix new working branches with `stellar/`.
- Do not add AI or Codex coauthor attribution to commits or pull requests.
- Never commit `vendor/`, secrets, generated credentials, downloaded binaries,
  production data, or local runtime artifacts.
- Keep Markdown files local and untracked. Do not commit, push, or upload them.
- Use short, present-tense commit summaries, normally no longer than 72
  characters, and explain important compatibility or security decisions in the
  commit body when a commit is requested.
