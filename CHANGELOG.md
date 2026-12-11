# Changelog

All notable changes to `laranail/ai-compliance` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]


### Changed

- The migration creates its tables only when they are missing, so running it twice, or on a database that
  already has them, is safe. File names are unchanged, so nothing runs again.
### Added

- **The npm packages publish to npm or GitHub Packages.** `release.yml` takes a
  `workflow_dispatch` with `tag` and `registry` inputs, publishes to GitHub
  Packages with the run's own `GITHUB_TOKEN`, follows the `PUBLISH_REGISTRY`
  variable (npm when unset), and uses an `NPM_TOKEN` secret instead of trusted
  publishing when one is set. A hand-started run leaves the GitHub release alone.

### Changed

- **The npm packages are never published from a tag push, and version
  independently of the Composer package.** A published registry version is
  immutable, so it cannot follow `v0.1.0`, which this family moves on every
  change: the first tag push published and every later one found the version
  already there and skipped, so the registry froze while the tag moved on.
  GitHub Packages holds `@laranail/ai-compliance@0.1.0` from an early push for
  that reason, and every run reported success. The publish job is now
  `workflow_dispatch` only, the version published is the one in
  `packages/*/package.json` rather than the one in the tag, a run that publishes
  nothing says so as a warning instead of passing quietly, and
  `tests/Feature/ReleaseWorkflowTest.php` fails if any of that is undone. The
  manifests move to `0.1.1`, since `0.1.0` is spent. A tag push still creates
  the GitHub release, which is the half that should be automatic.
  `.dev/tools/npm-release github|npm` publishes every missing release; see
  `docs/release.md`. `.dev/` is export-ignored, so it never reaches the Composer
  dist.
- **The README says where the npm bindings install from.** They are on GitHub
  Packages, which needs a scoped `.npmrc` and a `read:packages` token; the
  Install section now shows both.

- **Vendor-scoped names for every surface the package registers into a shared registry.**
  Middleware aliases `laranail-ai-compliance.consent` and `laranail-ai-compliance.feature`;
  Livewire components `laranail-ai-compliance.consent-preferences` and
  `laranail-ai-compliance.reconsent-prompt`; the browser event
  `laranail-ai-compliance:consent-changed`; Filament slugs under `laranail-ai-compliance/`
  (`…/policy-documents`, `…/providers`, `…/consent-records`, `…/checklist-items`,
  `…/classification`). A bare name in one of these flat maps silently replaces, or is replaced
  by, a host's or another package's name. Every previous name keeps working; see *Deprecated*.
  `tests/Feature/NamingConventionTest.php` asserts the names against the live registries
  through package-tools' `AssertsRegisteredNames`, which raises the floor to
  `laranail/package-tools ^0.1.4`.
- **`Support\Translations`, the one place the package looks up its own strings.** It reads the
  canonical `laranail/ai-compliance::` namespace and falls back to an override made against
  `laranail-ai-compliance::` when the canonical line is still the packaged default, the same rule
  as `laranail/console` 0.1.5 and `laranail/db-console-webui`. `lines()` applies that rule leaf by
  leaf to a whole group, for the boot payload's `strings`.
  `tests/Feature/TranslationOverridesTest.php` pins a real `vendor:publish`, a hyphen-directory
  override, both at once, and a missing key, and fails on any `__('laranail-ai-compliance::…')`
  left in `src/` or `resources/views/`.

### Fixed

- **Published translation overrides were never read.**
  `vendor:publish --tag=laranail::ai-compliance-translations` writes to
  `lang/vendor/laranail/ai-compliance/`, but every string the package rendered went through
  `laranail-ai-compliance::`, and Laravel reads that namespace's overrides from
  `lang/vendor/laranail-ai-compliance/`. An edited published file changed nothing. The Blade
  components, Livewire and Filament views, notifications, consent-type labels and the boot
  payload's `strings` now translate through `laranail/ai-compliance::` via `Support\Translations`,
  which still honours an override made against the hyphen namespace, so nothing a host
  overrode before is lost.
- **`tests.yml` no longer skips a markdown-only pull request.** The `pest`
  contexts it produces are required by branch protection, and
  `paths-ignore: ['**.md']` meant a docs-only change never produced them.

  A required check that never reports does not fail a pull request -- it blocks
  it indefinitely while every check that *did* run shows green, which is why
  this presented as "mergeable but blocked" rather than as a failure. The filter
  is gone and the reason it must not come back is now a comment in the workflow.

### Changed

- A guard now keeps literal credentials out of the tests, and every credential generated with
  `TestCredentials` named with a single word, so secret scanning has nothing to report.
  `laranail/package-tools` is raised to `^0.1.10`, which ships the purpose check.

- `illuminate/cookie`, `illuminate/database`, `illuminate/notifications`, `illuminate/validation`, `illuminate/view` are now declared in `require` at `^13.0`. `src/` imports them, and they were only arriving transitively.
- **`ai-compliance.export` resolves its filters with `strOption()`.** The four filter values were
  built as `stringOption('x') !== '' ? stringOption('x') : null`, which is `strOption('x')` written
  out — each one calling the accessor twice. Behaviour is unchanged; the intent is now legible, and
  the package asserts `assertNoNullOnlyOptionGuards()` over `src/`.

- **The package's own view calls use the `laranail/ai-compliance::` namespace.** The views are
  registered under that name and under `laranail-ai-compliance::` over the same paths, and a
  host override published to `resources/views/vendor/laranail-ai-compliance/` still wins under
  both (pinned by a test that renders a published override through the package's own call).
  Blade tags keep the hyphen form, which is the only one a tag can spell.

- **The package's own strings use the `laranail/ai-compliance::` namespace.** Both namespaces
  stay registered over the same files, so `__('laranail-ai-compliance::…')` in a host keeps
  resolving. When both namespaces override the same line, the canonical one wins; an override
  only in `lang/vendor/laranail-ai-compliance/`, or added with
  `addLines(…, 'laranail-ai-compliance')`, still applies.

### Deprecated

- **The pre-0.1 bare names**, each still working and each earliest removed in the next minor
  after 0.1:
  - middleware aliases `ai.consent` and `ai.feature`: they enforce the same check through
    `DeprecatedConsentAlias` / `DeprecatedFeatureAlias` and log one warning per process naming
    the replacement;
  - Livewire names `ai-compliance.consent-preferences` and `ai-compliance.reconsent-prompt`:
    still registered (after the scoped names, so a class maps back to its scoped name), and
    mounting one raises one `E_USER_DEPRECATED` per name per process;
  - browser event `ai-compliance:consent-changed`: dispatched beside the scoped event with the
    same payload, and `ReconsentPrompt` listens to both;
  - Filament URLs and route names derived from the class names (`/admin/providers`,
    `filament.admin.resources.providers.edit`, …): each answers with a redirect to the scoped
    URL, keeping the record and the query string, and raises one `E_USER_DEPRECATED` per slug
    per process.

## [0.1.0] - 2026-07-11

Initial public release.

[Unreleased]: https://github.com/laranail/ai-compliance/compare/v0.1.0...HEAD
