# Development and release

This package is a standalone public n8n community-node repository. Keep hosted
OrbitPage implementation details, private SaaS code, secrets, and internal
operational data outside it.

## Repository layout

```text
credentials/              OrbitPage API credential definition
nodes/OrbitPage/           action node, transport, properties, operation catalog
nodes/OrbitPageTrigger/    polling trigger
nodes/shared/              n8n compatibility helpers
docs/                      documentation index and generated operation matrix
docs/guides/               maintained user and contributor guides
examples/                  importable example workflows
scripts/                   package-load and documentation checks
test/                      Vitest tests
```

`dist/` and `node_modules/` are local generated directories and are ignored by
Git. The published npm package includes the built `dist/` output.

## Development setup

Use Node.js 24 for the full development toolchain:

```bash
npm ci
npm run dev
```

Lint and test commands install the official community rules from the private
lockfile in `scripts/lint-tools`. This keeps the patched parser dependencies
local to development. The plugin uses ESLint and the workflow SDK from the
root installation. Run `npm run lint:install` before using ESLint directly
in an editor. The published node contains no lint tools or dependency overrides.

The package still supports Node.js 22.22 and CI checks both runtime versions.
The workflow SDK's native `isolated-vm` dependency requires Node.js 24, so
`npm ci --engine-strict` fails on Node.js 22. Passing the node's loading and
behavioral tests on Node.js 22 does not validate that native expression engine.

The development command links this checkout into an isolated n8n user folder,
builds the package, watches TypeScript, and starts n8n with live reload. Use
`npm run dev -- --external-n8n` with a separately managed n8n instance, or
`--custom-user-folder <directory>` to select its user folder. An existing link
to another checkout is rejected rather than overwritten.

Useful commands:

| Command | Purpose |
| --- | --- |
| `npm run lint` | Run the official n8n node lint rules |
| `npm run build` | Clean `dist`, compile TypeScript, and copy node assets and metadata |
| `npm run load:check` | Load published node and credential classes in an isolated n8n-style runtime |
| `npm run docs:generate` | Regenerate the operation matrix from the built typed catalog |
| `npm run docs:check` | Fail if the checked-in operation matrix is stale |
| `npm test` | Run the Vitest suite |
| `npm run check` | Run lint, build, load, documentation, and test checks |
| `npm run audit:runtime` | Check the dependency graph shipped to n8n installations |

Run `npm run check` before opening a pull request.

The lint configuration retains the official n8n Cloud-compatible community,
credential, node, TypeScript, and import rules. Build and release preparation use
Node.js, TypeScript, npm, and Git directly to avoid unrelated CLI scaffolding
and AI dependencies. CI and publishing require a clean audit of the dependency
graph shipped to n8n installations. Review the full development audit separately;
upstream n8n tooling can temporarily report advisories that are not included in
the published package.

## Architecture

The package intentionally uses one programmatic action node. Although simple
HTTP integrations can use a declarative node, OrbitPage also requires:

- a typed catalog spanning 65 workspace API operations and three n8n
  convenience operations (68 operations total);
- automatic revision preflight requests;
- direct signed binary uploads;
- per-input item linking and `Continue On Fail` behavior;
- guarded relative custom API requests.

Keep ordinary operation metadata in `nodes/OrbitPage/operations.ts`. Add custom
execution code only when behavior cannot be represented by the shared guided
request path.

## Changing an operation

1. Confirm the method, path, scope, parameters, request body, and revision
   behavior against the public OpenAPI contract.
2. Update `nodes/OrbitPage/operations.ts`.
3. Update `nodes/OrbitPage/description.ts` only when the editor needs a new
   field or display rule.
4. Update execution or transport code only when the request needs special
   handling.
5. Add tests for catalog reachability and runtime behavior.
6. Run:

   ```bash
   npm run build
   npm run docs:generate
   npm run check
   ```

