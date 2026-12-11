# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.13.1] - 2026-12-10

### Changed

- **The GitHub mirror is now a chain of signed squash commits.** GitHub requires signed commits on every branch of `dependably/npm-check`, and GitLab history is unsigned, so the `publish-github` job can no longer push it as-is. The job now runs `ci/mirror-to-github.sh`, which publishes each release as one SSH-signed commit on GitHub's `main` (same tree as the tagged GitLab commit, with a `GitLab-Source: <sha>` trailer naming it) plus a signed tag of the same name. Commit SHAs on GitHub no longer match GitLab's; trees and tag names do. Only the tag being released is pushed, and the `GITHUB_MIRROR_REPO` override is gone.

### Added

- CI: a `sbom-publish-dependably` job uploads the CycloneDX SBOM to Dependably on the default branch, alongside the existing Dependency-Track upload. It needs a `DEPENDABLY_SBOM_TOKEN` CI/CD variable and is allowed to fail until that token is confirmed for this project.

### Security

- Dependency refresh. Runtime: `ignore` 7.0.5 → 7.0.17, `yaml` 2.9.0 → 2.9.1, and `picomatch` (via `tinyglobby`) 4.0.4 → 4.0.7. Dev toolchain: jest 29.7.0 → 30.5.2 (with `babel-jest` 30.5.2), eslint 10.16.0, `@cyclonedx/cyclonedx-npm` 5.0.0 → 7.0.1, `sonarqube-scanner` 5.1.0, Babel 7.29.x, plus transitive updates that clear the known advisories in `cross-spawn`, `node-forge`, `axios`, `adm-zip`, `follow-redirects`, `browserslist`, `brace-expansion` and `js-yaml`. The lockfile no longer contains `inflight`, `glob` 7, `braces`, `tar`, `fast-uri` or `ip-address`.
- The `sbom` scripts pass `--spec-version 1.6` explicitly; cyclonedx-npm 7 would otherwise emit CycloneDX 1.7.
- jest 30 renamed `--testPathPattern` to `--testPathPatterns`; the `test:unit` / `test:integration` scripts, the pre-commit hook and the CI coverage step use the new name.

## [1.13.0] - 2026-10-16

### Added

