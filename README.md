# Develocity Artifact Cache GitHub Action

Cache Gradle, Maven, npm, pip, Sonar, Playwright, Cypress, and Docker dependencies and build
outputs in GitHub Actions with the
[Develocity Artifact Cache](https://docs.develocity.ai/artifact-cache/),
in a single workflow step. The action restores the cache before your build and stores
it afterward automatically.

## Why use this action?

The action integrates the Develocity Artifact Cache the way you already integrate other
tooling in GitHub Actions: a single step you add to a job, in the same shape as
`setup-gradle`, `setup-node`, or `setup-java`. It manages the whole cache lifecycle for
you:

- **One step, both phases.** The action restores in its main step and stores in an
  automatic post step. You do not write or order a separate store step, and a cache
  problem never fails the build (see [Warnings](#warnings) for what does).
- **Every cache type, autodetected.** It caches Gradle, Maven, npm, pip, Sonar, Playwright,
  Cypress, and Docker content automatically, with no per-type configuration.
- **Cache images that work out of the box.** Images are generated per repository and job and
  isolated by runner operating system and architecture, with smart fallbacks to the base branch and
  the repository default branch, so new branches restore instead of starting cold.
- **A verified, tested CLI.** The action downloads a checksum-verified CLI JAR and defaults
  to the version pinned and tested for this release, so you do not track CLI versions or
  download URLs yourself.
- **Visible results.** A run's cache activity is summarized as a table in the job summary
  (whenever the action reaches the cache), and Gradle and Maven builds surface the same
  metrics in their Build Scan.

Already driving the CLI by hand? See
[Migrating from a custom setup](#migrating-from-a-custom-artifact-cache-cli-setup).

## Quick start

Add the action to a job **once**, before the steps whose dependencies you want cached.
It runs in two automatic phases:

- its **main** step, where you place it in the job, **restores** the cache, and
- a **post** step that GitHub runs at the **end of the job** **stores** the cache.

You do **not** add a separate step to store. The post step is registered automatically,
the same model as [`actions/cache`](https://github.com/actions/cache) and
[`gradle/actions`](https://github.com/gradle/actions).

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-java@v5 # provides the JDK your build runs on
        with:
          distribution: temurin
          java-version: '21'

      - uses: gradle/develocity-artifact-cache-github-action@v1
        with:
          develocity-url: https://develocity.example.com
          develocity-access-key: ${{ secrets.DEVELOCITY_ACCESS_KEY }}

      - run: ./gradlew build # uses the restored cache; its output is stored after the job
```

Place the action **before** your build so the restore happens first. The store then runs
only when the **job succeeds** (it is skipped if a job step failed), and a cache problem
**never fails the build**. To make the cache **read-only** (restore, but never store), set
`cache-read-only: true`.

### Using with `setup-gradle`

When your workflow also uses [`gradle/actions/setup-gradle`](https://github.com/gradle/actions),
two things matter:

1. **Apply `setup-gradle` before this action.** `setup-gradle` establishes the Gradle User
   Home for the job — it creates the directory, writes its init scripts, and exports
   `GRADLE_USER_HOME`. Running it first lets this action's CLI auto-detect that same Gradle
   User Home, so the cache is **restored into, and stored from, the location your Gradle
   build actually uses**. If this action ran first, it would resolve the default Gradle User
   Home, which may not match the one `setup-gradle` goes on to configure — notably on
   Windows, where `setup-gradle` can relocate it.
2. **Disable `setup-gradle`'s own Gradle User Home caching.** This action already caches the
   Gradle dependencies that `setup-gradle`'s cache would otherwise store; disabling it defers
   to this action and avoids both mechanisms caching the same content. On `gradle/actions`
   6.4.0 or newer, set `cache-provider: external`, which keeps the job summary accurate by
   reporting that caching is handled externally rather than turned off; on older versions, set
   `cache-disabled: true`.

```yaml
      - uses: gradle/actions/setup-gradle@v6
        with:
          cache-provider: external # defer dependency caching to the Artifact Cache action

      - uses: gradle/develocity-artifact-cache-github-action@v1
        with:
          develocity-url: https://develocity.example.com
          develocity-access-key: ${{ secrets.DEVELOCITY_ACCESS_KEY }}

      - run: ./gradlew build
```

On `gradle/actions` 6.5.0 or newer, `setup-gradle` also authenticates with workload identity
when `develocity-url` is set and no access key is configured, so both actions can use
[workload identity](#workload-identity) instead. Grant the job `id-token: write` once and give
neither action a key: each mints its own OIDC token, `setup-gradle` for `develocity-url` and
this action for `develocity-edge-url`. This action never reads the `DEVELOCITY_ACCESS_KEY`
that `setup-gradle` exports.

```yaml
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7

      - uses: gradle/actions/setup-gradle@v6
        with:
          develocity-url: https://develocity.example.com
          cache-provider: external # defer dependency caching to the Artifact Cache action

      - uses: gradle/develocity-artifact-cache-github-action@v1
        with:
          develocity-edge-url: https://develocity.example.com

      - run: ./gradlew build
```

`setup-gradle` uses `develocity-url` exactly as written as the token's audience, while this
action uses the origin of its endpoint. Write both URLs without a path or trailing slash, as
above, and one workload identity rule serves both. When they differ, for example because the
Edge has its own host, set `develocity-oidc-audience` to the `setup-gradle` audience or add a
rule for each audience.

One rule for both actions is the simpler setup. A token gets the grants of every rule it
matches, and `setup-gradle` exports its token to every later step, so with one rule that token
can use the Artifact Cache as well. To keep Artifact Cache access out of that exported token,
give this action an audience of its own with `develocity-oidc-audience` (such as
`https://develocity.example.com/artifact-cache`), and grant Artifact Cache access only through a
rule with that audience. This limits the exported token, not the steps: `id-token: write`
applies to the whole job, so any later step can still request its own OIDC token for that
audience.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `develocity-url` | one of¹ | (none) | Develocity server URL, passed to the CLI as `--dv-server`. Must be an `http` or `https` URL with no credentials, query string, fragment or embedded control character. |
| `develocity-edge-url` | one of¹ | (none) | Develocity Edge URL, passed to the CLI as `--dv-edge` to target an Edge directly instead of a server. Whichever endpoint is set also identifies the Develocity host for the access-key lookup and short-lived-token exchange. Must be an `http` or `https` URL with no credentials, query string, fragment or embedded control character. |
| `develocity-auth` | no | (none) | `workload-identity` always authenticates with a GitHub OIDC token, ignoring `develocity-access-key`. Unset or `access-key` uses `develocity-access-key` when it is set and falls back to workload identity otherwise. Any other value fails the step (see [Authentication](#authentication)). |
| `develocity-access-key` | no | (none) | Access key for the chosen endpoint host (`develocity-url` or `develocity-edge-url`) in `host=key` form (the only key source). The action exchanges it for a short-lived token used for its own cache restore/store, and, when the AC CLI is downloaded via the edge route, as the bearer credential for that download — it is not exported to other steps. When unset or blank, the action falls back to [workload identity](#workload-identity); if that fails too, it warns and skips. Ignored when `develocity-auth` is `workload-identity` (see [Authentication](#authentication)). |
| `develocity-oidc-audience` | no | origin of the chosen endpoint | Audience of the GitHub OIDC token the action mints; must match the workload identity rule. Ignored when the action authenticates with `develocity-access-key` (see [Workload identity](#workload-identity)). |
| `develocity-token-expiry` | no | `2` | Lifetime, in hours, of each short-lived token obtained from the access key or OIDC token. The main and post steps each obtain their own, so it only has to cover one cache operation (see [Authentication](#authentication)). A value that is not a whole number fails the step. |
| `image-names` | no | (none) | Ordered image names, one per line: the first is the primary (stored under, tried first on restore), the rest are restore-only fallbacks. Replaces the auto-generated name (see [Cache image names](#cache-image-names)). |
| `cache-read-only` | no | `false` | When `true`, restore only: the post step skips the store. |
| `enable-docker-builders` | no | `false` | Also cache the base images that running buildx builders (`docker-container` driver) pulled, and copy them into every running builder on restore (`--enable-docker-builders`). See [Cache coverage](#cache-coverage-and-observability) for the step order it needs. Left off the command when `additional-cli-args` already passes `--enable-docker-builders`. |
| `cli-version` | no | pinned general-availability version | Artifact Cache CLI version to download. Defaults to the tested version the action pins; usually leave unset (see [Versioning](#versioning)). |
| `cli-repository` | no | public URL, or the edge route when the action detects an edge-capable Develocity node | JAR download source: the directory holding the JARs (see [Downloading the Artifact Cache CLI](#downloading-the-artifact-cache-cli) for the layout). Set to an internal mirror for air-gapped runners. An explicit value always wins over the edge route (see [Downloading the Artifact Cache CLI](#downloading-the-artifact-cache-cli)). Must be an `https` URL unless `cli-repository-allow-insecure` is set. It must carry no credentials, query string, fragment or embedded control character. The hostname must be an IPv4 address, an IPv6 address in square brackets, or dot-separated labels of letters, digits and hyphens. No label may start or end with a hyphen. A name of more than one label must end in a label that starts with a letter. The action rejects a name with an underscore or a non-ASCII character. The Jenkins plugin's `cliRepository` accepts the same hostnames. |
| `cli-repository-header` | no | (none) | A single `Name: Value` HTTP header for an authenticated mirror. Supply via a secret. The action sends it only to an explicit `cli-repository`. When `cli-repository` is unset, the action sends it neither to the public default download location nor on the edge route. The edge route authenticates with its own bearer token. The action warns that it dropped the header. A malformed value still fails the step. |
| `develocity-url-allow-insecure` | no | `false` | Allow the endpoint (`develocity-url` or `develocity-edge-url`) to be a plain-`http` URL. The default warns and skips before any credential is sent, since over `http` the access key or OIDC token travels in cleartext. Matches the Jenkins plugin's `develocityUrlAllowInsecure` (see [Security](#security)). |
| `allow-untrusted` | no | `false` | Accept the endpoint's TLS certificate without verifying its chain or the host it names. This covers the token exchange, the CLI download from its Edge node, and the CLI itself (`--allow-untrusted-server`). The action still verifies a `cli-repository` mirror and any redirect away from the endpoint. Matches the Jenkins plugin's `allowUntrusted` (see [Security](#security)). |
| `cli-repository-allow-insecure` | no | `false` | Allow the CLI download over plain `http`: from a `cli-repository` mirror, or from the Edge node at an `http` endpoint (which also needs `develocity-url-allow-insecure`). The default rejects `http`; enable only for trusted internal CI without TLS (over `http` the download and any `cli-repository-header` credential, or on the edge route the bearer token, are sent in cleartext). |
| `cli-sha256` | no | (built in) | Expected JAR SHA-256. Required when `cli-version` pins a version the action does not ship a checksum for. Without it, the action refuses that version and skips caching. Setting it without `cli-version` fails the step. |
| `additional-cli-args` | no | (none) | Extra CLI arguments (one per line) appended to restore and store. The action fails the step on an entry that names a flag it manages: `--dv-server`, `--image-name`, `--cache-metrics-file`, `--dv-edge` or `--allow-untrusted-server` (set `allow-untrusted` instead). An entry names a flag when its first whitespace-delimited token, up to any `=`, is that flag. It also fails the step on an entry that starts with `@`, such as `@args.txt`, because the CLI expands it into arguments the action cannot check. To pass a value that starts with `@`, attach it to its flag, as in `--flag=@value`. The CLI quotes an argument it does not recognize in its output, and the action echoes that output when a phase fails. So the action registers each value of 8 or more characters with `core.setSecret`, whether or not it is a secret. The runner then shows it as `***` in the rest of the job log, including later steps. The mask cannot be removed. A shorter value stays readable. |

¹ Provide exactly one of `develocity-url` or `develocity-edge-url` — they are mutually exclusive.

## Authentication

The action authenticates to the endpoint it targets (whichever of `develocity-url` or
`develocity-edge-url` you set) with one of two credentials: an access key, or a GitHub OIDC
token the action mints itself ([workload identity](#workload-identity)). Which one it uses
depends on `develocity-auth` and on whether `develocity-access-key` is set:

| `develocity-auth` | `develocity-access-key` | Credential |
| --- | --- | --- |
| unset or `access-key` | set | the access key |
| unset or `access-key` | unset or blank | a GitHub OIDC token (the fallback) |
| `workload-identity` | either (ignored) | a GitHub OIDC token |

Any other `develocity-auth` value **fails the step**. An access key needs only the secret it
is stored in. A GitHub OIDC token needs Develocity 2026.3 or later, a workload identity rule,
`id-token: write` on the job, and `develocity-edge-url`.

Most workflows leave `develocity-auth` unset. Set it to `workload-identity` when a key may
still reach the action, for example from a shared workflow that passes one to every caller,
and the job should authenticate with workload identity anyway.

The action logs which credential it selected, or the rule that made it skip. Outside
`develocity-auth: workload-identity`, a key that is set is never replaced by an OIDC token.
When the action cannot use that key (see [Access key](#access-key)), it **warns and skips
all cache activity for the job**. It skips the same way when neither credential is available,
and it never fails the build over either. Pull requests from forks
have neither credential, because GitHub gives them neither secrets nor OIDC tokens.

### Access key

Supply the key through the **`develocity-access-key` input**, the **only**
key source: the action does **not** read the `DEVELOCITY_ACCESS_KEY` environment variable or
`keys.properties`, so it never authenticates with an ambient key you did not explicitly pass
to it.

```yaml
      - uses: gradle/develocity-artifact-cache-github-action@v1
        with:
          develocity-url: https://develocity.example.com
          develocity-access-key: ${{ secrets.DEVELOCITY_ACCESS_KEY }}
```

Provide it in **`host=key` form** (e.g. `develocity.example.com=<key>`, or a
`;`-separated `host1=key1;host2=key2` list), matching the `DEVELOCITY_ACCESS_KEY` format
used across the Develocity ecosystem (the DV build agents, `keys.properties`, and
`setup-gradle`). A bare key value is not accepted. The action uses the entry for the
chosen endpoint host, so a key for another host is never sent to it.

The action is fail-safe: if the key is not in `host=key` form or has no entry for the chosen
endpoint host, the action **warns and skips all cache activity for the job** rather than
failing the build.

### Workload identity

Requires Develocity **2026.3 or later**. The action uses workload identity when
`develocity-auth` is `workload-identity`, or when `develocity-access-key` is not set. Instead
of a long-lived access key kept in a secret, it mints a short-lived OIDC token from
[GitHub's OIDC provider](https://docs.github.com/en/actions/concepts/security/openid-connect)
and exchanges it with Develocity, so there is no access key to store as a GitHub Actions
secret. Three things have to be in place:

1. **A workload identity rule on the Develocity server** that accepts the token. Develocity
   validates it against the issuer, audience, and claim requirements on the matching rule,
   and the rule decides what the token grants. The issuer is
   `https://token.actions.githubusercontent.com` on GitHub.com, and
   `https://HOSTNAME/_services/token/actions` on GitHub Enterprise Server. Set the rule's
   audience to the origin of the URL the action targets, such as
   `https://develocity.example.com` (see the audience paragraph below). An administrator
   configures it; see
   [Workload Identity](https://develocity.ai/help/workload-identity) in the Develocity
   documentation.
2. **The `id-token: write` permission on the job.** Without it GitHub offers the job no OIDC
   token, and the action warns that workload identity failed and skips all cache activity.
   Declaring `permissions` replaces the defaults, so also list the ones the job already
   relies on, such as `contents: read` for `actions/checkout`.
3. **`develocity-edge-url`, not `develocity-url`.** Workload identity currently works only
   when the action targets an Edge directly. Through `develocity-url` the Artifact Cache CLI
   discovers its Edge first, and discovery rejects a workload identity token. Develocity
   2026.1 and later has a built-in Edge, so the Develocity server's own URL works as
   `develocity-edge-url`, as in the example below.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # lets the action mint a GitHub OIDC token
    steps:
      - uses: actions/checkout@v7

      - uses: gradle/develocity-artifact-cache-github-action@v1
        with:
          develocity-edge-url: https://develocity.example.com
          # no develocity-access-key: the action falls back to workload identity

      - run: ./gradlew build
```

The token's audience defaults to the origin of the chosen endpoint, `develocity-edge-url`
here (`https://develocity.example.com` above, with no path or trailing slash). A non-default
port stays in it: `https://develocity.example.com:8443/` gives the audience
`https://develocity.example.com:8443`. It must match the audience on the workload identity
rule exactly. If the rule uses a different one, for
instance because the Edge has its own host while the rule names the server's, set
`develocity-oidc-audience`:

```yaml
        with:
          develocity-edge-url: https://develocity.example.com
          develocity-oidc-audience: https://github.com/acme
```

A GitHub OIDC token lasts about five minutes, so the action mints it and exchanges it for a
Develocity token straight away, in the step that uses it: the main step for the restore,
and the post step mints a new one for the store. `develocity-token-expiry` governs how long
each Develocity token lives.

The action's token is not shared with other steps. If a later step needs Develocity too (for
example `setup-gradle`, to publish Build Scans), it needs its own credential. `setup-gradle`
6.5.0 and newer authenticates with workload identity when it has no access key (see
[Using with `setup-gradle`](#using-with-setup-gradle)).

### Short-lived access tokens

Develocity access keys are long-lived, so exposing one to a whole workflow is a risk if it
leaks. To avoid that, the action immediately exchanges its credential (your access key, or
the OIDC token it minted) for a **short-lived Develocity token**. It hands the token to the
Artifact Cache CLI through a private, subprocess-scoped environment variable for cache restore
and store, and, when the AC CLI is downloaded via the edge route (see
[Downloading the Artifact Cache CLI](#downloading-the-artifact-cache-cli)), sends it as the
bearer credential on that download request. The token is used only for these action-internal
purposes — the credential it was exchanged for never leaves this action. If the exchange
fails, the action warns and skips rather than falling back to that credential.

The action does **not** set `DEVELOCITY_ACCESS_KEY` (or the token) for any other step. A cache
action shouldn't propagate credentials to the rest of the build, and — unlike Gradle, which
has `setup-gradle` — other build tools have no equivalent that would expect it. If a later step
needs to authenticate with Develocity (for example, to publish a Build Scan), give it its own
credentials: `setup-gradle`, for instance, exchanges an access key, or from 6.5.0 an OIDC
token, for a short-lived token and exports it for Gradle builds.

The token is not kept between steps. The post step exchanges the credential again for the
store, so no token is saved in the job's state and none outlives the step that uses it. Each
token is valid for **2 hours** by default, which `develocity-token-expiry` changes.

## Security

Whichever credential the action authenticates with, the access key you supply or the OIDC
token it mints, is exchanged for a short-lived Develocity token, and only that token reaches
the Artifact Cache CLI, through the host-scoped `DEVELOCITY_ACCESS_KEY` environment variable.
The credential itself is never passed to the CLI, and the action does not fall back to it
when the exchange fails. To limit its exposure:

- on the access-key path, supply the key through a repository or organization **secret**, as
  above, rather than a literal, and prefer an access key **scoped to only the servers and
  permissions** it needs;
- on the [workload identity path](#workload-identity) there
  is no key to store at all: the action mints a short-lived GitHub OIDC token, and the
  matching workload identity rule on the Develocity server decides what it grants.

Even without `develocity-auth: workload-identity`, the action uses workload identity whenever
`develocity-access-key` is unset or blank and the job grants `id-token: write`. It mints a
token whose audience is the Develocity endpoint, so the token is of no use anywhere else, and
it lasts about five minutes. An audience set with `develocity-oidc-audience` is used instead; if it is one that
other services also accept (GitHub's default, the repository owner URL, for example), the
token is valid there too. The token only authenticates if a workload identity rule on that
server matches the repository's claims. A misspelled secret name in such a repository
therefore authenticates with the rule's permissions rather than failing. The log line naming
the selected credential shows which one it was.

The action sends a credential only over `https` unless you opt in. An `http` endpoint makes
the action warn and skip all cache activity before it resolves or mints anything; set
`develocity-url-allow-insecure: true` only for a trusted internal network without TLS. For an
endpoint with a self-signed or internal certificate, prefer installing the certificate on the
runner. `allow-untrusted: true` turns verification off for the endpoint instead, for the token
exchange, the CLI download from its Edge node, and the CLI. Both inputs match the Jenkins
plugin's `develocityUrlAllowInsecure` and `allowUntrusted`.

Both the supplied credential and the exchanged token are registered with the runner as masked
values, so they are redacted from the workflow log.

### Verifying provenance

Every `v*.*.*` and `snapshot` tag push triggers the `verify-provenance` workflow. The push
only starts a signal workflow; `verify-provenance` runs on its `workflow_run` event, and GitHub
always runs a `workflow_run` workflow from the default branch, never from the pushed tag. So a
tampered tag can't change how it is checked. A tag can avoid starting a run by dropping the
signal workflow from its own tree, so the workflow also re-verifies every attested tag daily.
The workflow checks:

1. that the envelope's keyid selects a pinned public key from `.github/keys/` on the default
   branch whose SHA-256 fingerprint is pinned. The keyid is not signed; it only chooses which
   pinned key the signature must verify against. The keyid is the first 6 hex characters of
   the signing key's fingerprint. The publishing build signs envelopes with its current key;
   older tags carry the signature of an earlier pinned key. Keys are kept after a rotation,
   so older tags still verify;
2. the Ed25519 signature over the DSSE envelope (`attestation.dsse.json`) with that key, and
   that the envelope carries an in-toto statement with the expected predicate type;
3. that the envelope's subject names this artifact, the registry it is published to, and the
   pushed tag (for `snapshot`, `snapshot-` followed by the first 12 hex digits of
   `bundle.tar`'s SHA-256);
4. a hash chain from the subject digest through `oci-manifest.json` to `bundle.tar`;
5. that the checked-out `action.yml`, `dist/`, and the other bundled files are byte-identical to
   `bundle.tar`'s contents, failing on any bundle entry that is not a regular file or directory,
   and that the tag tracks no other files apart from the three provenance files and `.github/`.

A moving tag such as `snapshot` is re-verified on each move. Pushing a `v<major>` tag runs no
verification; verify the full-version release tag it points at, which
`git tag --points-at 'v1^{commit}' --list 'v*.*.*'` lists (for `v1`). The list can include a
release candidate on the same commit; verify the release tag, since a release candidate's tag
fails the identity check against the release's envelope. Releases before `v1.1.0` were
published without provenance and can't be verified.

To verify a tag locally you need bash 4.1 or later, git, GNU coreutils, diffutils, findutils,
grep, sed, tar, OpenSSL 3, and jq. Copy the script below from the README on the default
branch of
[`gradle/develocity-artifact-cache-github-action`](https://github.com/gradle/develocity-artifact-cache-github-action),
not from the tag you are verifying: it pins the key fingerprints, and a tampered tag can change
its own copy. Save it as `verify-provenance.sh`, clone that repository with
`git clone https://github.com/gradle/develocity-artifact-cache-github-action.git` (the script
needs its full history and `origin/HEAD`, so no `--depth` or `--single-branch`), check out the
tag, and run the script from the root of the clone with `TAG` set to that tag, for example
`TAG=v1.2.3 bash verify-provenance.sh`. Pasting it into an interactive shell instead lets
`set -e` close that shell on the first failure.

```bash
#!/usr/bin/env bash
set -euo pipefail
TAG=${TAG:?set TAG to the tag you checked out}
# Mirrors the fingerprints pinned in .github/workflows/verify-provenance.yml on the default branch; update both together
PINNED_KEY_SHA256S="6bce0a45a2caeef7bd185bcb887a4f469279da97b9254e34a5b8e9e349498041 f5ffc38bb7acd59bcb557fed0ed1db0ef17f5783020c5ae2aab80b53c6a7b856 31b6beefc757919cd8f4162c1a1b7edc0239d58b4064426ffde06fd3429f69c5"
BUNDLE_REGISTRY=544741663861.dkr.ecr.eu-central-1.amazonaws.com
WORK_DIR=$(mktemp -d)
trap 'rm -rf "$WORK_DIR"' EXIT

# Resolve the tag under verification and the default branch's pinned public keys
TAG_PATTERN='^(v[0-9]+\.[0-9]+\.[0-9]+[A-Za-z0-9.-]*|snapshot)$'
[[ "$TAG" =~ $TAG_PATTERN ]]
KEYS_DIR="$WORK_DIR/keys"
mkdir -p "$KEYS_DIR"
git archive origin/HEAD .github/keys | tar -x -C "$KEYS_DIR" --strip-components=2

# Select the pinned public key the envelope's keyid names
ENVELOPE_KEYID=$(jq -r '.signatures[0].keyid' attestation.dsse.json)
case "$ENVELOPE_KEYID" in ''|null) exit 1 ;; esac
PINNED_KEY=
for KEY_FILE in "$KEYS_DIR"/*.pem; do
  KEY_SHA256=$(openssl pkey -pubin -in "$KEY_FILE" -outform DER | openssl dgst -sha256 | sed 's/^.* //')
  for PINNED_SHA256 in $PINNED_KEY_SHA256S; do
    if [ "$KEY_SHA256" = "$PINNED_SHA256" ] && [ "${PINNED_SHA256:0:6}" = "$ENVELOPE_KEYID" ]; then
      PINNED_KEY=$KEY_FILE
    fi
  done
done
[ -n "$PINNED_KEY" ]

# Verify the DSSE envelope signature
PAYLOAD_TYPE=$(jq -r '.payloadType' attestation.dsse.json)
PAYLOAD_B64=$(jq -r '.payload' attestation.dsse.json)
SIG_B64=$(jq -r '.signatures[0].sig' attestation.dsse.json)
case "$PAYLOAD_TYPE" in ''|null) exit 1 ;; esac
case "$PAYLOAD_B64" in ''|null) exit 1 ;; esac
case "$SIG_B64" in ''|null) exit 1 ;; esac
[ "$PAYLOAD_TYPE" = "application/vnd.in-toto+json" ]
echo -n "$PAYLOAD_B64" | base64 -d > "$WORK_DIR/payload.json"
PAYLOAD_LEN=$(wc -c < "$WORK_DIR/payload.json" | tr -d ' ')
TYPE_LEN=$(printf '%s' "$PAYLOAD_TYPE" | wc -c | tr -d ' ')
printf 'DSSEv1 %s %s %s ' "$TYPE_LEN" "$PAYLOAD_TYPE" "$PAYLOAD_LEN" > "$WORK_DIR/pae.bin"
cat "$WORK_DIR/payload.json" >> "$WORK_DIR/pae.bin"
echo -n "$SIG_B64" | base64 -d > "$WORK_DIR/sig.bin"
openssl pkeyutl -verify -pubin -inkey "$PINNED_KEY" -rawin -in "$WORK_DIR/pae.bin" -sigfile "$WORK_DIR/sig.bin"
[ "$(jq -r '._type' "$WORK_DIR/payload.json")" = "https://in-toto.io/Statement/v1" ]
[ "$(jq -r '.predicateType' "$WORK_DIR/payload.json")" = "https://gradle.com/attestation/publish-repositories/v1" ]

# Verify the subject identity matches this artifact and tag
ACTUAL_PURL=$(jq -r '.subject[0].name' "$WORK_DIR/payload.json")
case "$ACTUAL_PURL" in ''|null) exit 1 ;; esac
[ "$(echo "$ACTUAL_PURL" | grep -o '[?&]repository_url=' | wc -l)" -eq 1 ]
[ "$(echo "$ACTUAL_PURL" | grep -o '[?&]tag=' | wc -l)" -eq 1 ]
PURL_NAME=$(echo "$ACTUAL_PURL" | sed -n 's/^pkg:oci\/\([^@]*\)@.*/\1/p')
REPO_URL=$(echo "$ACTUAL_PURL" | sed -n 's/.*[?&]repository_url=\([^&]*\).*/\1/p')
TAG_QUALIFIER=$(echo "$ACTUAL_PURL" | sed -n 's/.*[?&]tag=\([^&]*\).*/\1/p')
[ -n "$TAG" ]
[ -n "$PURL_NAME" ]
[ -n "$TAG_QUALIFIER" ]
[ "$PURL_NAME" = "artifact-cache-action-bundle" ]
[ "$REPO_URL" = "$BUNDLE_REGISTRY%2Fartifact-cache-action-bundle" ]
if [ "$TAG" = "snapshot" ]; then
  BUNDLE_SHA256=$(sha256sum bundle.tar | cut -d' ' -f1)
  [ "$TAG_QUALIFIER" = "snapshot-${BUNDLE_SHA256:0:12}" ]
else
  [ "$TAG_QUALIFIER" = "$TAG" ]
fi

# Verify envelope subject digest equals sha256(manifest JSON)
SUBJECT_DIGEST=$(jq -r '.subject[0].digest.sha256' "$WORK_DIR/payload.json")
case "$SUBJECT_DIGEST" in ''|null) exit 1 ;; esac
sha256sum --check --strict <(echo "$SUBJECT_DIGEST  oci-manifest.json")

# Verify manifest layers[0].digest equals sha256(bundle.tar)
LAYER_DIGEST=$(jq -r '.layers[0].digest | sub("^sha256:";"")' oci-manifest.json)
case "$LAYER_DIGEST" in ''|null) exit 1 ;; esac
sha256sum --check --strict <(echo "$LAYER_DIGEST  bundle.tar")

# Verify the action files equal bundle.tar's contents
BUNDLE_DIR="$WORK_DIR/bundle"
mkdir -p "$BUNDLE_DIR"
BUNDLE_ENTRY_TYPES=$(tar -tvf bundle.tar | cut -c1 | sort -u | tr -d '\n')
case "$BUNDLE_ENTRY_TYPES" in -|-d) ;; *) exit 1 ;; esac
tar -xf bundle.tar -C "$BUNDLE_DIR" --no-same-owner
NON_REGULAR=$(find "$BUNDLE_DIR" ! -type f ! -type d)
[ -z "$NON_REGULAR" ]
[ -f "$BUNDLE_DIR/action.yml" ]
[ -d "$BUNDLE_DIR/dist" ]
cmp -- "$BUNDLE_DIR/action.yml" action.yml
(cd "$BUNDLE_DIR" && find . -type f -print0) > "$WORK_DIR/bundle-files"
COMPARED=0
while IFS= read -r -d '' f; do
  cmp -- "$BUNDLE_DIR/$f" "$f"
  COMPARED=$((COMPARED + 1))
done < "$WORK_DIR/bundle-files"
[ "$COMPARED" -gt 0 ]
diff -r "$BUNDLE_DIR/dist" dist
TRACKED=$(git ls-files)
BUNDLED=$(tr '\0' '\n' < "$WORK_DIR/bundle-files" | sed 's|^\./||')
EXTRA=$(echo "$TRACKED" | grep -vxF -f <(printf '%s\n' "$BUNDLED" attestation.dsse.json bundle.tar oci-manifest.json) | grep -v '^\.github/' || true)
[ -z "$EXTRA" ]
echo "Provenance verified for $TAG"
```

The script prints `Provenance verified for <tag>` and exits 0 when every check passes, and
stops at the first command that fails; run it with `bash -x` to see which one. A missing tool,
the wrong working directory, or a `TAG` that isn't the checked-out tag also stop it, and none
of those mean the artifacts are bad. If a check fails on an unmodified checkout of the tag,
don't use that version of the action.

## Downloading the Artifact Cache CLI

The action downloads the Artifact Cache CLI JAR once, in its main step, and the post step
reuses it. It takes the JAR from the first of these sources that applies:

1. **`cli-repository`**, when set, sending `cli-repository-header` if you configured one. The action sends the header to none of the sources below, which apply only when `cli-repository` is unset.
   It names the directory holding the JARs, and the action requests
   `<cli-repository>/develocity-artifact-cache-cli-<version>.jar`, the same layout as the
   Jenkins plugin's `cliRepository`, so one mirror serves both.
2. **The edge route**, when the endpoint you set (`develocity-url` or `develocity-edge-url`)
   is served by a Develocity Edge node at version **2.3.0 or later**, connected to Develocity
   2026.3 or later. The action recognizes such a node from the `X-Edge` header on the
   short-lived-token exchange response, then downloads
   `<endpoint>/edge/assets/artifact-cache-cli/<version>` with that token as the bearer
   credential. You host nothing, and an Edge node that already holds the version serves it
   without the runner reaching the public host. An Edge node older than 2.3.0 is logged and
   not used.
3. **The public Develocity download host.**

Checksum verification works the same whichever source provides the JAR: it is checked against
`cli-sha256`, or else the checksum the action ships for that version. The action never runs
an unverified JAR. A pinned `cli-version` with neither is refused before anything is
downloaded, and the action warns and skips all cache activity for the job.

The action retries a download that fails on a network error, or with an HTTP 408, 429, or 5xx response.
It makes up to four attempts in all, waiting 1, 2, then 4 seconds between them. It does not retry any other
response, or a failure to write the JAR on the runner.
The action fails the download without a retry on a redirect that:

- goes from HTTPS to plaintext
- has a `Location` the action cannot parse
- targets neither an `http` nor an `https` URL
- targets a host that `cli-repository` would reject
- carries credentials in its target
- continues a chain of more than five redirects, which the action treats as a loop

On the Edge route, the action fails the download without a retry when the host of the endpoint you
set (`develocity-url` or `develocity-edge-url`) is one `cli-repository` would reject.

The action does not fall back from one of the three sources above to another. If the chosen
source is still unreachable after retries, it warns and skips all cache activity for the job.
To take the Edge node out of the download path, set `cli-repository`.

Before version 1.1.0, the action requested
`<cli-repository>/develocity-artifact-cache-cli/develocity-artifact-cache-cli-<version>.jar`,
one directory further down. A mirror laid out that way still works for now: when the current
layout answers 404, the action retries the old one and warns with the `cli-repository` value
to set instead. Update the value, because the old layout will stop working in a future
release.

## Cache coverage and observability

The action caches **Gradle, Maven, npm, pip, Sonar, Playwright, Cypress, and Docker**
automatically: it invokes the Artifact Cache CLI, which autodetects the matching project
content on the runner and caches each type it finds, with no per-type enable input. To
exclude a type (for example, to skip npm in a large monorepo), pass `--no-autodetect <type>`
through `additional-cli-args`.

Docker images are cached when the `docker` CLI is on `PATH` and its daemon is running Docker
Engine 25 or later, as on GitHub-hosted Linux runners. Base images pulled by a buildx builder
that uses the `docker-container` driver (the one `docker/setup-buildx-action` creates) are
cached only when `enable-docker-builders` is `true`, and only when
the builder is running for both phases: run `docker/setup-buildx-action` before this
action, so the builder exists at restore and its post-step cleanup runs after this action's
store.

Cache activity is visible in two places:

- The **job summary** is the closest observability layer: a run's cache activity is
  summarized as a table (see [Job summary](#job-summary) below).
- For finer-grained cache operation metrics, inspect the build's **Build Scan** in
  Develocity. Gradle and Maven builds that apply the Develocity Gradle plugin or Maven
  extension surface cache metrics there directly.

### Job summary

After a run, the action adds a single cache-activity table to the GitHub **job summary**,
sourced from the metrics the Artifact Cache CLI writes. The table has one row per phase,
**Restore** then **Store**, with Outcome, Detected tools, Entries, Entry size, and Duration
columns.

Each row starts with an outcome: **Success**, **Warning** when the phase completed but some
entries failed or the CLI reported no metrics, or **Failure** when the CLI reported an error
or whole images failed.
A phase that was meant to run but did not still gets a row, marked **Warning**, with the
reason in a `Notes` column. Examples are a store after a **failed build**, and both phases
when the action skipped all cache activity. The action runs the store phase when the job's status is `success`,
so it also runs it after a step that failed with `continue-on-error: true`. In a dry run (`--dry-run` in
`additional-cli-args`) the CLI writes no metrics, so each phase that completed and left no metrics file shows Success
with a note saying so. A dry-run phase that completed is one whose CLI exited 0 with no
refused access in its output. A dry-run phase that left a metrics file the action cannot parse shows a
Warning, and the action warns in the step log. The action also warns in the step log when the metrics file of a dry-run phase records an error or failed entries. A dry-run phase that did not complete and wrote no metrics shows a Warning. When the CLI wrote error metrics for the refusal, the phase shows Failure. The store runs whatever the restore's outcome,
since storing is how a cache recovers from a failed restore. A read-only cache never meant
to store, so it shows the restore row only. A dash marks a field the CLI did not report. The
post step always runs, so the table appears even when the build fails. The summary carries cache counts only, not a Build Scan link (Gradle and Maven
surface the same metrics in the Build Scan through the separate path above).

### Warnings

Cache activity is best-effort: a restore or store problem is surfaced as a **warning**,
never a build failure. The step fails only on a JAR checksum mismatch, which is a security
guard (see [Security](#security)), or on a configuration mistake that only the workflow
author can fix, so that it does not hide behind a green run that never caches:

- neither or both of `develocity-url` and `develocity-edge-url`, or an endpoint that is not
  a valid `http` or `https` URL;
- an endpoint or `cli-repository` with credentials in the URL, a query string, a fragment or an embedded control character;
- an unknown `develocity-auth` value, or a value other than `true` or `false` for
  `cache-read-only`, `develocity-url-allow-insecure`, `cli-repository-allow-insecure`,
  `allow-untrusted`, or `enable-docker-builders`;
- a `develocity-token-expiry` that is not a whole number;
- a malformed `cli-version`, `cli-repository`, `cli-repository-header`, or `cli-sha256`, or a
  `cli-sha256` without `cli-version`;
- a `cli-repository` whose hostname the action cannot address, such as a name with an underscore;
- an action-managed flag or an entry starting with `@` in `additional-cli-args`.

Problems with the runner or the network, such as a missing JDK, an unreachable download, or
a refused credential, warn and skip instead. So does an `http` endpoint or `cli-repository`
without its opt-in, which the action refuses to send a credential to. The action warns when
an operation reports a problem:

- **Failures**: a non-zero failed-artifacts or failed-images count, or a transient error
  recorded by the CLI, warns that some cache activity did not complete. The build
  continues, just less cached. The action prints the CLI's output after the warning. In a dry
  run it warns the same way when the CLI left a metrics file that records one of these.
- **Refused access**: the CLI's output can show the Develocity endpoint refusing access, for
  example with a 401 or 403 response or an "unauthorized access" message. The action then warns that
  the phase did not complete. It points at the `develocity-access-key` input, or at the workload
  identity rule when the action uses workload identity. The warning does not say the key is
  wrong, because a 403 can also be an entitlement rejection. The action prints the CLI's output
  after the warning. It does so in a dry run too. The build still runs.
- **Workload identity problems**: when the action uses workload identity, it warns when the
  job has no OIDC token to mint (check `permissions: id-token: write`), when Develocity does
  not accept the token (naming the audience to compare with the workload identity rule), when
  a restore or store is rejected (check what the rule grants), and when `develocity-url` is
  set instead of `develocity-edge-url`. Cache activity is skipped where it cannot proceed,
  and the build still runs.

A cache **miss** is expected: it is not a failure and never warns.

## Cache image names

Each cache is keyed by an **image name**. By default you set none: the Artifact Cache CLI
auto-generates one from the repository ID, workflow, job, git ref, runner operating system,
and runner architecture, so every job gets its own cache, repositories never share one, and
jobs on different operating systems or architectures stay isolated. The repository ID does
not change when a repository is renamed or transferred, so neither starts the cache cold.

### Fallback to another branch's cache

On **restore** the action tries the primary name and then a fallback, so a branch with no
cache of its own can still restore from a related branch:

- **Pull requests** fall back to the **base branch**'s cache, so a pull request's first
  build restores from its target branch.
- **Push and manually dispatched events** fall back to the repository **default branch**'s
  cache, so the first build of a new branch restores from your default branch instead of
  starting cold.

**Store** always writes to the single primary name.

Both phases receive the build's branch, in `DEVELOCITY_ARTIFACT_CACHE_BRANCH_NAME`, and the
branch to fall back to, in `DEVELOCITY_ARTIFACT_CACHE_BASE_BRANCH_NAME`, as
`refs/heads/<branch>`: a pull request's target branch, or the default branch on a push or a
manual dispatch. A value you set for either in the job's environment wins over the
action's, even an empty one.

### Overriding with `image-names`

Set `image-names` (one name per line) to take control of naming. It is a single
ordered list:

- the **first** entry is the **primary**, the name the cache is **stored** under and the
  first that **restore** tries;
- the **rest** are **restore-only fallbacks**, tried in order, stopping at the first hit.

Setting `image-names` **replaces** the auto-generated names entirely, including the
pull request and push fallbacks above, so list any fallbacks you want as additional
entries yourself:

```yaml
- uses: gradle/develocity-artifact-cache-github-action@v1
  with:
    develocity-url: https://develocity.example.com
    image-names: |
      my-project-${{ github.ref_name }}
      my-project-main
```

### Matrix builds share a cache across axes other than operating system and architecture

The auto-generated cache name isolates by job, runner operating system, and runner
architecture, but **not** by other matrix axes such as a Java or build-tool version. Jobs
that differ only in such an axis therefore **share one cache** and can overwrite each
other's content.

To **isolate** a sensitive axis, add a dedicated `image-names` entry that includes its
value. Since this replaces the auto-generated names, add your own fallback entry to keep
the cross-branch seeding described above:

```yaml
    image-names: |
      my-project-java${{ matrix.java-version }}-${{ github.ref_name }}
      my-project-java${{ matrix.java-version }}-main
```

## Compatibility

The action runs on the **Node 24** action runtime and invokes the Artifact Cache CLI under a JDK that
meets a **minimum floor** (currently **Java 21**). On GitHub-hosted runners
it resolves that JDK from the pre-set `JAVA_HOME_<major>_<arch>` variables, so **no
`setup-java` step is required for the action itself**, and a build pinned to an older JDK still caches as long
as the runner provides a floor-satisfying JDK. If none is found, the action skips caching
for the job rather than failing the build.

### Supported runners

The action is supported on the following runners, provided each has a floor-satisfying
JDK (GitHub-hosted runners do; see above):

| Runner operating system | Architecture |
| --- | --- |
| Linux | x64 |
| macOS | x64, ARM64 |
| Windows | x64 |

It also runs on self-hosted Linux (x64) runners. Gradle, Maven, npm, pip, Sonar, Playwright, and
Cypress are supported on every listed runner. Docker is cached on any runner where the
`docker` CLI is on `PATH` and its daemon is running Docker Engine 25 or later.

### JVM warmup

The Artifact Cache CLI runs on the JVM, so each `restore` (main step) and `store` (post step) pays a
**one-time JVM startup cost**, typically a few seconds per invocation, independent of
cache size.

## Versioning

The action pins a **default Artifact Cache CLI version** (`cli-version` defaults to that
pinned general-availability version), and that default advances with each Artifact Cache
CLI release. Two consequences for consumers:

- The action tracks a **tested default version**, so most users need not set
  `cli-version` at all.
- **A change to the minimum required JDK is a breaking change and forces a major version
  bump of the action.** Pinning a newer CLI whose floor your runners do not meet makes the
  action skip caching (it never fails the build), so a new major version signals a
  JDK-floor change you must accommodate.

To pin or override, set `cli-version`. A version the action does not already ship a
checksum for also needs `cli-sha256`; without it the action refuses the version and skips
caching.

When you set `cli-version` to anything other than `MAJOR.MINOR.PATCH`, the action warns in the
job log. It downloads that version only when a checksum resolves, from `cli-sha256` or the bundled manifest.
The action never warns about its own default version.

## Configuration handled by the CLI

Some configuration is handled by the CLI rather than exposed as an action input:

- **Cache cleanup** is automatic, so there is no cleanup input.
- **Cache-type selection** is by autodetection: the CLI detects Gradle, Maven, npm, pip,
  Sonar, Playwright, Cypress, and Docker. To exclude a type, pass `--no-autodetect <type>`
  through `additional-cli-args`.
- **Tool homes** are resolved from the standard environment variables CI sets. For a
  non-standard Maven local repository, pass `--maven-repository <path>` through
  `additional-cli-args`.

## Migrating from a custom Artifact Cache CLI setup

If you invoke the Artifact Cache CLI yourself today, typically a custom "setup + restore" step plus a
separate "store" step, configured through `DV_SERVER` / `ARTIFACT_CACHE_*` environment
variables, this action replaces all of it with **one step**.

The migration has the same shape wherever the CLI is used:

1. **Collapse two steps into one.** Replace the restore step, and the separate store step,
   with a single `uses:` of this action, placed where restore ran. Its post step stores at
   the end of the job automatically.
2. **Map the CLI configuration to inputs** using the table below.
3. **Drop the plumbing.** Remove the manual JAR download, checksum verification, and JDK
   wiring; the action does all of it.
4. **Move any restore-time condition.** If the old restore step had an `if:` gate for
   whether to use the cache, put the same condition on the action step. A
   store-only-on-success gate (`if: success()` on the old store step) needs nothing — the
   action always stores only when the job succeeds.
5. **Matrixed jobs:** if your matrix varies beyond the operating system and architecture,
   add a dedicated `image-names` entry to isolate that axis so those jobs do not share
   one cache (see
   [Matrix builds](#matrix-builds-share-a-cache-across-axes-other-than-operating-system-and-architecture)).

A custom setup may also do things this action does not cover, for example uploading the
CLI log as an artifact, or supplying Develocity credentials that other steps (such as
Build Scan publishing) also rely on. This action replaces only the cache restore and
store; **keep, or add, whatever additional steps your workflow needs for behavior outside
that scope.**

| Current (custom CLI setup) | This action |
| --- | --- |
| separate **restore** step **and** **store** step | one `uses:` step (main restores, post stores) |
| `DV_SERVER` | `develocity-url` input |
| `DEVELOCITY_ACCESS_KEY` (env) | pass it to the `develocity-access-key` input (the action does not read the env var) |
| `--image-name` / `ARTIFACT_CACHE_IMAGE` | `image-names` input |
| extra CLI flags (for example `--gradle-home`, often via `ARTIFACT_CACHE_OPTS`) | `additional-cli-args` input (one per line) |
| CLI version pin (for example `ARTIFACT_CACHE_CLI_VERSION`) | `cli-version`, usually omitted (defaults to the pinned version) |
| manual JAR download, SHA-256 verify, and JDK wiring | built in |

Two behavior differences to note:

- **Store timing.** The post step stores only when the **job succeeds**, the same effect
  as an `if: success()` gate on the old store step (best-effort, never failing the build).
  Set `cache-read-only: true` to never store.
- **Logs.** The action does not upload an `artifact-cache.log` artifact; cache activity
  appears in the **job summary** and workflow log. Drop any log-upload step, or add your
  own if you still want the artifact.

**Before**, two custom steps plus environment:

```yaml
env:
  DV_SERVER: https://develocity.example.com
  DEVELOCITY_ACCESS_KEY: ${{ secrets.DEVELOCITY_ACCESS_KEY }}
  ARTIFACT_CACHE_OPTS: "--gradle-home=/home/runner/.gradle"
steps:
  - uses: ./.github/actions/setup-and-restore-artifact-cache # download CLI + restore
  - run: ./gradlew build
  - uses: ./.github/actions/store-artifact-cache             # store
    if: success()
```

**After**, one step:

```yaml
steps:
  - uses: gradle/develocity-artifact-cache-github-action@v1
    with:
      develocity-url: https://develocity.example.com
      develocity-access-key: ${{ secrets.DEVELOCITY_ACCESS_KEY }}
      additional-cli-args: --gradle-home=/home/runner/.gradle
  - run: ./gradlew build
```

## Learn more

- [Develocity Artifact Cache documentation](https://docs.develocity.ai/artifact-cache/):
  product overview, CLI reference, and the GitHub Actions setup guide.