`docs/OPERATIONS.md` is generated. Never edit it manually. Review its diff to
confirm that the public documentation reflects the intended catalog change.

If the public OpenAPI contract changes but the node cannot support the new
operation yet, do not silently update the documented operation count. Record
the gap and complete the implementation before claiming full coverage.

## Runtime expectations

- Preserve `pairedItem` linking for every input item.
- Preserve intentional `Continue On Fail` behavior.
- Never log credentials, signed URLs, or sensitive response bodies.
- Keep bearer authentication on the configured OrbitPage host.
- Require HTTPS except for explicit localhost development.
- Do not add runtime dependencies without a concrete need and review.
- Keep generated and hand-written documentation links relative within the
  package so they work on GitHub and npm.

## Tests

At minimum, a behavioral change should cover its successful request and its
important failure mode. High-risk areas include:

- automatic and manual revision handling;
- path substitution and custom-path validation;
- cross-origin and signed-upload behavior;
- upload finalization and cleanup;
- trigger baseline and snapshot changes;
- output item linking and `Continue On Fail`;
- credential Base URL and connection-test behavior.

The operation-count test protects the current catalog shape but is not a
substitute for request-level tests or comparison with the live OpenAPI contract.

## Versioning

The npm package follows semantic versioning:

- patch: compatible bug fixes and documentation corrections;
- minor: compatible operations or capabilities;
- major: package-level breaking changes.

The n8n node `version` is separate from the npm version. Increase the node
version when stored workflow parameters or execution semantics require n8n to
distinguish old and new node behavior; do not increment it for every npm patch.

Update `CHANGELOG.md` for user-visible changes. Compatibility-sensitive field
renames need an explicit migration or backward-compatible fallback.

## Release process

Releases are maintainer-only:

1. Confirm the working tree contains only the intended public changes.
2. Confirm the intended release notes and semantic-version impact.
3. Run `npm run check`.
4. Inspect `npm pack --dry-run` for unexpected private or source files.
5. Commit the release notes with the intended version and date in `CHANGELOG.md`.
   Run `npm run release -- patch` (or `minor` / `major`). The script requires a
   clean `main`, the public origin and its upstream, fetches remote main, runs
   the checks, and uses `npm version` to update both manifests, commit, and tag.
   It atomically pushes main and the exact version tag. It never publishes npm
   locally. If the push fails, inspect the local release commit/tag and remote
   state before retrying the push; do not increment the version again.
6. Confirm the pushed `X.Y.Z` tag exactly matches `package.json` and both version
   fields in `package-lock.json`.
7. The GitHub Publish workflow verifies main ancestry, runs the complete package
   check and dependency audit, inspects `npm pack --dry-run`, and invokes
   `npm publish --provenance` with npm authentication and GitHub OIDC provenance.
   The prepublish guard requires this repository's matching tag workflow.
8. After npm reports the new version, run the official community-package scan:

   ```bash
   npx --yes @n8n/scan-community-package n8n-nodes-orbitpage
   ```

9. Confirm the npm description, keywords, README, repository link, homepage,
   provenance, and automatically created GitHub release all show the new
   version.
10. For an initial verification, submit the scanned package through the
    [n8n Creator Portal](https://creators.n8n.io/nodes). For an already verified
    node, n8n monitors npm versions and propagates updates after a quick
    re-review, as described in the approval email. Check the portal for any
    requested follow-up and confirm catalog availability separately from npm
    publication. Do not describe the package as preinstalled or built into n8n.

The workflow currently authenticates with the repository's `NPM_TOKEN` secret
and signs provenance through GitHub OIDC. Replace the token with npm Trusted
Publishing for `.github/workflows/publish.yml` when the package setting is
configured; never commit registry credentials.

GitHub's About description, website, topics, and social-preview image are
repository settings rather than package files. Review them after a release so
they remain aligned with the workspace-only public package.

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the pull-request checklist.