- `report` applies `.dependably` exceptions to the registry scans, not just the audit rules. New exception rule ids: `vulnerable-package` (match an advisory by GHSA or npm advisory id), `deprecated-package`, and `unresolved-package` (`id` names the scan that couldn't check the entry). Suppressed scan findings stop gating, are counted in the section summary and footer, and are listed under `extra.suppressed` in the JSON envelope. Integrity mismatches stay unsuppressible.
- `report` now prints the unused/expired exception notices on stderr, as `audit` does.

### Fixed

- pnpm 11's `allowBuilds` key in `pnpm-workspace.yaml` is recognized (it must be a mapping) instead of being warned about as unknown.

### Security

- Replaced `fast-glob` with `tinyglobby` in the import-facts path. fast-glob's micromatch → braces chain carries GHSA-vfj7-8cjw-p6xm (high) with no patched braces release, and every consumer of `@dependably/npm-check` (sbom-reach bundles it) inherited it. braces is now a dev-only dependency (via jest).

## [1.12.0] - 2026-10-16

### Fixed
- **pnpm projects on a non-default-layout registry got no integrity, vulnerability or deprecation checks.** pnpm records `resolution.tarball` for a plain registry package whenever the registry's tarball URL isn't `{registry}/{name}/-/{name}-{ver}.tgz` (Dependably serves `/npm/tarballs/...`), and `classifyPnpmPackage` treated every entry with a `tarball` as a URL-tarball dependency. On such a lockfile every entry was skipped: oci-check's report showed `0 verified · 243 skipped` / `0 scanned · 243 skipped` under green `ok` rows. An entry whose key carries a semver version and whose resolution has `integrity` is now a registry package even with a `tarball`; its registry still comes from `.npmrc`, never from the tarball URL. A real URL-tarball dep, whose key version is the URL, is still skipped.
- **A registry scan that checked nothing no longer reports `ok`.** When the integrity, vulnerability or deprecation scan attempts zero packages and skips at least one, with no findings to show, its section now reports `skipped (nothing checkable · N skipped)` instead of a passing row.
- **Import-specifier cleanup no longer uses a backtracking regex.** `src/facts/resolve.js` stripped a specifier's `?query` / `#fragment` with `/[?#].*$/`, which SonarQube flagged as a ReDoS risk (S5852); it now cuts at the first `?` or `#` with a linear scan. Same result, no behaviour change.

### Added
- **Registry credentials from `.npmrc`.** The registry-backed checks (integrity, `vuln`, `deprecated`, `fix-checksums`, `remediate`, and `report`) sent no credentials, so a registry that requires authentication — Dependably among them — answered every request with `401` and the whole scan landed in "Unresolved". They now read the user-level `.npmrc` (`~/.npmrc` or `NPM_CONFIG_USERCONFIG`), overridden by the project `.npmrc` beside the lockfile, and send the credential scoped to each request's registry: `_authToken` as `Bearer`, `_auth` or `username` + base64 `_password` as `Basic`, with `${VAR}` expansion. A credential goes only to `https://` URLs under the registry path it is scoped to (longest match), and is looked up again for a redirect target; unscoped `_authToken` / `_auth` keys name no registry and are ignored. Library callers pass `registryAuth: loadRegistryAuth({ projectDir })`; omitting it keeps the old unauthenticated behaviour.
- **pnpm registry resolution reads the user `.npmrc` too**, as pnpm does, so a CI job that writes its registry to `$HOME/.npmrc` is scanned against that registry instead of the public one. The project `.npmrc` still wins, and values get `${VAR}` expansion.

## [1.11.0] - 2026-09-15

### Fixed
- **Two `docs/CLI.md` envelope samples named a version this build could not emit.** The facts sample printed `"toolVersion": "1.10.1"` beside `"schemaVersion": "1.2"` — an impossible pair, since 1.10.1 shipped facts schema `1.1` and `1.2` first exists in this release; a reader gating on the tool version would have drawn the wrong conclusion from the canonical example. The findings sample was merely stale at `1.7.0`. Both now name this build, and `tests/unit/docs-envelope-consistency.test.js` makes the impossible pair unrepresentable: every ```json envelope in `docs/` and `README.md` must carry this package's version and the schemaVersion its own `documentType` selects (facts documents carry the discriminator, the findings envelope does not). Verified to fail against the old literal.

### Added
- **`DiscoveredPackage` now carries lockfile `integrity` and `resolved`, for both npm and pnpm** — CISA's 2026 SBOM Minimum Elements makes Component Hash Value/Algorithm required fields, and the facts layer previously dropped both at construction even though every lockfile it parses records at least the hash. npm's `package-lock.json` per-entry `integrity`/`resolved` and pnpm-lock.yaml's per-package `resolution.integrity`/`resolution.tarball` (read from the `packages` map's VALUE — only the map's KEY was read before) now ride straight onto `DiscoveredPackage`, in the lockfile's own verbatim spelling: npm's SRI string (`sha512-<base64>`) is never converted to hex or otherwise normalized, and both fields are absent — never guessed, never defaulted — when the entry carried neither. A CycloneDX `hashes[]` entry (algorithm name + hex digest) is the consumer's conversion to make, not this layer's.
  - **`mergeDiscovered` gained a fold rule for `integrity`/`resolved`.** A matching or one-sided `integrity` across two sightings of the same name@version (two paths in one lockfile, or two lockfiles in one workspace) merges silently; two sightings that DISAGREE drop the field to absent on the merged record — a mismatched hash for one resolved package is a supply-chain signal, not a merge nuisance a fold should paper over — and add a coded `NPM_INTEGRITY_CONFLICT: …` diagnostic naming the package and both hashes. Once a conflict is recorded it is permanent for the rest of the fold, per `name@version`: a third sighting cannot silently reinstate the field even if it happens to agree with one of the earlier values, whether the disagreeing pair sat in one lockfile or in two, and whichever side of the later merge the conflicted record arrives on. `resolved` merges by simple first-value-wins with no conflict check, since legitimate mirrors can serve one package at different URLs.
  - `mergeDiscovered`'s signature gained an optional third `fold?: MergeFold` parameter — `{ diagnostics?: string[], integrityConflicts: Set<string> }`, the state one fold carries: where to route the diagnostic, and which `name@version` keys have already had `integrity` dropped. `createMergeFold()` builds an empty one. The two fields travel together deliberately: the conflict set is the memory behind the diagnostic, so a caller cannot report a conflict the fold is unable to remember. Omitting `fold` is still supported for a standalone pair of records — the conflict resolves to absent, it is just unreported and not remembered past the call. `parsePackageLockJsonGraph` gained a matching optional second argument (`integrityConflicts?: Set<string>`) so `discoverLockfileGraphs` can thread ONE fold through every lockfile it reads.
    - **The conflict memory is keyed by `name@version`, never by record identity.** An earlier draft used a `WeakSet` of record objects, whose stated premise ("every caller folds into the same record object") was false: `discoverLockfileGraphs` folds a fresh `{ ...pkg }` copy at the per-lockfile boundary, and a spread drops the mark, so a conflict found between two paths of one lockfile was forgotten the moment a second, agreeing lockfile was merged in — the run reported `NPM_INTEGRITY_CONFLICT: …; dropped` and published a hash in the same breath. The reverse (an already-conflicted record arriving as the merge SOURCE) failed the same way. A value-level fact that is repeatedly copied cannot be keyed on identity, so the key is the value.
  - **`LockfileGraph.diagnostics` is a new REQUIRED property on an exported interface** — `parsePackageLockJsonGraph`/`parsePnpmLockYamlGraph` now always return it (empty when nothing conflicted), and `discoverLockfileGraphs` folds every graph's entries up into `LockfileDiscovery.diagnostics`. Reading the field is additive, but a consumer that CONSTRUCTS a `LockfileGraph` (a test stub, a fake reader) fails to typecheck until it adds `diagnostics: []`.
  - **`FACTS_SCHEMA_VERSION` bumped `1.1` → `1.2`.** Both new `DiscoveredPackage` fields are additive and optional, so a `1.1`-aware consumer still parses `lockfile.packages` unchanged.
  - Documented in `docs/API.md` / `docs/CLI.md` ("Lockfile integrity and resolved"; `NPM_INTEGRITY_CONFLICT` added to the "Diagnostic codes" table). checker-npm#37.

### Changed
- **The GitHub mirror's `release` job no longer publishes to public npmjs — it publishes to no registry at all.** `.github/workflows/ci.yml` ran `npm publish *.tgz --provenance --access public` against `registry.npmjs.org` and hard-failed the release when `NPM_TOKEN` was missing on the canonical repo. Publishing to a public registry is not this project's release path: GitLab's `publish` job is, and it pushes the same packed tarball to the private **Dependably registry** (`$REGISTRY_URL` / `REGISTRY_PUBLISH_KEY`, a manual gate on a protected `vX.Y.Z` tag) and reads the published version back to prove it landed. Repointing the GitHub step at `$REGISTRY_URL` instead was rejected: it would give one artifact two publishers and copy a publish-scoped private-registry credential into GitHub secrets, for nothing GitLab does not already do.
  - **The signed-release property survives intact, because it never depended on the publish.** `actions/attest-build-provenance` still signs the exact `npm pack` bytes and stores the attestation on GitHub (`gh attestation verify <tarball> -R dependably/npm-check`), and the GitHub Release still carries the `.tgz`, the production SBOM and its sigstore bundle — all registry-independent, the same mechanism the NuGet pipeline uses. What goes with the publish is sigstore provenance on the *npmjs package page* (`npm audit signatures`), which only ever worked against public npmjs.
  - **All five `registry-url: https://registry.npmjs.org` inputs are removed from `actions/setup-node`, and none was load-bearing for `npm ci`.** The repo's committed `.npmrc` pins `registry=https://registry.npmjs.org/` and every `resolved` URL in `package-lock.json` is absolute; a project `.npmrc` outranks the userconfig `setup-node` writes (verified by resolving `registry` with a conflicting userconfig in place). The input's real effect is to write an `NODE_AUTH_TOKEN`-bearing `.npmrc` — publish plumbing — so it is gone with the publish, with a header comment saying why it must not be re-added.
  - The workflow's self-contradictory comment block is gone with the step it described: it claimed npm publish was "skipped (not failed)" without `NPM_TOKEN` while the step immediately below failed the release on the canonical repo. The release job's justification comment now describes what the job actually does.
  - `README.md`'s install section now states where the package comes from (the private Dependably registry, org credentials required) instead of implying a public `npm install -g` / `npx`, and points contributors without credentials at building from source.

### Fixed
- **Three facts diagnostics gained a stable `CODE:` prefix, so a consumer can finally classify them.** `NPM_MANIFEST_UNPARSEABLE:` (an unparseable `package.json`, `src/facts/workspace.js`), `NPM_TSCONFIG_UNPARSEABLE:` (an unparseable tsconfig/jsconfig), and `NPM_LOCKFILE_UNPARSEABLE:` (an unparseable lockfile, `src/facts/lockfile-graph.js`) previously read as plain prose, so sbom-reach's `diagnosticLevel` — which promotes a diagnostic to a warning only when it contains a registered `CODE:` substring — could never promote them; they silently demoted to a note, including the unparseable-manifest case, which can convert an undecidable "does this queried package collide with a first-party workspace package" check into a confident (and wrong) negative. `NO_LOCKFILE:` and `OUTPUT_DIR_SCANNED:` already followed the convention and are unchanged. `tests/unit/facts-diagnostic-codes.test.js` statically scans every `diagnostics.push(...)` call site in `src/facts/` and fails on a future uncoded one rather than letting it be silently demoted downstream, and complements that with a BEHAVIOURAL check over the strings a real `discoverWorkspace`/`discoverLockfileGraphs` run actually emits — the static scan matches the literal sink name `diagnostics.push(`, so a renamed local, an alias, or an indirect `push` is invisible to it (`src/facts/scan.js` already has a sibling string-array sink named `warnings`), while the behavioural one covers every route into the array but only the code paths a test exercises. Neither subsumes the other. The static extraction also reads EVERY argument of a variadic `push` now, not just the first. Documented in `docs/API.md` / `docs/CLI.md` ("Diagnostic codes"). checker-npm#36.
  - **No `FACTS_SCHEMA_VERSION` bump.** The version doc ties the minor to the document's *shape* — a field added, renamed, or removed — and this changes only the prose inside three existing `string[]` diagnostic entries; the field itself (`workspace.diagnostics`/`lockfile.diagnostics`, both already `string[]`) is untouched, and by the issue's own account no consumer currently depends on the old unprefixed spelling (that dependency is exactly what was impossible before this fix). The `{code, message}` restructuring the issue raises as the durable fix is deliberately out of scope for this change and would warrant its own bump when it lands.
- **Two integration assertions had been failing since the `min-release-age` rule landed in 1.10.0.** That rule defaults to `warn` and fires on any project with no committed cooldown, which every temp-dir test workspace is — a bare `package.json` + lockfile copied out of `tests/fixtures/`, no `.npmrc`. `cli-pin`'s "pinned project passes the audit pinned-versions rule" and `cli-prune`'s post-prune audit both ran `audit --strict`, where a warning is exit 1, so both went red on a rule neither test is about. The 1.10.0 commit updated the unit tests for the new rule (`audit.test.js` writes an `.npmrc`, `report.test.js` turns it off) and missed these two. Both invocations now silence the rule by id — `--rule min-release-age:off` — which keeps the assertion (the audit must still exit 0 on every other rule) instead of relaxing it; `cli-prune` already did exactly this for `pinned-versions`.
- **`npm ci` in the integration workspaces ran against whatever registry the machine defaulted to, not the one the fixtures were locked against.** The repo's own `.npmrc` pins `registry.npmjs.org` precisely because contributors commonly have a private registry as their user-level default — but `createTestWorkspace` builds each workspace under `os.tmpdir()`, outside the repo, where that pin does not apply. npm then rewrote every `resolved` host to the private default and the install died with `403 Forbidden - GET https://<private-host>/npm/glob/-/glob-8.1.0.tgz`. (That 403 is a deprecated-version policy on the private feed, not a missing path -- the same feed serves non-deprecated packages on the same URL shape; see dependably-community#700. The defect fixed here is the workspace asking that feed at all.) `runNpmCi` now passes `--registry` explicitly (overridable with `$NPM_CHECK_TEST_REGISTRY` for an internal mirror).
- **Three integration tests that genuinely need a live registry now SKIP with the reason, instead of failing as if the code were broken.** `npm-ci-migration`'s two install tests and `fix-checksums`' "real registry" test cannot run air-gapped, in a sandbox that blocks registry.npmjs.org, or behind a proxy that refuses it. A new `tests/integration/helpers/registry-availability.js` probes the exact URL the code under test will fetch — anonymously, following redirects — and carries the failure into the Jest suite title, so a skipped run reads `… — SKIPPED: registry https://registry.npmjs.org/… is unreachable (getaddrinfo ENOTFOUND …)` rather than a bare `○`. The probe is synchronous (a child `node`) because Jest has no runtime skip; it is cached per URL. No assertion was weakened and no test was deleted: the gate opens and the tests run unchanged as soon as the registry answers. `fix-checksums`' v1-refusal test needs no network and is deliberately left outside the gate.

## [1.10.1] - 2026-09-13

### Fixed
- **`discoverWorkspace` and its facts regressed three real fixes when the language-facts layer moved here in 1.10.0 — it was ported from a sbom-reach commit that predated sbom-reach's own `95f2b94` ("fix(npm,pypi): bound the source scan by .gitignore, never by a directory name", GitLab #31), so all three landed in sbom-reach itself but never here.** A concurrent, uncoordinated port is the whole cause: 1.10.0's move happened alongside sbom-reach's own fix instead of after it, so the two never diffed against each other.
  - **The first-party source scan is bounded by `.gitignore`, never by a directory-name skip-list.** `IGNORE_DIRS` used to hardcode `dist`, `build`, `out`, `coverage`, `.next`, `.turbo` and `vendor` as excluded by NAME, on the assumption those hold generated output — wrong for a project that keeps real source there (a tracked, non-gitignored `build/pipeline.js` importing a vulnerable package was silently unscanned, producing a false negative in any consumer). Only `node_modules`/`.git` stay hardcoded now; every `.gitignore` under the tree (not just the root one) is loaded and applied with git's own precedence, including nested re-inclusion (`!build/`). Ported as `src/facts/sourcescan.js` (`loadGitignores`, `isGitignored`, `filterGitignored`, `OUTPUT_SHAPED_DIRS`, `outputDirScannedDiagnostic`).
  - **tsconfig/jsconfig `paths` aliases are scoped to the subtree of the config that declares them**, not applied workspace-wide: a `vendor/tsconfig.json` no longer suppresses evidence for a package used everywhere else. New `AliasScope`/`fixedAliasScope`/`asAliasScope` in `src/facts/specifier.js`; `Workspace.aliasScope` (a live, per-file closure) plus `Workspace.aliasLayers` (its JSON-safe projection) join the existing whole-tree `aliasPrefixes` union, which remains reporting-only. `ModuleResolver`'s constructor now accepts either a flat `ReadonlySet<string>` or an `AliasScope`.
  - **`Workspace.devDeclaredBy` tracks which manifest(s), by path, declared a package a dev dependency**, pruned for anything "runtime anywhere wins" already settled runtime — so a consumer can refuse a dev claim from a manifest that does not govern the importing file (`governedByManifest`, also newly exported).
  - The `imports --format json` document now serializes `workspace.aliasScope` (as `{dir, prefixes}` layers, since the live `AliasScope` is a closure and cannot be serialized directly) and `workspace.devDeclaredBy`.
  - **`FACTS_SCHEMA_VERSION` bumped `1.0` → `1.1`.** Both new `workspace` fields (`aliasScope`, `devDeclaredBy`) are additive, so a `1.0`-aware consumer still parses the document, but the minor bump lets it tell "this producer predates these fields" apart from "no manifest made a dev claim" — the same tri-state discipline sbom-reach's own facts-document fields follow.
  - No consumer-facing behavior in npm-check's own audit rules changes; this only affects the `@dependably/npm-check/facts` subpath and its consumers (sbom-reach's npm analyzer).

## [1.10.0] - 2026-09-13

### Added
- **New `imports` command and `@dependably/npm-check/facts` subpath export — the npm language-facts layer, moved here from sbom-reach.** `npm-check imports <dir>` reports what a JavaScript/TypeScript/Svelte tree imports as a JSON document: per-file import sites with the binding names each introduces and which of them the file actually references, each site resolved to the installed copy it loads, the statically resolved module graph *through* `node_modules` (symlink-aware, so pnpm's `.pnpm` layout works; `exports`/`imports` maps; `main`/`module`/`index.*`), and the dependency graph every `package-lock.json`/`pnpm-lock.yaml` under the tree records. The same is available as a library (`collectImportFacts`, `factsDocument`, and the primitives `scanSource`, `ModuleResolver`, `walkModuleGraph`, `discoverWorkspace`, `discoverLockfileGraphs`, …) with hand-written types in `src/facts/types.d.ts`.
  - **The ownership rule this implements:** the check tool owns *language facts* (what the source says — imports, bindings, resolution, the walk through `node_modules`, lockfile graphs, workspace discovery); [sbom-reach](https://github.com/dependably/sbom-reach) keeps the *verdicts* (`reachable` / `not-observed` / `unknown`, symbol intersection, confidence). The code moved verbatim from sbom-reach's `packages/analyzer-npm` at `44e9252` (`scan.ts`, `resolve.ts`, `modulegraph.ts`, `lockfile.ts`, `specifier.ts`, `workspace.ts`, its `discoverInstalledPackages` and realpath-aware relativizer, and the `bench/scan-bench.mjs` harness), converted from TypeScript to JSDoc-typed JavaScript; `index.ts`'s verdict logic and `symbols.ts` did not move.
  - **Facts are not findings — the pycheck precedent.** An import site has no severity, so the document is a *sibling document type*, not a findings envelope with a different payload: the same identity fields (`tool`, `toolVersion`, `schemaVersion`, `target`, `summary`), `findings` replaced by the facts sections, and an explicit `documentType: "imports"` discriminator — exactly the contract pycheck's `--imports` established. The findings envelope is byte-for-byte unchanged and still carries **no** `documentType`; `buildFactsEnvelope` and `DOCUMENT_TYPE_IMPORTS` in `src/schema.js` are the additions. A successful scan always exits `0`; the command never exits `1`.
  - **`unanalyzable` is load-bearing and always present.** Every first-party file that could not be read (`file` — this was a silent `continue` in the consumer), every `.svelte` file whose `<script>` extraction reported a problem (`file-partial`, its sites still reported), every `node_modules` file the walk skipped as unreadable or oversized (`node-modules-file`), and a walk cut off by its file budget (`walk`) is listed with a reason and counted in `summary`, so an absence of evidence is only ever read as a negative when the search actually ran. Reasons are path-free (`unreadable: EACCES`, never Node's message with the absolute path in it) and every path in the document is target-relative — chosen as the spelling of the target with the fewest `..` segments, so a symlinked prefix on the target (macOS `/var` → `/private/var`) with `node_modules` hoisted above it yields `../node_modules/x`, not a to-the-root chain — so the same tree gives the same bytes on any machine.
  - **Dependencies:** `fast-glob` and `ignore` join `yaml` as runtime dependencies (workspace discovery); `typescript` (`>=5.6`) is an **optional peer**, loaded lazily on the `imports` path only — the lockfile commands never load it, and the CLI exits `2` with `TYPESCRIPT_MISSING` when it is absent. The `/facts` modules are type-checked in CI (`npm run typecheck`, `tsconfig.facts.json`).
  - Parity with the sbom-reach analyzer it replaces was checked on the sbom-reach repository itself (`node_modules` installed): both report 431 `node_modules` files parsed, 73 installed package copies reached, 12 imports unresolved, 2 non-literal dynamic calls, and the same six dynamically-loading packages.
- **New `min-release-age` audit rule — a supply-chain "cooldown" check.** When a maintainer account is compromised, the malicious release is typically detected and unpublished within hours, so refusing to install versions published less than N days ago means you simply never resolve one. Both package managers now support this, and npm-check had no opinion on it.
  - **The two disagree on key name AND unit**, which is the whole reason the rule normalizes to days before comparing: npm reads `min-release-age` from `.npmrc` in **days** (npm ≥ 11.10); pnpm reads `minimumReleaseAge` from `pnpm-workspace.yaml` in **minutes** (pnpm ≥ 10.16). `minimumReleaseAge: 3` is three *minutes*, not three days — the rule says so in as many words rather than silently passing it.
  - Defaults to `warn` with `minDays: 3`. That is deliberately stricter than the ecosystem (the pnpm v11 default and the common recommendation are both 1 day) because this tool is prescriptive; lower it per project with `["warn", { "minDays": 1 }]`.
  - **Presence-only was considered and rejected**: `min-release-age=0` is "configured" and worthless, so a rule that only checked for the key's presence would certify a stub as a defense. The rule emits two distinct findings — no cooldown at all, versus a cooldown below the minimum — and never a bare "it's set".
  - Also flags a blanket `minimumReleaseAgeExclude` of `*`/`**`, which exempts every package and voids the policy.
  - Note this is a check on *committed policy*, which is the point: a cooldown living only in a developer's `~/.npmrc` does not travel to CI, so CI installs without it. A project with no committed cooldown is genuinely unprotected, not a false positive.

### Fixed
- **`min-release-age` and `minimumReleaseAge` no longer warn as unrecognized config keys.** They were absent from `valid-npmrc`'s and `valid-pnpm-workspace`'s known-key sets, so npm-check emitted a spurious `NPMRC_UNKNOWN_KEY` / `PNPM_WS_UNKNOWN_KEY` at anyone who adopted the cooldown — i.e. the tool actively discouraged the hardening it should be recommending. `minimumReleaseAgeExclude` is recognized too. Same defect class as the `update-notifier` fix in 1.9.0.

## [1.9.0] - 2026-08-11

### Added
- **New `resolved-registry-pin` audit rule — "can everyone who has to build this repo actually reach the hosts in the lockfile?"** npm-check had no way to express *this lockfile must be installable by everyone who has to build it*. The existing host-aware rules (`secure-resolved`, `no-remote-deps`) both consult `allowedRegistryHosts` to answer a different question — *is this host a legitimate, trusted registry?* — and trust is orthogonal to portability: an org's own private mirror is trusted, yet unreachable from a public CI runner or an external contributor's machine. The gap is not academic. A plain `npm install` from a machine whose user-level `~/.npmrc` defaults to a private mirror silently rewrites the lockfile's `resolved` URLs to that host, and every trust-based rule passes the result clean. `.npmrc` cannot serve as the guard either — it is gitignored (it commonly carries auth tokens), so it is local-only and never reaches CI.
  - **Opt-in:** the rule defaults to `error` severity but ships with an empty `hosts` list, and empty `hosts` means off — a project that legitimately installs from a private registry is unaffected and no existing config changes behavior. Enable it with `"resolved-registry-pin": ["error", { "hosts": ["registry.npmjs.org"] }]`.
  - `hosts` is rule-local and deliberately **not** unioned from `common`, unlike `allowedRegistryHosts`: union is right for a trust allowlist (shared policy plus local additions) and wrong for a pin, since a list that can only widen cannot express one. Git/file/link/workspace entries are skipped — they resolve outside any registry by definition, and `no-git-deps`/`secure-resolved` own them — and the rule no-ops on pnpm lockfiles, which carry no `resolved` URLs at all.
- **The vendored `.dependably` conformance corpus is now replayed by the test suite.** npm-check authored most of the shared cases and was the only tool in the suite that never ran them, so the corpus could not catch npm-check drifting from the contract it defines. `tests/unit/conformance-dependably.test.js` materializes each case into a temp repo and drives `loadAuditConfig()` — the real entry point rather than the primitives underneath it, so a broken loader cannot pass a case. Cases npm-check cannot replay are waived by name with a reason, cases it genuinely fails are recorded as divergences that trip the suite once fixed, and a coverage assertion fails on any case that is neither, so a newly vendored case cannot land unrun.
  - The adapter binds the corpus's **symbolic vocabulary** (spec §12) rather than replaying cases verbatim: the seven placeholders are resolved from npm-check's real vocabulary (`SECTION_KEY`, the deprecated alias, the rule registry) instead of restated, `$rule1`/`$rule2` are derived as rule ids that do not already default to `error` (so a case pinning `error` cannot pass without the config actually being read), and the §12.5 capability tokens are answered from `APPLICABLE_SELECTORS`. An unanswerable token throws rather than reading as satisfied, and an unbound-placeholder check (§12.7) runs on every case, waived ones included.
  - Current accounting against the 29-case corpus: **25 replayed, 4 waived** (each authored in another tool's literal vocabulary), **0 known divergences, 0 capability skips**.

### Fixed
- **A sibling tool's rule id in `.dependably`'s `common` section no longer fails the load.** `common.rules` was merged into npm-check's rule map before the ids were validated against its own registry, so any sibling configuring one of its own rules there made the shared config unloadable with `UNKNOWN_RULE`. The spec makes an unknown rule id in `common` legal — it belongs to another tool — and an error only in the tool's own section, which is how npm-check already treated unknown ids in `exceptions`. Ids from `common` that npm-check does not know are now dropped; a typo in the `npm-check` section still errors as before. Found by replaying the shared conformance corpus, which had recorded it as a known divergence.
- **An unrecognized key inside `.dependably`'s `common` section no longer warns.** `common` is shared with the rest of the Dependably suite, so npm-check was emitting `UNKNOWN_KEY` for every sibling tool's legitimate key there — nucheck's registry keys, pdbcheck's `terms`, and so on — noise the reader cannot act on. The spec (§8) makes an unknown key a warning only inside the tool's *own* section and ignores it in `common`. npm-check already tolerated unknown *rule ids* in `common` for exactly that reason, so this also removes an internal inconsistency. A typo in the `npm-check` section still warns as before.
- **`update-notifier` in a project `.npmrc` no longer warns as an unknown key.** It is a real npm config (`npm config get update-notifier` returns `true` by default) but was absent from `valid-npmrc`'s known-key set, so any `.npmrc` disabling it drew a spurious `NPMRC_UNKNOWN_KEY`.

### Changed
- **The `.dependably` spec, its JSON Schema, and the conformance corpus now live in the [dependably-spec](https://gitlab.northwardlabs.ca/moonlitlabs/dependably-spec) repository.** They governed six tools while living in this one, so a contract change had to be filed against a peer implementation and drift between vendored copies was invisible. `docs/dependably-config-spec.md`, `docs/dependably-config-unification-plan.md`, and `schema/dependably-v1.json` are removed here; `conformance/dependably/` is now a vendored copy pinned to an upstream commit recorded in `conformance/VENDOR.md` (currently `55ba249c`), and changes to it belong upstream. No runtime behavior changes — nothing under `src/` ever read these files.
- **High-severity advisories cleared from the dev dependency tree.** `sonarqube-scanner` 3.5.0 → 5.0.0, which pins `adm-zip` 0.6.0 and clears GHSA-xcpc-8h2w-3j85 without forcing a major on a transitive dep; `js-yaml` overridden 4.2.0 → 4.3.1 (GHSA-52cp-r559-cp3m, GHSA-5p4m-2wfm-xmqj); `brace-expansion` split by major, since the two consumer lines want different ranges — a root override at 5.0.9 for the `^5.0.5` consumers and the existing nested overrides at 1.1.18 for the `^1.1.7` ones (GHSA-3jxr-9vmj-r5cp, GHSA-mh99-v99m-4gvg, GHSA-rgw5-rvv9-x895). The lockfile refresh also lifted `fast-uri`, `ip-address`, and `tar`. **No published-artifact impact:** every flagged package is dev-only — `files` ships `src/`, `bin/`, README and LICENSE, and the sole runtime dependency is `yaml`.
- **CI: the vendored conformance corpus is verified against an offline manifest** (`conformance/corpus.sha256`) rather than by cloning the spec repo, so the check needs no network and cannot be skipped by an unreachable upstream. The publish job's push and read-back credentials are also split, so the read-back cannot succeed on the publish token alone.

## [1.8.0] - 2026-07-14

### Changed
- **`pinned-versions` now defaults to `error` (was `warn`).** A warn-severity finding never fails `npm-check audit` (warnings alone pass by default), so unpinned `^`/`~` ranges in `package.json` were never actually gated by a default `audit` run or a pre-commit hook/CI job built on it — only `--strict`/`--fail-on count=0` caught them. Restore the previous behavior for a repo via `.dependably`'s `npm-check.rules.pinned-versions: "warn"` (or `"off"`), `.npm-checkrc.json`, or `--rule pinned-versions:warn`.

## [1.7.1] - 2026-07-03

### Added
- **Repo-root `.dependably` config.** npm-check now ships its own `.dependably` file (the shared, cross-tool config this project provides the reference implementation of — see the [config spec](https://gitlab.northwardlabs.ca/moonlitlabs/dependably-spec/-/blob/main/docs/dependably-config-spec.md)), declaring `dependably.northwardlabs.ca` as a trusted registry host under `common.allowedRegistryHosts`. This is a defensive/documentary addition for suite consistency with the other Dependably tools; this repo's own `package-lock.json` already resolves everything from `registry.npmjs.org`, so no active `secure-resolved`/`no-remote-deps` finding was being suppressed.

### Fixed
- **Console-output UX pass (moonlitlabs/npm-check#33).**
  - Progress redraw frames no longer flood piped/CI/`tee`'d logs: when stdout is not a TTY, the CLI's progress reporter degrades from an animated `\r` bar to periodic one-line milestones (0/25/50/75/100%) on stderr, instead of emitting one `\r` frame per percentage change (~35KB of redraw frames on a real run). New `formatCliProgressUpdate()` in `progress-reporter.js`.
  - The `report` command's "Integrity (registry)" summary no longer double-counts an unresolved (couldn't-check) entry as both "mismatched" and "unresolved" — `checkIntegrity()`'s fail-closed bookkeeping folds it into both `unresolved` and `failed`, which previously inflated the "mismatched" bit and orphaned the detail line from either count. The summary's "mismatched" bit and the detail section now derive from the same set; each detail line is prefixed `mismatched:` or `unresolved:`.
  - "Resolved URLs" and "Remote-URL deps" no longer report the same package twice for one root cause (an untrusted/unrecognized registry host trips both the `secure-resolved` and `no-remote-deps` audit rules independently). The report now cross-references the two sections and collapses "Remote-URL deps" duplicates into one grouped-by-host finding (`--verbose` restores the full per-package listing).
  - Each report detail line is now prefixed with its severity (`error`/`warn`, matching the standalone `audit` command's vocabulary), and the closing totals line adds a next-step hint when warnings alone didn't fail the run.
- **Console-output UX follow-up (moonlitlabs/npm-check#35).**
  - The `report` command's "Known vulnerabilities" summary and section-header count now agree on unit: the summary reads `N vulnerable packages (M advisories)` and the header reads `M advisories in N packages` — previously the summary counted packages while the header's `(M)` counted advisories with neither labeled, so the same run showed two different-meaning numbers.
  - Entries a registry-backed scan (integrity/vuln/deprecated) couldn't check at all — registry unreachable, endpoint unsupported, etc. — no longer get filed under whichever section's scan happened to run last (previously landing in "Deprecated packages" regardless of which check produced them). They're now collected in one new, shared "Unresolved (could not check)" section, each line tagged with the check that couldn't complete; a section like "Known vulnerabilities" can report a clean `ok` even while its registry call failed, with the failure surfaced (and still gating the exit code) via "Unresolved" instead.
  - The section summary table now has a fixed status column — `ok` / `N warnings` / `N errors` / `skipped` — with one consistent leading glyph per state (`✓`/`⚠`/`✖`/`·`), replacing each check's own invented phrasing (`valid`, `N/A (npm)`, `all TLS / trusted`, `skipped (no approved-licenses.csv)`, `none`, …) and the previously-unexplained `·`-prefixed rows. The check-specific detail is preserved in a trailing parenthetical after the status.

## [1.7.0] - 2026-07-02

### Added
- **`overrides` support across pin / audit / validate.** A floating `^`/`~` in the package.json `overrides` field was previously invisible — neither flagged nor pinned — silently defeating an otherwise fully-pinned manifest. Now:
  - `npm-check pin` rewrites caret/tilde ranges in npm `overrides` (nested `.`/child form) to their lockfile-resolved versions, pinning only when the name resolves to a single version tree-wide (a name present at multiple versions is skipped `ambiguous-resolution` rather than mis-pinned). `$`-references are left alone; `pnpm.overrides` is flagged but not auto-pinned (pin refuses pnpm lockfiles).
  - The `pinned-versions` audit rule (now npm + pnpm flavored) flags unpinned caret/tilde in both `overrides` and `pnpm.overrides`, by full path.
  - New shared `walkOverrides()` helper (`overrides.js`) descends the nested npm form and the flat pnpm form, stripping `@version` selectors and skipping `$`-references.
- **Wider package.json config-field validation** in `valid-package-json`: override-range syntax in `overrides`/`pnpm.overrides`; the range-carrying pnpm sub-fields (`packageExtensions` inner `dependencies`/`optionalDependencies`/`peerDependencies`, `peerDependencyRules.allowedVersions`, `allowedDeprecatedVersions` — validated but never flagged/pinned, since those ranges are loose by design); and `bundleDependencies`/`bundledDependencies` (array of valid names, warn when a bundled name isn't declared in dependencies). New codes: `PJ_INVALID_OVERRIDES`, `PJ_INVALID_OVERRIDE_RANGE`, `PJ_INVALID_RANGE`, `PJ_INVALID_PKG_EXTENSION`, `PJ_INVALID_BUNDLE_DEPS`, `PJ_INVALID_BUNDLE_DEP_NAME`, `PJ_BUNDLE_DEP_NOT_IN_DEPS`.

### Fixed
- **Self-audit hardening** — a broad pass across the toolkit closing 30+ correctness/robustness findings. Highlights: SSRI-aware integrity comparison that rejects a lockfile carrying a second, non-registry `sha512` token (tamper vector); all conversion paths in the migrator corrected and covered by round-trip tests; the fixer no longer mutates caller input or stamps placeholder integrity on git/bundled/link/workspace/file deps (incl. npm 6 hosted-git shorthand); registry transport hardened against hostile lockfiles (response size cap, wall-clock deadline, `http`/`https` scheme selection, scoped-name URL encoding, host allowlist) with abbreviated-packument fetches so large packuments still resolve; per-version advisory attribution so an advisory only fails the versions it actually affects; the suite-wide `--fail-on severity=` gate applied across all report sections (was vuln-only); id-less advisories no longer silently dropped; WorkerPool deadlock / listener-leak / clean-exit-hang fixed; pnpm v5/v6 leading-slash depPath parsing; and numerous validator/npmrc/package-json/checker/checksum-fixer edge-case fixes.

### Changed
- CI: all GitHub Actions `uses:` steps are pinned by commit SHA (supply-chain hardening); added an `exports` map and `publishConfig.access: "public"` to package.json.
- Internal refactors to clear static-analysis complexity warnings (extract-method only, no behavior change).

### Security
- Hardened the `vuln` semver range matcher's regex against super-linear (ReDoS) backtracking by switching to the canonical dot-separated-identifier grammar; unparseable/malformed ranges stay conservative (a warning, never a false-clean).

## [1.6.1] - 2026-06-22

### Added
- **Tag-driven GitHub Release with SLSA build provenance (L2).** Pushing a `v*` tag creates a GitHub Release, attaches the packed `.tgz`, and produces a signed `attest-build-provenance` attestation over that exact tarball; npm publish gains `--provenance` (OIDC → sigstore) when `NPM_TOKEN` is set.

### Changed
- CI runs on Node 24 runners (dropped EOL Node); fixed a Jest CI hang and runner-image deprecations.

## [1.6.0] - 2026-06-21

### Added
- **Shared `.dependably-check` config** — npm-check now reads a repo-root `.dependably-check` file (JSON, no extension) IN ADDITION to its existing `.npm-checkrc.json` / `npm-check.config.json`. Discovery walks up from the working directory to the repo root (stopping at a `.git` directory or the filesystem root). The relevant data for this tool is the union of `common.allowedRegistryHosts` and `npm.allowedRegistryHosts` (other tool sections such as `nuget`/`python` and unknown keys are ignored). New `findSharedConfig()`, `loadSharedConfig()`, and `extendAllowedHosts()` APIs and a `SHARED_CONFIG_FILENAME` constant.
- **Additive `allowedRegistryHosts`** — hosts from `.dependably-check` are ADDED to the `secure-resolved` rule's trusted-host allowlist rather than replacing it, so the built-in `registry.npmjs.org` (public npm) always stays trusted while private domains (e.g. `dependably.northwardlabs.ca`) become accepted. Config precedence is built-in defaults < `.dependably-check` (shared) < tool config (`.npm-checkrc.json` / `npm-check.config.json`) < CLI flags; an explicit `secure-resolved.allowedHosts` in the tool config still replaces the defaults (existing behavior), and the shared hosts then extend that result. Malformed `.dependably-check` JSON raises an `AuditConfigError` (exit code 2).

## [1.5.0] - 2026-06-19

### Added
- **Known-vulnerability scan** — new `npm-check vuln` command and "Known vulnerabilities" report section. Scans locked packages against the npm registry bulk advisory endpoint (`POST /-/npm/v1/security/advisories/bulk`) straight from the lockfile — no `node_modules`, no `npm audit` subprocess. Per-package registry derivation (private registries work), concurrent fetch pool, `--min-severity` threshold (default high), `--offline` / `--fail-on-unresolved`. New `checkVulnerabilities()` API and `postJson()` helper.
- **Deprecated-package scan** — new `npm-check deprecated` command and "Deprecated packages" report section. Surfaces the same `npm warn deprecated …` notices npm prints during `npm ci`, read from each locked version's registry manifest. Warning by default (`--fail-on-deprecated` for CI); dedupes identical `name@version@registry`. New `checkDeprecations()` API and `fetchPackumentManifest()` helper.
- **Remediator** — new `npm-check remediate` command. Bumps DIRECT deps that are deprecated or vulnerable (≥ `--min-severity`) to the registry `dist-tags.latest` (range operator preserved) and syncs the lockfile root; transitive findings reported as guidance. Lockfile-first (run `npm install` afterward). New `remediateDependencies()` API and `fetchPackument()` / `fetchLatestVersion()` helpers.
- **Config-file validation** — npm-check now validates all three files that govern an install. New `valid-package-json` (error) and `valid-npmrc` (warn) audit rules, "package.json" / ".npmrc (config)" report sections, and a `validate` command that checks lockfile + sibling package.json + project `.npmrc`. `validatePackageJson()` covers name/version validity, dependency-range syntax across all four sections, and field types; `validateNpmrc()` parses ini and forces plaintext auth tokens, `strict-ssl=false`, and disabled `rejectUnauthorized` to hard errors regardless of configured severity.
- **`no-fund` audit rule** (warn) — flags packages carrying `funding` metadata (npm's "N packages are looking for funding" notice). Self-clears when a project `.npmrc` sets `fund=false`.
- **npm v12 readiness** (for the [July 2026 breaking changes](https://github.blog/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/) where install scripts, git deps, and remote-URL deps become opt-in):
  - `install-scripts` rule now reconciles with npm v12's package.json `allowScripts` map (pinned `name@version` or name-only entries; `true`/`false`). It flags scripts that are pending approval or explicitly denied — i.e. the ones npm v12 will silently not run — and treats approved ones as clean. The report's Install scripts section shows `N scripts · X allowed · Y blocked` when the project is `allowScripts`-aware.
  - New `no-git-deps` rule (warn): flags git dependencies (need `--allow-git` under npm v12).
  - New `no-remote-deps` rule (warn): flags remote-URL / non-registry tarball dependencies (need `--allow-remote` under npm v12).
  - Report gains **Git dependencies** and **Remote-URL deps** sections. Exported `classifyInstallScripts()`.
- **Unified `report` command** (now the default — bare `npm-check` runs it). Runs every check in one pass — the 9 audit rules + registry integrity verification + license validation — and prints one clean, grouped report: a section summary table (Structure, Integrity, Resolved URLs, Licenses, Install scripts, Pinned versions, Orphans, Unused), then per-section detail, then a totals line. `--format json` for CI. Network/filesystem checks degrade gracefully (`--offline`/`--no-integrity`; licenses auto-skip without `node_modules`/approved-list). New API: `runReport()` / `formatReport()`.

### Changed
- **Package scope renamed** from `@moonlitlabs/npm-check` to `@dependably/npm-check`, aligning the package name with its `dependably.northwardlabs.ca` registry. The CLI command (`npm-check`) is unchanged.
- **`check --check hash` now verifies against the registry** instead of hashing the installed `node_modules` directory. The old approach compared a directory hash to npm's tarball integrity — two incompatible things — producing false-positive mismatches for every package. It now compares each locked `integrity` to the authoritative `dist.integrity` from the registry (base derived per-package from `resolved`, so private registries work), needs no `node_modules`, and reports unreachable/missing entries as `unresolved` (non-failing by default; `--fail-on-unresolved` to fail closed). New flags: `--concurrency`, `--timeout`, `--registry`, `--fail-on-unresolved`. `deriveRegistryBase` moved to `integrity.js` (re-exported from `checksum-fixer.js` for back-compat).
- **Fixer root-sync** — `fixPackageLock(lockfile, { packageJson })` now syncs a stale lockfile top-level + `packages['']` name/version (the report's "Structure & format" errors after a rename / version bump); the `fix` CLI auto-loads the sibling package.json.

### Fixed
- **Destructive dedupe (data loss).** `deduplicatePackages` keyed a map by `name#version`, but real v2/v3 packages-map entries carry no `.name` field (the name lives in the install path) — so it silently dropped **every** dependency, gutting `fix`/`dedupe` output down to the root (e.g. 440 entries → 1). A path-keyed packages map has no safe key-collapse (that is npm hoisting / re-resolution), so the packages map is now preserved; only the legacy v1 dependencies tree is name-deduped. Covered by a regression test.

## [1.4.0] - 2026-06-17

### Changed
- **Rebrand to `npm-check`**: the package, the CLI command, and all docs are now `npm-check`. The previous `package-lock-fixer` and `npfix` binaries are replaced by a single `npm-check` bin. Audit config files are now `.npm-checkrc.json` / `npm-check.config.json` (was `.npfixrc.json` / `npfix.config.json`).

### Added
- **Audit Rule `install-scripts`** (warn, 9 total): flags any dependency whose lockfile entry declares a lifecycle install script (`hasInstallScript` — preinstall/install/postinstall), the most common npm malware vector. Detection is purely static (no execution, no `node_modules` needed). Configurable `allow` list to ratify trusted packages; remediate by allowlisting or installing with `--ignore-scripts`.

## [1.3.0] - 2026-06-10

### Added
- **Prune Command**: New `npm-check prune` — removes orphaned packages from the lockfile, i.e. entries unreachable from the root package or any workspace by following dependency edges with npm's node_modules resolution rules (nested shadowing nearest-first, workspace `link:` targets, peer/optional deps included). Dry-run by default, `--write` with backup.
- **Unused Command**: New `npm-check unused` — flags dependencies declared in package.json that the application's source never imports (heuristic scan of require/import/dynamic-import/re-export specifiers across .js/.ts/etc., skipping node_modules and build output). npm-script mentions and `@types/*` of used packages count as used. Report-only; `--include-dev` and `--json` flags.
- **Audit Rules**: Three new rules (8 total):
  - `lockfile-sync` (error): package.json and the lockfile agree — name/version match, every declared dep present in the root entry with the same range and installed in the packages map, no lockfile-only leftovers.
  - `no-orphan-packages` (warn): no unreachable lockfile entries; suggests `npm-check prune`.
  - `unused-dependencies` (warn): every declared dependency is imported by the application; `includeDev`/`ignore` options.
- **API**: Exported `findOrphanedPackages`, `prunePackages`, `scanUsedPackages`, `findUnusedDependencies`, `specifierToPackageName`, and related error classes.

## [1.2.0] - 2026-06-10

### Added
- **Audit Command**: New `npm-check audit` — an opinionated, configurable linter for package-lock best practices that exits non-zero on failure (for CI gating). Five rules: `lockfile-version`, `valid-structure`, `integrity-hygiene`, `secure-resolved`, `pinned-versions`, each settable to error/warn/off with per-rule options. Config discovered from `.npm-checkrc.json` / `npm-check.config.json` with CLI overrides (`--rule`, `--max-warnings`, `--strict`, `--config`). Stylish and JSON report formats. Exit codes: 0 pass, 1 findings failure, 2 operational error.
- **Fix-Checksums Command**: New `npm-check fix-checksums` — fills missing, placeholder, and sha1 integrity hashes with real `dist.integrity` values fetched from each package's registry (derived per-package from its `resolved` URL, so private registries work). Concurrent fetching with `--concurrency`/`--timeout`, opt-in `--local-fallback` (loudly flagged: directory hashes are not npm tarball hashes). Exits 1 if any hashes remain unresolved.
- **Pin Command**: New `npm-check pin` — rewrites `^`/`~` ranges in package.json to the lockfile-resolved exact versions and syncs the lockfile root entry. Skips complex/git/file/alias ranges with reasons; `--include-peer` opt-in.
- **Upgrade Command**: New `npm-check upgrade` — convenience alias for `migrate 3` with no-op detection when already at v3.
- **API**: Exported `fixChecksums`, `deriveRegistryBase`, `pinVersions`, `classifyRange`, `runAudit`, `formatAuditReport`, `auditRules`, `loadAuditConfig`, `mergeConfig`, `fetchPackumentIntegrity`, `forEachPackageEntry`, `hashPackageDirectory`, and related error classes.
- **Registry Client Hardening**: `fetchPackumentIntegrity` checks HTTP status, supports timeouts, custom registry bases, scoped-name encoding, and distinguishes 404 (resolves null) from network failure (rejects).

### Fixed
- **Binary File Hashing**: `generateIntegrityFromFile` now hashes raw bytes instead of utf8-decoded text, which corrupted hashes of binary files (e.g. tarballs).
- **Validator vs Real Lockfiles**: `validatePackageLock` no longer requires `name` on non-root packages-map entries, no longer requires `version` on `link: true` entries, and accepts version-range strings in packages-map dependency fields — matching what npm actually writes.

## [1.1.0] - 2026-02-17

### Fixed
- **Integrity Hash Upgrade**: Fixed `upgradeIntegrityHashes` to correctly upgrade SHA1 hashes to SHA512 (was incorrectly using SHA256)
- **Root Package Integrity**: Fixed fixer incorrectly adding integrity field to root package entry `packages['']`
- **CSV Header Detection**: Fixed `parseLicensesCsv` that was always skipping the first license entry; now detects headers via SPDX pattern
- **Workspace Package Licensing**: Fixed workspace packages (with `link: true` or outside `node_modules/`) being incorrectly rejected during license checks
- **Missing package.json Handling**: Fixed missing `package.json` in packages treated as license rejection instead of unknown (now unknown in non-strict mode)

### Added
- **Strict Mode Validation**: Implemented `strictMode` option in validator to treat warnings as validation errors
- **Resolved URL Validation**: Added validation for `resolved` field to warn on invalid URL schemes (must start with https://, http://, git+, git://, or file:)
- **Extended Package.json Validation**: `validateAgainstPackageJson` now checks `devDependencies` and `optionalDependencies` in addition to `dependencies`
- **SPDX Parentheses Support**: Added support for parenthesized SPDX expressions like `(MIT OR Apache-2.0)`
- **CLI Version Flag**: Added `--version` / `-v` flag to display version information
- **Clean Backups Command**: Added `clean-backups` CLI command with optional `--keep N` parameter to remove old backups
- **Public API Exports**: Exported backup functions and integrity utilities from main `src/index.js` for public API access
- **Comprehensive Test Expansion**:
  - Parser tests: added tests for missing files, invalid JSON, serialization overwrite protection, and progress callbacks
  - Migrator tests: added V3→V1 rejection, content-correctness validation, and workspace survival across migrations
  - Fixer tests: added normalizeTo option, throwOnError behavior, empty fixes validation, and root package exclusion
  - Checker tests: added headerless CSV support, workspace link skipping, missing package.json as unknown, and parenthesized SPDX matching
  - Validator tests: added strictMode behavior, resolved URL warnings, and devDep/optDep detection
- **Code Coverage Configuration**: Added `collectCoverageFrom` and `coverageThresholds` to Jest config; added `test:coverage` npm script

### Changed
- **CLI Help Text**: Updated `upgrade-hashes` command description from `sha1→sha256` to `sha1→sha512`
- **Documentation**: Moved streaming parser, parallel processing, and progress reporting from "Future" to "Implemented" features in `src/readme.md`

## [1.0.0] - 2026-01-26

### Added

#### Core Features
- **Format Library** (`src/format-library.js`): Comprehensive utilities for detecting lockfile versions (v1, v2, v3) and parsing/stringifying lockfiles
- **Validation Engine** (`src/validator.js`): Structural, data, and consistency validation with configurable options
- **Bidirectional Migrator** (`src/migrator.js`): Full support for v1↔v2↔v3 migration paths with automatic path chaining
- **Parser/IO Utilities** (`src/parser.js`): Safe reading and writing of lockfiles with error handling
- **Updater Core** (`src/updater.js`): Integrity hash upgrading (SHA1/SHA256 → SHA512) and package deduplication
- **Automated Fixer** (`src/fixer.js`): Smart fixing strategies with auto-migration, placeholder integrity filling, and deduplication
- **Backup System** (`src/backup.js`): Non-destructive file operations with timestamped backups
  - `createBackup()`: Create ISO-timestamped backups
  - `listBackups()`: List all available backups for a file
  - `restoreFromLatestBackup()`: Restore from the most recent backup
  - `cleanOldBackups()`: Remove backups older than specified days
- **Integrity Generation** (`src/integrity.js`): SHA512 hash generation and validation
  - `generateIntegrityFromData()`: Generate hash from data
  - `generateIntegrityFromFile()`: Generate hash from file path
  - `isValidIntegrity()`: Validate integrity format
  - `isPlaceholder()`: Detect placeholder hashes

#### CLI Interface
- **Enhanced CLI** (`bin/cli.js`): Commands for all core operations
  - `validate`: Validate lockfiles
  - `migrate`: Migrate between versions
  - `upgrade-hashes`: Upgrade integrity hashes
  - `dedupe`: Deduplicate packages
  - `fix`: Apply all automatic fixes
  - `backups`: List available backups
  - `restore`: Restore from latest backup
- **Safe Modifications**: `--write` flag creates automatic backups before file changes
- **Detailed Output**: Fix command shows list of applied fixes

#### Testing
- Comprehensive test suite with 58 tests across 7 test files
- Edge case coverage:
  - Workspace dependencies with proper isolation
  - Git dependencies with hash preservation
  - Optional and peer dependencies handling
  - Bundled package deduplication
  - Empty lockfiles and missing files
  - Custom resolved URLs preservation
  - Migration path chaining (v1→v2→v3)
  - Integrity validation and placeholder detection

#### Development & Quality
- **ESLint Configuration** (`.eslintrc.cjs`): Enforced code quality standards
- **Jest Configuration** (`jest.config.mjs`): ESM-compatible testing framework
- **Babel Configuration** (`.babelrc`): ES6+ transpilation
- **Pre-commit Hooks**: Automatic linting and fast test validation
- **Development Setup** (`setup.js`): Environment configuration script

#### Documentation
- **README.md**: Comprehensive documentation with CLI and API examples
- **Project Plan** (`project_plan.txt`): Implementation roadmap with completed and planned features

### Technical Details

#### Supported Lockfile Versions
- npm package-lock v1
- npm package-lock v2
- npm package-lock v3

#### Key Algorithms
- **Hash Upgrade**: SHA1 → SHA256 → SHA512
- **Deduplication**: Removes redundant package entries while preserving workspace dependencies
- **Migration Chaining**: Automatically routes migrations through intermediate versions
- **Integrity Validation**: Regex-based format validation with SHA512 standard

#### Non-Destructive Design
- All file modifications create timestamped backups in `.backups/` directory
- No automatic deletions without backup recovery options
- Safe defaults for all operations

### Project Structure
```
src/
  ├── backup.js          # File backup utilities
  ├── format-library.js  # Version detection and lockfile format handling
  ├── fixer.js           # Automated fixing strategies
  ├── index.js           # Main API exports
  ├── integrity.js       # SHA512 hashing and validation
  ├── migrator.js        # Version migration logic
  ├── parser.js          # File I/O utilities
  ├── updater.js         # Hash upgrading and deduplication
  └── validator.js       # Lockfile validation
bin/
  └── cli.js             # Command-line interface
tests/
  ├── backup.test.js
  ├── fixer.test.js
  ├── integrity.test.js
  ├── migrator.test.js
  ├── parser.test.js
  ├── updater.test.js
  └── validator.test.js
```

### API Reference

#### Main Functions
```javascript
// Parsing
parseLockfile(filePath) → Object

// Serialization
serializeLockfile(data) → string

// Validation
validatePackageLock(data, options) → Object

// Migration
migrateToVersion(data, targetVersion) → Object

// Fixing
fixPackageLock(data, options) → {fixedLockfile, fixes}

// Utilities
upgradeIntegrityHashes(data) → Object
deduplicatePackages(data, options) → Object
```

#### Backup Operations
```javascript
createBackup(filePath) → string | null
listBackups(fileName) → Array<{name, path, date}>
restoreFromLatestBackup(fileName) → boolean
cleanOldBackups(filePattern, daysOld) → number
```

#### Integrity Operations
```javascript
generateIntegrityFromData(data) → string
generateIntegrityFromFile(filePath) → string | null
isValidIntegrity(integrity) → boolean
isPlaceholder(integrity) → boolean
```

### Dependencies
- **Runtime**: Node.js 14+, no production dependencies
- **Development**:
  - Babel (@babel/core, @babel/preset-env, babel-jest)
  - ESLint (^8.0.0)
  - Jest (^29.0.0)

### Known Limitations
- Requires Node.js 14 or higher
- Lockfile backup directory (`.backups/`) must be writable
- Git dependencies are identified by `resolved` field format

### Future Enhancements (Planned)
- Full Updater features: targeted dependency updates, rollback capability, change diffs
- Backup & rollback system enhancements: compression, retention policies
- Interactive conflict-resolution flow: CLI-driven prompts or small TUI
- Performance improvements for large lockfiles: streaming, memory optimization
- Plugin system for custom validators and migration hooks
- GitHub Actions CI for automated testing and linting

---

For detailed usage examples and API documentation, see [README.md](README.md).
